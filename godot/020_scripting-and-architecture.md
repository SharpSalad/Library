# Scripting and Architecture

**Index:** [Table of Contents](000_table-of-contents.md) · [Foundations](010_foundations.md) · [Gameplay and AI](030_gameplay-and-ai.md) · [Animation](040_animation.md) · [Rendering and World](050_rendering-and-world.md) · [UI and Audio](060_ui-and-audio.md) · [Data and Delivery](070_data-and-delivery.md)

<a id="1-coroutines-and-tweening"></a>
## 1. Coroutines and Tweening

Companion to the primer section and the scripting deep dive section. This covers how to do things *over time*: waiting, sequencing, and animating values. If you come from Unreal this is the equivalent of the **Delay** node, **Timelines** and **Lerp/Curve** workflows. Shortcuts are macOS first, then Windows/Linux.

Related notes: [authored animation timelines](040_animation.md#1-animation), [VFX recipes](050_rendering-and-world.md#2-visual-effects), [audio crossfades](060_ui-and-audio.md#2-audio), and [camera smoothing](030_gameplay-and-ai.md#2-camera).

---

### 1.1. The problem

Game code runs once per frame. Anything that should take time ("flash red for 0.2 s, then fade out") has to be spread across frames. There are four main tools in Godot:

| Need | Tool |
|---|---|
| Wait, then continue a function | `await` (coroutine) |
| Run something repeatedly or after a delay, as a node | `Timer` node |
| Animate a value or property from A to B in code | `Tween` |
| Authored, editable, multi-track timeline | `AnimationPlayer` |

---

### 1.2. Coroutines with `await`

A **coroutine** is a function that can pause in the middle and resume later, without freezing the game. In GDScript, any function containing `await` becomes one.

```gdscript
func flash_and_hide() -> void:
	modulate = Color.RED
	await get_tree().create_timer(0.2).timeout
	modulate = Color.WHITE
	await get_tree().create_timer(1.0).timeout
	hide()
```

**What happens:** at `await`, the function stops and hands control back to the engine. The game keeps running. When the signal fires (the timer's `timeout`), the function resumes on the next line. Unreal equivalent: **Delay**, but you can wait on *anything*.

#### What can you await?

Anything that is a **signal** (or another coroutine). `await` is only valid inside a function, so each line below would sit in a function body; they are listed together for reference:
```gdscript
func await_examples() -> void:
	await get_tree().create_timer(0.5).timeout     # a one-shot timer
	await animation_player.animation_finished      # an animation ending
	await tween.finished                           # a tween ending
	await get_tree().process_frame                 # next frame
	await get_tree().physics_frame                 # next physics tick
	await button.pressed                           # a UI click
	await some_function()                          # another coroutine
```

`get_tree().create_timer(seconds, process_always, process_in_physics, ignore_time_scale)` makes a lightweight one-shot timer that cleans itself up. Defaults are `true, false, false`:
- `process_always = true`: keep counting while the SceneTree is paused. Set `false` to pause this timer with the tree.
- `process_in_physics = false`: update on process frames. Set `true` to emit at the end of a physics frame.
- `ignore_time_scale = false`: normal default means `Engine.time_scale` affects its countdown. Set `true` to count real elapsed time regardless of game speed.

For example, `create_timer(2.0, false, true, true)` waits two real seconds, pauses with the tree, and checks completion on physics frames. Usually you can use the shorter default call; use named comments or explicit arguments when a timing behavior matters.

#### Getting a value back

If the signal carries data, `await` returns it:
```gdscript
func ask_player() -> void:
	var result: Variant = await dialog.choice_made   # whatever the signal emitted
	print("Player chose ", result)
```

#### Calling a coroutine

```gdscript
func caller() -> void:
	flash_and_hide()          # starts it; does NOT wait, the caller continues immediately
	await flash_and_hide()    # waits until it fully finishes
```

This surprises people: **forgetting `await` on the call means the caller runs on while the coroutine is still in progress.** Use `await` when order matters.

#### Dangers of coroutines

When the object that started an awaited function is freed, the function cannot safely resume on that object. Keep the owner alive or arrange cancellation/cleanup for work that may outlive it.

### 1.3. The Timer node

Use a `Timer` node when a timer should be visible in the scene tree, configured in the Inspector, or reused.

```gdscript
@onready var cooldown_timer: Timer = $CooldownTimer

func _ready() -> void:
	cooldown_timer.timeout.connect(_on_cooldown_timeout)
	cooldown_timer.start(1.0)

func _on_cooldown_timeout() -> void:
	print("Ready again")
```

A `Timer` counts down and emits `timeout`. Set **One Shot** for a single wait, or leave it off to repeat. Use `stop()` to cancel it, `start(seconds)` to restart it and `is_stopped()` to inspect it.

### 1.4. Tweens: animating values in code

A **Tween** interpolates a property or value over time. Create it with `create_tween()`; it runs automatically and is not a reusable scene node.

```gdscript
func fade_out() -> void:
	var tween := create_tween()
	tween.tween_property(self, "modulate:a", 0.0, 0.5)
	await tween.finished
	queue_free()
```

#### Easing and transitions

```gdscript
var tween := create_tween()
tween.set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)
tween.tween_property($Sprite, "position:x", 100.0, 0.4)
```

A transition describes the curve shape; an ease selects whether it accelerates in, slows out, or does both.

#### Sequencing and parallel

Tweens run sequentially by default. `set_parallel()` makes following tweeners run together; `chain()` returns to a new sequential step.

```gdscript
var tween := create_tween()
tween.tween_property($Sprite, "position:x", 100.0, 0.4)
tween.set_parallel()
tween.tween_property($Sprite, "modulate:a", 0.0, 0.4)
tween.chain().tween_callback(queue_free)
```

#### Killing and restarting

Call `kill()` on the active tween before creating its replacement when repeated input could otherwise stack animations.

#### Pause behavior

A tween's pause mode determines whether it runs while the SceneTree is paused. Choose a mode deliberately for menus and gameplay effects.

### 1.5. The Unreal Timeline equivalent

Use an `AnimationPlayer` for authored, editable, multi-track timelines; use a `Curve` resource when code needs a reusable, authored easing curve.

#### Using a `Curve` resource

A Curve stores a mapping from an input value to an output value. Sample it with `sample()` to apply a hand-edited easing profile.

#### Using `AnimationPlayer` as a timeline

Create tracks in the editor for properties, method calls, or audio. Play the named animation from code and await its `animation_finished` signal if later code must wait for completion.

### 1.6. Choosing between them

Use `await` for a readable sequence, `Timer` for reusable scene timing, `Tween` for short code-driven interpolation, and `AnimationPlayer` for authored multi-track animation.

#### A combined example

```gdscript
func announce_and_fade() -> void:
	$Label.show()
	await get_tree().create_timer(1.0).timeout
	var tween := create_tween()
	tween.tween_property($Label, "modulate:a", 0.0, 0.5)
	await tween.finished
```

### 1.7. Frame-rate independent smoothing

Multiply per-second changes by `delta`, the elapsed seconds since the previous frame, so the result does not depend on frame rate.

### 1.8. Common mistakes

- Starting another tween without stopping the old one can leave competing animations.
- A `Timer` continues while paused only if its pause configuration permits it.
- Awaiting an event that never arrives can leave a coroutine suspended indefinitely.

---

<a id="2-gameflow"></a>
## 2. Gameflow

Companion to [project structure](010_foundations.md#3-project-structure), the source of truth for the project folder layout, and [state machines](#4-state-machines). Assumes Godot 4.x.

### 2.1. The problem Godot leaves to you

Godot does not impose one global game-flow architecture. Decide which node owns run state, level transitions, and persistent services.

### 2.2. Unreal to Godot mapping

Think of scenes as reusable compositions, nodes as objects in a tree, and autoloads as process-wide services. Keep level-specific behavior in the level rather than a global singleton.

### 2.3. Scenes and the lifecycle of a run

A persistent Main scene can own the current level and replace it during transitions. This keeps global UI and services alive while levels change.

#### Persistent Main scene

```text
Main
├── CurrentLevel
└── HUD
```

### 2.4. The Game autoload: a top-level state machine

A `Game` autoload may own high-level state such as score and current run status. Register the script in Project Settings > Globals (Autoload).

```gdscript
# game.gd (autoload named "Game")
extends Node
var score := 0
var current_level := ""
```

### 2.5. Loading and switching levels

Replace the current level under a persistent Main scene; retain the old scene until the new one is ready if a blank transition would be undesirable.

```gdscript
# In Main (main.gd)
func change_level(path: String) -> void:
	var packed := load(path) as PackedScene
	var next_level := packed.instantiate()
	$CurrentLevel.add_child(next_level)
	for child in $CurrentLevel.get_children():
		if child != next_level:
			child.queue_free()
```

#### Loading big scenes without freezing

For large scenes, use threaded resource loading and show loading UI while the request completes; check the resource loader status before instancing.

### 2.6. The level as GameMode

Let each level own its local rules and references. Communicate shared facts through well-defined signals or an event bus rather than reaching deeply into unrelated nodes.

```gdscript
# level.gd
extends Node3D
signal level_completed
```

### 2.7. Communication rules (so it does not become spaghetti)

Use direct references for close relationships, signals for one-to-many notification, and a small event bus for unrelated systems. Avoid making every object depend on a global manager.

```gdscript
# events.gd (autoload named "Events")
extends Node
signal enemy_killed(enemy)
```

```gdscript
# anywhere: announce
Events.enemy_killed.emit(enemy)
```

```gdscript
# anywhere else: listen
func _ready() -> void:
	Events.enemy_killed.connect(_on_enemy_killed)
```

### 2.8. Player: input and character separation

Separate input interpretation from movement where that makes control schemes or AI replacement easier. Keep the movement implementation close to the character.

### 2.9. Game data and run state

Keep temporary run state, persistent save data, and authored resource data distinct. Give each one an owner and a save/load lifetime.

### 2.10. Pause, game over, restart

Represent pause and run-ending transitions explicitly. Configure process modes so menus can react while gameplay nodes are paused.

### 2.11. Suggested build order

Start with one playable level, then add transitions, persistent state, save/load, and global services as actual needs emerge.

### 2.12. Where the files go

Keep the project layout simple and follow the folder structure in the Foundations guide.

### 2.13. Common pitfalls

- Do not use an autoload as an unbounded container for unrelated gameplay logic.
- Keep scene transitions owned by one clearly identified system.
- Be deliberate about pause behavior and state persistence.

---

<a id="3-scripting-deep-dive"></a>
## 3. Scripting Deep Dive

### Related notes

- [Godot primer](010_foundations.md#2-primer) — the node/scene model and essential GDScript overview.
- [Godot tips](010_foundations.md#4-tips) — editor workflow and practical reminders.
- [State machines](020_scripting-and-architecture.md#4-state-machines) — organizing behavior into explicit states.

Companion to [Godot Primer](010_foundations.md#2-primer) (subsection 2.4). Assumes Godot 4.x. Each concept is briefly explained when introduced.

### 3.1. GDScript fundamentals

#### Variables, constants, and types

```gdscript
var health: Variant = 100
var speed: float = 6.0
var jump := 5.0
const MAX_HEALTH = 100
```

**Why type things?** Types give the editor better autocomplete and let the parser catch many incompatible assignments before you run the game. Typed code can also be faster in some cases, but do not assume a measurable speedup without profiling.

Common built-in types include `int`, `float`, `bool`, `String`, `Vector2`, `Vector3`, `Array`, `Dictionary`, `Color`, `NodePath`, and `Variant`.

#### Typed collections

```gdscript
var enemies: Array[Enemy] = []
var scores: Dictionary = {"alice": 10}
```

An `Array` is an ordered list; a `Dictionary` is a lookup table. Typed arrays give you autocomplete on elements.

#### Control flow

```gdscript
if health <= 0:
    die()
elif health < 20:
    show_warning()

for i in 5:
    print(i)
for enemy in enemies:
    enemy.alert()
while cooldown > 0.0:
    cooldown -= 0.1

match state:
    "idle": play_idle()
    "run": play_run()
    _: pass
```

Indentation (tabs by default) defines blocks, as in Python.

#### Functions

```gdscript
func take_damage(amount: int, source: Node = null) -> void:
    health -= amount
```

`-> void` means "returns nothing". `source: Node = null` is a parameter with a default value, so callers may omit it.

#### Enums

```gdscript
enum State { IDLE, RUN, JUMP }
var state: State = State.IDLE
```

An enum gives readable names to integer values, which is safer than raw strings or numbers for state tracking.

#### Inner classes and `class_name`

```gdscript
class_name Player
extends CharacterBody3D
```

With `class_name`, other scripts can write `var p: Player`, and the type appears in the editor's "Create Node" dialog. Without it, you would have to `preload` the script file to reference it.

<a id="32-annotations-the-keywords"></a>
### 3.2. Annotations (the `@` keywords)

Annotations are instructions to the engine/editor attached to the line below them.

- `@export`: shows the variable in the Inspector so you can tune it without editing code. It also saves the value in the scene file.
- `@export_range(0, 100, 1)`: same, but with a slider and limits.
- `@export_enum("Easy", "Normal", "Hard")`: dropdown.
- `@export_group("Movement")`: groups the following exports under a collapsible heading.
- `@export var stats: ItemStats`: exports a custom Resource slot (drag a `.tres` into it).
- `@onready`: delays initialization until just before `_ready()`, once children exist.
- `@tool`: makes the script run **inside the editor**, not only in-game (useful for custom gizmos and editor tools; be careful, bugs can affect the editor itself).

```gdscript
@export_group("Movement")
@export_range(1.0, 20.0, 0.5) var speed := 6.0
@export var jump_velocity := 5.0
```

### 3.3. The full callback set

Beyond the ones in the primer:

- **`_init()`:** runs when the object is *constructed*, before it is in the tree. Children and the scene tree are not available. Use `_ready()` for almost everything.
- **`_enter_tree()` / `_exit_tree()`:** fire when the node joins or leaves the tree. `_enter_tree` runs parent-first (opposite of `_ready`), `_exit_tree` is where you clean up connections to things outside your scene.
- **`_ready()`:** called after this node and its children enter the tree. By default it runs only once for that node; removing and re-adding it does not run `_ready()` again unless you call `request_ready()` first.
- **`_process(delta)` vs `_physics_process(delta)`:** see primer. Rule of thumb: movement and collision in physics, camera smoothing/animation/UI in process.
- **`_input(event)` / `_unhandled_input(event)` / `_unhandled_key_input(event)`:** input flows through these in order; the first to mark the event handled stops it.
- **`_notification(what)`:** low-level hook for engine events (e.g. `NOTIFICATION_WM_CLOSE_REQUEST`, `NOTIFICATION_PAUSED`).

Callbacks can be turned on/off: `set_process(false)` stops `_process` for that node, which is a cheap optimization for idle nodes.

### 3.4. Finding and referencing nodes safely

```gdscript
$Mesh
$"Path/With Spaces/Node"
%Player
get_node("../Sibling")
get_parent()
get_tree().get_first_node_in_group("player")
```

**Why `%UniqueName` matters:** `$A/B/C` breaks the moment you reorganize the tree. A unique name is found anywhere inside the same scene regardless of position, so it survives refactoring.

**Exported node references** are the most robust option:

```gdscript
@export var target: Node3D
```

This makes the dependency explicit and visible instead of hidden in a string path.

### 3.5. Signals in depth

A signal is a named event a node can emit. Listeners subscribe by connecting a function (a **callable**) to it.

```gdscript
signal health_changed(new_value: int, max_value: int)

func take_damage(n: int) -> void:
    health -= n
    health_changed.emit(health, MAX_HEALTH)
```

Connecting in code:

```gdscript
player.health_changed.connect(_on_health_changed)
player.health_changed.connect(_on_health_changed, CONNECT_ONE_SHOT)
player.health_changed.disconnect(_on_health_changed)

func _on_health_changed(new_value: int, max_value: int) -> void:
    bar.value = float(new_value) / max_value
```

Connecting in the editor: select the node, open the **Node dock > Signals** tab, double-click a signal. This writes the connection into the `.tscn`. Prefer this for static connections between nodes in the same scene; prefer code for dynamically spawned nodes.

**Lambdas** (anonymous inline functions) work as listeners:

```gdscript
button.pressed.connect(func(): print("clicked"))
```

**Naming convention:** handlers are `_on_<NodeName>_<signal_name>` (e.g. `_on_timer_timeout`).

**Awaiting signals:** `await` pauses the function until a signal fires, without blocking the game:

```gdscript
func flash() -> void:
    modulate = Color.RED
    await get_tree().create_timer(0.1).timeout
    modulate = Color.WHITE

await animation_player.animation_finished
```

This is Godot's equivalent of Unreal's Delay node or latent actions, and it replaces most hand-written timers.

**Common pitfall:** connecting the same function twice raises an error; check `is_connected()` or connect once in `_ready()`.

### 3.6. Instancing scenes from code

```gdscript
const BULLET := preload("res://bullet/bullet.tscn")

func shoot() -> void:
    var b := BULLET.instantiate()
    b.global_position = $Muzzle.global_position
    get_tree().current_scene.add_child(b)
```

- **`preload(path)`:** loads at compile time; path must be a constant string. Fast, best for known assets.
- **`load(path)`:** loads at runtime; path can be a variable. Use for dynamic choices.
- **`instantiate()`:** makes a new live copy (like Unreal's SpawnActor).
- **`queue_free()`:** removes a node safely at the end of the current frame. Never call `free()` on a node in the tree unless you know why: other code may still be touching it this frame.
- **`global_position` vs `position`:** `position` is relative to the parent, `global_position` is in world space. Mixing them up is a very common bug when spawning things.

### 3.7. Math you will use constantly

- **`delta`:** seconds since last frame. Multiply any per-second quantity by it (`position.x += speed * delta`) so behavior doesn't depend on framerate.
- **`lerp(a, b, t)`:** linear interpolation, blends from a to b by t (0..1). `lerp(current, target, 5.0 * delta)` is a quick smoothing idiom.
- **`move_toward(from, to, step)`:** moves a value toward a target by at most `step`; ideal for acceleration/friction.
- **`clamp(x, min, max)`:** limits a value to a range.
- **`Vector3.normalized()`:** same direction, length 1. Needed so diagonal movement isn't faster.
- **`direction_to()`, `distance_to()`:** between two vectors/positions.
- **`look_at(target)`:** rotates a node to face a point.
- **Basis / Transform3D:** a node's `transform` holds its position + rotation + scale. `transform.basis.z` is the node's local Z axis in world space (remember forward is -Z).

### 3.8. Resources as data (custom resource scripts)

```gdscript
class_name ItemStats
extends Resource

@export var display_name: String
@export var damage: int = 1
@export var icon: Texture2D
```

Right-click in FileSystem > New Resource > ItemStats creates a `.tres` file you edit in the Inspector. Any script can then `@export var stats: ItemStats`. This separates **data** (resource) from **behavior** (node/script) and is the idiomatic way to define weapons, enemies, dialogue, etc.

### 3.9. Autoloads (global singletons) in practice

Project Settings > Globals (Autoload) > add a script/scene and give it a name, e.g. `Game`. It is then reachable everywhere as `Game.score`.

Good uses: game state, save/load, audio manager, scene transitions, a global **event bus** (a script holding only signals that unrelated nodes emit and listen to):

```gdscript
# events.gd (autoload named "Events")
extends Node
signal enemy_killed(enemy)
```

Bad uses: dumping everything global. Overuse makes code tangled and hard to test, because anything can touch anything.

### 3.10. Inheritance and composition

```gdscript
class_name Enemy
extends CharacterBody3D

var health := 10

func take_damage(n: int) -> void:
    health -= n
```

```gdscript
extends Enemy

func take_damage(n: int) -> void:
    super(n)
    play_hurt_sound()
```

Scenes can also inherit (New Inherited Scene). **Composition** (small child nodes each doing one job, e.g. a `HealthComponent` node) is usually preferred over deep inheritance chains, and fits Godot's node model naturally.

### 3.11. Duck typing and safe calls

```gdscript
if body.has_method("take_damage"):
    body.take_damage(10)
if body is Enemy:
    body.alert()
if body.is_in_group("enemies"):
    print("An enemy entered the area")
```

This lets an `Area3D` hit anything that *can* take damage without knowing its exact class.

### 3.12. Debugging and tooling

- **`print()`, `print_debug()`, `push_warning()`, `push_error()`:** log to the Output panel; the last two also appear in the Debugger with a stack trace.
- **`assert(condition, "message")`:** stops a debug run if a condition you believe is true isn't.
- **Breakpoints:** click the gutter next to a line number; the game pauses there and the Debugger shows variables and the call stack.
- **Remote Scene tree:** inspect and edit live nodes while the game runs.
- **Profiler / Monitors (Debugger tab):** frame time per function, memory, draw calls, physics objects.
- **Debug > Visible Collision Shapes:** shows colliders at runtime, which solves a large share of "why isn't it colliding" questions.
- **Common error: `Invalid access to property or key on a base value of type 'Nil'`**: a variable is `null`, usually a node path that didn't resolve or an `@onready` used too early.

### 3.13. Performance habits

- Don't call `get_node`/`$` every frame; cache in an `@onready` variable.
- Disable processing on nodes that don't need it.
- Use typed GDScript.
- Prefer signals over polling (checking a condition every frame).
- Use object pooling (reuse bullets) only after profiling shows spawn cost is a real problem.

### 3.14. GDScript vs C# vs C++ (GDExtension)

- **GDScript:** tightest editor integration, fastest iteration, no compile step. Best default.
- **C#:** requires the .NET build of Godot; stronger tooling and raw speed for heavy logic; slightly more friction (compile step, some features lag behind GDScript).
- **GDExtension (C++/Rust):** native code loaded as a library, no engine recompile. For performance-critical systems or wrapping native libraries.

You can mix them in one project.

### 3.15. Style conventions (official style guide)

- Files and variables/functions: `snake_case` (`player_controller.gd`, `take_damage`)
- Classes and nodes: `PascalCase` (`class_name PlayerController`)
- Constants and enum values: `CONSTANT_CASE`
- Private-by-convention members start with `_` (`_velocity_cache`); GDScript has no true private.
- Order inside a script: `class_name`, `extends`, docstring, signals, enums, constants, `@export` vars, regular vars, `@onready` vars, built-in callbacks, public methods, private methods.

### 3.16. Common beginner pitfalls (checklist)

1. Forgetting `* delta` on per-second values.
2. Using `_process` for physics movement.
3. Using `$Node` in a variable initializer without `@onready`.
4. Forgetting `add_child()` after `instantiate()`.
5. Mixing `position` and `global_position`.
6. Shared Resources being edited unintentionally (use Make Unique / `duplicate()`).
7. Freeing a node with `free()` instead of `queue_free()`.
8. Collision not working because of missing CollisionShape or wrong layer/mask.
9. Assuming forward is +Z (it is -Z).
10. Not disconnecting signals from long-lived nodes to short-lived ones (leaks and errors).

---

<a id="4-state-machines"></a>
## 4. State Machines

### Related notes

- [GDScript deep dive](020_scripting-and-architecture.md#3-scripting-deep-dive) — signals and script organization.

### 4.1. Why state machines?

A state machine represents behavior as named modes (for example idle, run, or jump) and defines which transitions are allowed. It keeps mutually exclusive behavior from becoming a tangled set of booleans.

### 4.2. Level 1: enum + match (start here)

```gdscript
enum State { IDLE, RUN }
var state := State.IDLE

func _physics_process(delta: float) -> void:
    match state:
        State.IDLE:
            if Input.is_action_just_pressed("move"):
                state = State.RUN
        State.RUN:
            move_and_slide()
```

### 4.3. Level 2: nodes as states (the idiomatic Godot way)

Use child nodes to encapsulate larger state behaviors. A state machine node chooses the active child and manages entry and exit callbacks.

### 4.4. Which to choose?

Start with an enum for a small state set; use child state nodes when modes have substantial logic and lifecycle needs.

### 4.5. Design tips

Keep transitions explicit, give each state a focused responsibility, and avoid using state objects where a simple boolean or variable is clearer.

### 4.6. Common mistakes

- Allowing several exclusive states to be active at once.
- Hiding transitions across unrelated scripts.

