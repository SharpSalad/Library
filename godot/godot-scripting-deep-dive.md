# Godot Scripting Deep Dive

Last reviewed: 2026-12-01

## Related notes

- [Godot primer](godot-primer.md) — the node/scene model and essential GDScript overview.
- [Godot tips](godot-tips.md) — editor workflow and practical reminders.
- [State machines](godot-state-machines.md) — organizing behavior into explicit states.


Companion to [Godot Primer](godot-primer.md) (section 4). Assumes Godot 4.x. Each concept is briefly explained when introduced.

## 1. GDScript fundamentals

### Variables, constants, and types

```gdscript
var health: Variant = 100   # dynamic type: can hold values of different types later
var speed: float = 6.0      # static type: assignments must be compatible with float
var jump := 5.0             # ":=" infers the type from the value (float here), then locks it
const MAX_HEALTH = 100      # constant: cannot change, evaluated at load time
```

**Why type things?** Types give the editor better autocomplete and let the parser catch many incompatible assignments before you run the game. Typed code can also be faster in some cases, but do not assume a measurable speedup without profiling.

Common built-in types: `int`, `float`, `bool`, `String`, `Vector2`, `Vector3` (a group of 2 or 3 floats, used for positions, directions, velocities), `Array`, `Dictionary`, `Color`, `NodePath`, and `Variant` (a value that can hold different types).

### Typed collections

```gdscript
var enemies: Array[Enemy] = []                 # array that only accepts Enemy
var scores: Dictionary = {"alice": 10}         # key -> value lookup
```

An `Array` is an ordered list; a `Dictionary` is a lookup table. Typed arrays give you autocomplete on elements.

### Control flow

```gdscript
if health <= 0:
    die()
elif health < 20:
    show_warning()

for i in 5:                 # 0,1,2,3,4
    print(i)
for enemy in enemies:       # iterate a collection
    enemy.alert()
while cooldown > 0.0:
    cooldown -= 0.1

match state:                # like switch, but with pattern matching; no fall-through
    "idle": play_idle()
    "run": play_run()
    _: pass                 # "_" is the default case
```

Indentation (tabs by default) defines blocks, as in Python.

### Functions

```gdscript
func take_damage(amount: int, source: Node = null) -> void:
    health -= amount
    # `source` may be null when damage has no specific origin.
```

`-> void` means "returns nothing". `source: Node = null` is a parameter with a default value, so callers may omit it.

### Enums

```gdscript
enum State { IDLE, RUN, JUMP }
var state: State = State.IDLE
```

An enum gives readable names to integer values, which is safer than raw strings or numbers for state tracking.

### Inner classes and `class_name`

```gdscript
class_name Player           # registers this script as a global type named Player
extends CharacterBody3D
```

With `class_name`, other scripts can write `var p: Player`, and the type appears in the editor's "Create Node" dialog. Without it, you would have to `preload` the script file to reference it.

## 2. Annotations (the `@` keywords)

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

## 3. The full callback set

Beyond the ones in the primer:

- **`_init()`:** runs when the object is *constructed*, before it is in the tree. Children and the scene tree are not available. Use `_ready()` for almost everything.
- **`_enter_tree()` / `_exit_tree()`:** fire when the node joins or leaves the tree. `_enter_tree` runs parent-first (opposite of `_ready`), `_exit_tree` is where you clean up connections to things outside your scene.
- **`_ready()`:** called after this node and its children enter the tree. By default it runs only once for that node; removing and re-adding it does not run `_ready()` again unless you call `request_ready()` first.
- **`_process(delta)` vs `_physics_process(delta)`:** see primer. Rule of thumb: movement and collision in physics, camera smoothing/animation/UI in process.
- **`_input(event)` / `_unhandled_input(event)` / `_unhandled_key_input(event)`:** input flows through these in order; the first to mark the event handled stops it.
- **`_notification(what)`:** low-level hook for engine events (e.g. `NOTIFICATION_WM_CLOSE_REQUEST`, `NOTIFICATION_PAUSED`).

Callbacks can be turned on/off: `set_process(false)` stops `_process` for that node, which is a cheap optimization for idle nodes.

## 4. Finding and referencing nodes safely

```gdscript
$Mesh                          # relative path shortcut
$"Path/With Spaces/Node"       # quote if the name has spaces/special chars
%Player                        # Unique Name: right-click a node > "Access as Unique Name"
get_node("../Sibling")         # ".." = parent
get_parent()
get_tree().get_first_node_in_group("player")
```

**Why `%UniqueName` matters:** `$A/B/C` breaks the moment you reorganize the tree. A unique name is found anywhere inside the same scene regardless of position, so it survives refactoring.

**Exported node references** are the most robust option:

```gdscript
@export var target: Node3D     # assign by dragging in the Inspector
```

This makes the dependency explicit and visible instead of hidden in a string path.

## 5. Signals in depth

A signal is a named event a node can emit. Listeners subscribe by connecting a function (a **callable**) to it.

```gdscript
signal health_changed(new_value: int, max_value: int)   # signals can carry arguments

func take_damage(n: int) -> void:
    health -= n
    health_changed.emit(health, MAX_HEALTH)
```

Connecting in code:

```gdscript
player.health_changed.connect(_on_health_changed)
player.health_changed.connect(_on_health_changed, CONNECT_ONE_SHOT)  # auto-disconnect after first call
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
    await get_tree().create_timer(0.1).timeout   # wait 0.1 s
    modulate = Color.WHITE

await animation_player.animation_finished
```

This is Godot's equivalent of Unreal's Delay node or latent actions, and it replaces most hand-written timers.

**Common pitfall:** connecting the same function twice raises an error; check `is_connected()` or connect once in `_ready()`.

## 6. Instancing scenes from code

```gdscript
const BULLET := preload("res://bullet/bullet.tscn")   # loaded at script-compile time

func shoot() -> void:
    var b := BULLET.instantiate()      # create a copy of the scene's node tree
    b.global_position = $Muzzle.global_position
    get_tree().current_scene.add_child(b)   # it is NOT alive until added to the tree
```

- **`preload(path)`:** loads at compile time; path must be a constant string. Fast, best for known assets.
- **`load(path)`:** loads at runtime; path can be a variable. Use for dynamic choices.
- **`instantiate()`:** makes a new live copy (like Unreal's SpawnActor).
- **`queue_free()`:** removes a node safely at the end of the current frame. Never call `free()` on a node in the tree unless you know why: other code may still be touching it this frame.
- **`global_position` vs `position`:** `position` is relative to the parent, `global_position` is in world space. Mixing them up is a very common bug when spawning things.

## 7. Math you will use constantly

- **`delta`:** seconds since last frame. Multiply any per-second quantity by it (`position.x += speed * delta`) so behavior doesn't depend on framerate.
- **`lerp(a, b, t)`:** linear interpolation, blends from a to b by t (0..1). `lerp(current, target, 5.0 * delta)` is a quick smoothing idiom.
- **`move_toward(from, to, step)`:** moves a value toward a target by at most `step`; ideal for acceleration/friction.
- **`clamp(x, min, max)`:** limits a value to a range.
- **`Vector3.normalized()`:** same direction, length 1. Needed so diagonal movement isn't faster.
- **`direction_to()`, `distance_to()`:** between two vectors/positions.
- **`look_at(target)`:** rotates a node to face a point.
- **Basis / Transform3D:** a node's `transform` holds its position + rotation + scale. `transform.basis.z` is the node's local Z axis in world space (remember forward is -Z).

## 8. Resources as data (custom resource scripts)

```gdscript
class_name ItemStats
extends Resource

@export var display_name: String
@export var damage: int = 1
@export var icon: Texture2D
```

Right-click in FileSystem > New Resource > ItemStats creates a `.tres` file you edit in the Inspector. Any script can then `@export var stats: ItemStats`. This separates **data** (resource) from **behavior** (node/script) and is the idiomatic way to define weapons, enemies, dialogue, etc.

## 9. Autoloads (global singletons) in practice

Project Settings > Globals (Autoload) > add a script/scene and give it a name, e.g. `Game`. It is then reachable everywhere as `Game.score`.

Good uses: game state, save/load, audio manager, scene transitions, a global **event bus** (a script holding only signals that unrelated nodes emit and listen to):

```gdscript
# events.gd (autoload named "Events")
extends Node
signal enemy_killed(enemy)
```

Bad uses: dumping everything global. Overuse makes code tangled and hard to test, because anything can touch anything.

## 10. Inheritance and composition

```gdscript
class_name Enemy
extends CharacterBody3D

var health := 10

func take_damage(n: int) -> void:
    health -= n
```

```gdscript
extends Enemy               # Goblin inherits everything from Enemy

func take_damage(n: int) -> void:
    super(n)                # call Enemy.take_damage(n) before adding behavior
    play_hurt_sound()
```

Scenes can also inherit (New Inherited Scene). **Composition** (small child nodes each doing one job, e.g. a `HealthComponent` node) is usually preferred over deep inheritance chains, and fits Godot's node model naturally.

## 11. Duck typing and safe calls

```gdscript
if body.has_method("take_damage"):
    body.take_damage(10)
if body is Enemy:           # type check
    body.alert()            # body is narrowed to Enemy inside this branch
if body.is_in_group("enemies"):
    print("An enemy entered the area")
```

This lets an `Area3D` hit anything that *can* take damage without knowing its exact class.

## 12. Debugging and tooling

- **`print()`, `print_debug()`, `push_warning()`, `push_error()`:** log to the Output panel; the last two also appear in the Debugger with a stack trace.
- **`assert(condition, "message")`:** stops a debug run if a condition you believe is true isn't.
- **Breakpoints:** click the gutter next to a line number; the game pauses there and the Debugger shows variables and the call stack.
- **Remote Scene tree:** inspect and edit live nodes while the game runs.
- **Profiler / Monitors (Debugger tab):** frame time per function, memory, draw calls, physics objects.
- **Debug > Visible Collision Shapes:** shows colliders at runtime, which solves a large share of "why isn't it colliding" questions.
- **Common error: `Invalid access to property or key on a base value of type 'Nil'`**: a variable is `null`, usually a node path that didn't resolve or an `@onready` used too early.

## 13. Performance habits

- Don't call `get_node`/`$` every frame; cache in an `@onready` variable.
- Disable processing on nodes that don't need it.
- Use typed GDScript.
- Prefer signals over polling (checking a condition every frame).
- Use object pooling (reuse bullets) only after profiling shows spawn cost is a real problem.

## 14. GDScript vs C# vs C++ (GDExtension)

- **GDScript:** tightest editor integration, fastest iteration, no compile step. Best default.
- **C#:** requires the .NET build of Godot; stronger tooling and raw speed for heavy logic; slightly more friction (compile step, some features lag behind GDScript).
- **GDExtension (C++/Rust):** native code loaded as a library, no engine recompile. For performance-critical systems or wrapping native libraries.

You can mix them in one project.

## 15. Style conventions (official style guide)

- Files and variables/functions: `snake_case` (`player_controller.gd`, `take_damage`)
- Classes and nodes: `PascalCase` (`class_name PlayerController`)
- Constants and enum values: `CONSTANT_CASE`
- Private-by-convention members start with `_` (`_velocity_cache`); GDScript has no true private.
- Order inside a script: `class_name`, `extends`, docstring, signals, enums, constants, `@export` vars, regular vars, `@onready` vars, built-in callbacks, public methods, private methods.

## 16. Common beginner pitfalls (checklist)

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
