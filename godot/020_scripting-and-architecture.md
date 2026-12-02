# Scripting and Architecture

**Index:** [Table of Contents](000_table-of-contents.md) · [Foundations](010_foundations.md) · [Gameplay and AI](030_gameplay-and-ai.md) · [Animation](040_animation.md) · [Rendering and World](050_rendering-and-world.md) · [UI and Audio](060_ui-and-audio.md) · [Data and Delivery](070_data-and-delivery.md)

<a id="5-coroutines-and-tweening"></a>
## 5. Coroutines and Tweening

Companion to the primer section and the scripting deep dive section. This covers how to do things *over time*: waiting, sequencing, and animating values. If you come from Unreal this is the equivalent of the **Delay** node, **Timelines** and **Lerp/Curve** workflows. Shortcuts are macOS first, then Windows/Linux.

Related notes: [authored animation timelines](040_animation.md#13-animation), [VFX recipes](050_rendering-and-world.md#16-visual-effects), [audio crossfades](060_ui-and-audio.md#18-audio), and [camera smoothing](030_gameplay-and-ai.md#11-camera).

---

### 5.1. The problem

Game code runs once per frame. Anything that should take time ("flash red for 0.2 s, then fade out") has to be spread across frames. There are four main tools in Godot:

| Need | Tool |
|---|---|
| Wait, then continue a function | `await` (coroutine) |
| Run something repeatedly or after a delay, as a node | `Timer` node |
| Animate a value or property from A to B in code | `Tween` |
| Authored, editable, multi-track timeline | `AnimationPlayer` |

---

### 5.2. Coroutines with `await`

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

1. **The node is freed while waiting.** If the node is deleted during the wait, the function resumes on a dead object or is simply dropped. Check `is_instance_valid(self)` after long awaits if the node might disappear. (Godot cancels the continuation if the *object* is freed, but any other references you hold may be stale.)
2. **Overlapping runs.** Calling `flash_and_hide()` twice quickly runs two copies interleaved. Guard with a flag, or use a Tween you can kill (see below).
3. **Pausing and time scale.** By default a SceneTree timer processes while the tree is paused and is affected by `Engine.time_scale`. Set the second argument (`process_always`) to `false` to pause with the tree; use the fourth (`ignore_time_scale`) to opt out of time scaling. These are different settings.
4. **Hard to cancel.** There is no built-in "stop this coroutine". If you need cancellation, use a Tween or a state variable.

---

### 5.3. The Timer node

A `Timer` is a node that counts down and emits `timeout`.

- **Wait Time:** seconds.
- **One Shot:** off = repeats forever; on = fires once.
- **Autostart:** starts when the scene loads.

```gdscript
@onready var cooldown: Timer = $AttackCooldown

func attack() -> void:
	if not cooldown.is_stopped():
		return
	do_attack()
	cooldown.start()
```

Use a Timer rather than `await create_timer` when you need to **inspect or cancel** it (`is_stopped()`, `stop()`, `time_left`), see it in the editor, or repeat it. Cooldowns, spawn intervals and AI think-ticks are typical.

---

### 5.4. Tweens: animating values in code

A **Tween** interpolates a property from its current value to a target over time. It is code-driven, needs no editor setup, and is ideal for UI motion, pickups, hit reactions and polish.

```gdscript
func pop_in() -> void:
	scale = Vector2.ZERO
	var tween := create_tween()
	tween.tween_property(self, "scale", Vector2.ONE, 0.3)
```

Reading it: "over 0.3 s, change this node's `scale` to `Vector2.ONE`." The property is named by a **string** (`"scale"`); use `"position:x"` to target one component.

#### Easing and transitions

By default movement is linear (robotic). Two settings shape the feel:

- **Transition (`TRANS_*`)**: the curve family: `SINE`, `QUAD`, `CUBIC`, `BACK` (overshoots), `ELASTIC` (springy), `BOUNCE`.
- **Ease (`EASE_*`)**: where the curve applies: `EASE_IN` (slow start), `EASE_OUT` (slow end), `EASE_IN_OUT`.

```gdscript
func pop_in_springy() -> void:
	var tween := create_tween()
	tween.set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)
	tween.tween_property(self, "scale", Vector2.ONE, 0.35)
```
`BACK` + `EASE_OUT` gives a satisfying overshoot-and-settle for popups. `EASE_OUT` is a good default for things that arrive; `EASE_IN` for things that leave.

#### Sequencing and parallel

Steps run **one after another** by default:
```gdscript
func float_up_and_vanish() -> void:
	var t := create_tween()
	t.tween_property(self, "position:y", -20.0, 0.2).as_relative()
	t.tween_property(self, "modulate:a", 0.0, 0.3)
	t.tween_callback(queue_free)
```

Run steps **together** with `set_parallel`:
```gdscript
func grow_and_fade() -> void:
	var t := create_tween().set_parallel(true)
	t.tween_property(self, "scale", Vector2(1.5, 1.5), 0.3)
	t.tween_property(self, "modulate:a", 0.0, 0.3)
```
Or mix: `.chain()` starts a new sequential step after a parallel group; `.parallel()` makes one single step run alongside the previous.

Other helpers:
- `tween_interval(sec)`: a pause in the sequence.
- `tween_callback(callable)`: call a function at that point.
- `tween_method(callable, from, to, sec)`: call a function with an interpolated value each frame. Use it for anything that is not a plain property (e.g. a shader parameter via a setter).
- `set_loops(n)`: repeat; `set_loops()` loops forever.
- `as_relative()`: treat the target as an offset from the current value.
- `from(value)`: start from a given value instead of the current one.

#### Killing and restarting

A tween keeps running until done. Starting a second tween on the same property causes a fight. The standard pattern:

```gdscript
var _tween: Tween

func show_panel() -> void:
	if _tween:
		_tween.kill()          # stop the old one
	_tween = create_tween()
	_tween.tween_property(self, "modulate:a", 1.0, 0.25)
```

**Tween lifetime and binding:** `create_tween()` called on a `Node` is bound to that node, so it is killed if the node is freed. By contrast, `get_tree().create_tween()` creates a tree-owned tween with no node binding; it can keep running after the initiating node disappears. Bind it explicitly with `tween.bind_node(node)` (or create it from that node) when cleanup should follow a particular node. Choose an unbound tween only when its lifetime should outlast its caller. Pause behavior is separate from binding: tree pause modes determine whether a bound tween continues while paused.

**Tweens are not reusable.** Once finished, create a new one. (This differs from Godot 3's `Tween` *node*, which older tutorials still show. If a tutorial adds a Tween node to the scene, it is for Godot 3.)

#### Pause behavior

By default tweens pause with the tree. `tween.set_pause_mode(Tween.TWEEN_PAUSE_PROCESS)` makes it ignore pause, useful for menu animations.

---

### 5.5. The Unreal Timeline equivalent

An Unreal **Timeline** is a node with curves that plays over a duration and outputs values you wire to things. Godot has no single identical node; you pick by how much authoring you need.

| Unreal Timeline use | Godot equivalent |
|---|---|
| Float track driving a lerp (door opening) | **Tween** with `tween_property`, or `AnimationPlayer` |
| Custom curve shape | **`Curve` resource** sampled by time, or a Tween with a transition |
| Multi-track sequence (move, light, sound, event) | **`AnimationPlayer`**, which can key any property, call methods and play audio |
| Play / Reverse / Stop controls | `AnimationPlayer.play()`, `play_backwards()`, `stop()`; a Tween can only play forward, so create a new one for reversing |
| Event track | **Call Method Track** in `AnimationPlayer` |

#### Using a `Curve` resource

When you want a hand-drawn shape:
```gdscript
@export var ease_curve: Curve            # edit visually in the Inspector
@export var duration := 1.0              # seconds for the whole move
@export var start := Vector3.ZERO
@export var end := Vector3(0, 2, 0)

var t := 0.0
func _process(delta: float) -> void:
	t = min(t + delta / duration, 1.0)
	var eased := ease_curve.sample(t)     # input 0..1, output is your curve
	position = start.lerp(end, eased)
```
Click the exported Curve in the Inspector and a curve editor opens: drag points, change tangents. `Curve.sample(x)` reads the value at `x`. There is also `Gradient` for color ramps and `Curve2D`/`Curve3D` for paths.

#### Using `AnimationPlayer` as a timeline

It is the closest to Unreal's Timeline: open the Animation panel at the bottom, add tracks for any property of any node, key values, add Call Method keys. It is covered in the animation section. Prefer it when a designer-style, visual, repeatable sequence is wanted (cutscene beats, a door with sound and light).

---

### 5.6. Choosing between them

- **"Do X after N seconds"** -> `await get_tree().create_timer(n).timeout`
- **Cooldown / repeating tick** -> `Timer` node
- **Polish on a value (UI pop, fade, bob, shake)** -> `Tween`
- **Reusable authored sequence with several tracks** -> `AnimationPlayer`
- **Continuous smoothing toward a target** -> `lerp` / `move_toward` in `_process` with `delta`
- **Step-by-step gameplay sequence** (cutscene logic) -> a coroutine chaining `await`s on tweens, animations and signals

#### A combined example
```gdscript
func open_chest() -> void:
	animation_player.play("open")
	await animation_player.animation_finished
	var t := create_tween()
	t.tween_property($Loot, "position:y", 1.0, 0.4).as_relative()
	await t.finished
	Events.loot_revealed.emit(self)
```

---

### 5.7. Frame-rate independent smoothing

A common mistake is `position = position.lerp(target, 0.1)` every frame. It runs faster on a 144 Hz screen than a 60 Hz one. Use:

```gdscript
func _process(delta: float) -> void:
	position = position.lerp(target, 1.0 - exp(-speed * delta))
```
`speed` around 5-15 feels natural. The `exp` term makes the result the same regardless of frame rate. (See [camera smoothing](030_gameplay-and-ai.md#11-camera) for its use in a camera.)

---

### 5.8. Common mistakes

1. **Forgetting `await`** when calling a coroutine whose result you need.
2. **Two tweens on the same property** fighting. Kill the old one first.
3. **Reusing a finished tween.** Create a fresh one.
4. **Unbound tree tweens outliving their owner.** Create a tween from the owning node or call `bind_node()` when freeing that node should stop it.
5. **Following Godot 3 tutorials** that add a Tween node.
6. **Delaying with a long chain of timers** for complex sequences. Use `AnimationPlayer` or a tween chain.
7. **Tween on a node that gets freed.** Fine for node-bound tweens, but callbacks referencing other freed objects will error.
8. **Animating in `_process` what a Tween would do** in two lines.
9. **Pause surprises.** Decide whether UI tweens should ignore pause.
10. **Using the wrong property string.** `"position:x"` works; `"position.x"` does not.

---

<a id="6-gameflow"></a>
## 6. Gameflow

Companion to [project structure](010_foundations.md#3-project-structure), the source of truth for the project folder layout, and [state machines](#9-state-machines). Assumes Godot 4.x.

Last reviewed: 2026-12-01.

Related notes: [UI and pausing](060_ui-and-audio.md#17-ui), [saving](070_data-and-delivery.md#19-saving-and-exporting), [AI](030_gameplay-and-ai.md#10-ai), and [project structure](010_foundations.md#3-project-structure).

### 6.1. The problem Godot leaves to you

Unreal gives you a ready-made framework: GameMode, GameState, PlayerController, Pawn, PlayerState, HUD, GameInstance. Godot gives you **none of that**. There is only the SceneTree and nodes. This is freeing, but a new project with no structure turns into spaghetti: the player reaches into the HUD, the HUD reaches into the level, everything reaches into everything.

**Gameflow** is the question "how does the game move between states and who owns what?": boot, main menu, loading, playing, paused, game over, next level. This file proposes a small, sturdy framework you can copy, with Unreal equivalents so you can map your existing mental model.

### 6.2. Unreal to Godot mapping

| Unreal | Godot equivalent |
|---|---|
| GameInstance | An **autoload** (e.g. `Game`) that lives for the whole run |
| GameMode | A script on the **level's root node** (rules for this level) |
| GameState | A node/autoload holding shared match data (score, wave) |
| PlayerController | A separate node/script that turns input into commands (optional) |
| Pawn / Character | The **Player scene** (`CharacterBody3D`) |
| PlayerState | Data on the player or a `Resource` |
| HUD / UMG | A `CanvasLayer` scene (see the UI section) |
| Level / Map | A scene (`.tscn`) |
| Subsystems | Autoloads |
| Gameplay Tags | Groups, enums, `StringName` constants |
| Event Dispatchers | Signals |

You do not need all of these. Add a piece only when a real problem asks for it.

### 6.3. Scenes and the lifecycle of a run

The typical flow of a small game:

```
Boot  ->  Main Menu  ->  (Loading)  ->  Level  ->  Game Over / Victory  ->  Main Menu
                                           ^           |
                                           |-- Pause <-|
```

Each box is a **scene**. Moving between them is a **scene change**. Two ways to do it:

1. **Replace the whole scene:** `get_tree().change_scene_to_file("res://levels/level_01/level_01.tscn")`. Simple and fine for small games. The old scene is freed completely.
2. **A persistent Main scene that swaps children:** a `Main` scene is always loaded and you add or remove the current Level/Menu as its child. This keeps persistent things (HUD, music, transition effects) alive across levels and gives you full control. Recommended once you have more than a couple of screens.

#### Persistent Main scene

For a persistent Main scene, use a root with World, UI, and Transition children as shown in the small scene-tree sketch in subsection 6.3. **Put the scene and script in the folder structure from [project structure](010_foundations.md#3-project-structure), which is the source of truth**; this note explains runtime ownership, not a second directory convention.

Autoloads (Project Settings → Globals):

| Autoload | Role |
|---|---|
| `Game` | Game state machine, scene switching, run data |
| `Events` | Event bus: signals only |
| `Audio` | Music and sound playback |
| `Save` | Save/load (see the saving and exporting section) |

Keep this list short. Four is plenty for most games.

### 6.4. The Game autoload: a top-level state machine

The game itself has states, and it is the same pattern as the state machines section, one level up.

```gdscript
# game.gd (autoload named "Game")
extends Node

enum State { BOOT, MENU, LOADING, PLAYING, PAUSED, GAME_OVER }

signal state_changed(old_state: State, new_state: State)

var state: State = State.BOOT

func change_state(new_state: State) -> void:
    if new_state == state:
        return
    var old := state
    state = new_state
    get_tree().paused = (new_state == State.PAUSED)
    state_changed.emit(old, new_state)
```

Other nodes react to `state_changed`. The HUD shows the pause menu when the state becomes `PAUSED`; the audio manager swaps music. Nobody needs a reference to anybody else. Setting `get_tree().paused` in one place avoids the classic bug of the game being paused with no way to unpause (see Pausing in the UI section).

### 6.5. Loading and switching levels

```gdscript
# In Main (main.gd)
@onready var world: Node = $World
var current_level: Node

func load_level(path: String) -> void:
    if current_level:
        current_level.queue_free()          # remove the old level safely
        await current_level.tree_exited     # wait until it is really gone
    var packed := load(path) as PackedScene
    if packed == null:
        push_error("Could not load level: %s" % path)
        return
    current_level = packed.instantiate()
    world.add_child(current_level)
```

- `PackedScene` is the resource type for a `.tscn` file; `instantiate()` makes a live copy.
- `await current_level.tree_exited` pauses this function until the old level is out of the tree, so two levels never coexist for a frame.
- **Fade transition:** tween an overlay's alpha to 1, switch the level, then tween it back to 0. Use `await` on the tween's `finished` signal.

#### Loading big scenes without freezing

`load()` blocks the game while it reads the file. For large levels use threaded loading: start the request once, then poll it every frame until it is done.

```gdscript
var loading_path := ""

func start_loading(path: String) -> void:
    loading_path = path
    ResourceLoader.load_threaded_request(path)   # starts loading on a background thread

func _process(_delta: float) -> void:
    if loading_path.is_empty():
        return
    var progress := []
    var status := ResourceLoader.load_threaded_get_status(loading_path, progress)
    if status == ResourceLoader.THREAD_LOAD_LOADED:
        var packed := ResourceLoader.load_threaded_get(loading_path) as PackedScene
        loading_path = ""
        # instantiate packed and add it to the tree, as in load_level()
```

`progress[0]` is a 0 to 1 value for a loading bar. You only need this for big levels; skip it in early development.

### 6.6. The level as GameMode

Each level has a root script that defines *this level's rules*: spawn the player, start waves, detect victory. That replaces Unreal's GameMode.

```
Level1 (Node3D)                  <- level.gd  (the "game mode")
├── Environment (WorldEnvironment, DirectionalLight3D)
├── Geometry (StaticBody3D ...)
├── SpawnPoints (Node3D)
│   └── PlayerStart (Marker3D)
├── Enemies (Node3D)
└── Camera rig
```

```gdscript
# level.gd
extends Node3D

const PLAYER := preload("res://characters/player/player.tscn")

@onready var start: Marker3D = %PlayerStart

func _ready() -> void:
    var player := PLAYER.instantiate()
    add_child(player)
    player.global_position = start.global_position
    player.died.connect(_on_player_died)
    Events.level_started.emit(self)

func _on_player_died() -> void:
    Game.change_state(Game.State.GAME_OVER)
```

This is also the benefit of the **macOS Cmd+R / Windows/Linux F6** run-current-scene workflow: because the level spawns its own player, you can press run on any level and it works in isolation, with no menu needed.

### 6.7. Communication rules (so it does not become spaghetti)

1. **Call down:** a parent calls functions on its children.
2. **Signal up:** a child announces events; it never references its parent.
3. **Events bus for distant nodes:** things in different scenes (player and HUD) talk through the `Events` autoload.
4. **Data in Resources:** shared, inspectable data (stats, settings) lives in `.tres` files.
5. **Autoloads for services, not for everything:** use them for things that are genuinely global and always present.

```gdscript
# events.gd (autoload named "Events")
extends Node

signal level_started(level: Node)
signal player_health_changed(current: int, maximum: int)
signal enemy_killed(enemy: Node)
signal score_changed(new_score: int)
```

```gdscript
# anywhere: announce
Events.enemy_killed.emit(self)

# anywhere else: listen
Events.enemy_killed.connect(_on_enemy_killed)
```

**Trade-off:** an event bus decouples nodes, but if overused it hides who depends on what. Prefer a direct signal when two nodes are in the same scene; use the bus across scene boundaries.

### 6.8. Player: input and character separation

For a single-player game, keep input handling inside the Player scene. If you later want AI control, replays or local multiplayer, split it:

- **Input source** (reads keyboard/gamepad, or an AI): produces `move_dir`, `jump_pressed`.
- **Character** (physics body): consumes those values and moves.

That is Unreal's PlayerController/Pawn split, and it is how an enemy can reuse the same movement code as the player (see the AI section). Do not build it on day one; build it when you need a second kind of controller.

### 6.9. Game data and run state

Separate data by lifetime:

| Lifetime | Example | Where |
|---|---|---|
| Forever (across runs) | Settings, unlocks | `ConfigFile` / save file |
| One run | Score, lives, inventory | `Game` autoload or a `RunData` Resource |
| One level | Enemies alive, timer | The level script |
| One object | Health | The node itself |

A `RunData` resource keeps run state in one typed, saveable object:

```gdscript
class_name RunData
extends Resource

@export var score := 0
@export var lives := 3
@export var current_level := 1
```

Start a new run with `Game.run = RunData.new()`, and saving becomes saving one resource (mind the security caveat in the saving and exporting section).

### 6.10. Pause, game over, restart

- **Pause:** `get_tree().paused = true`, and set the pause menu's **Process Mode** to *When Paused* so it still runs.
- **Game over:** change `Game` state, show a screen, offer retry or menu.
- **Restart a level:** `get_tree().reload_current_scene()` re-instantiates the current scene from disk, resetting everything in it. If you use a persistent Main scene, call your own `load_level()` with the same path.
- **Quit:** `get_tree().quit()`. On the web this does nothing useful, so hide the button on web builds with `OS.has_feature("web")`.
- **Anything that must survive a reload** (score, progress) must live outside the level: in the `Game` autoload or a saved resource.

### 6.11. Suggested build order

A sequence that keeps you playable at every step. Do not build the framework before the game.

1. **Player scene** moving and jumping in an empty test level. Run with macOS Cmd+R / Windows/Linux F6.
2. **Camera rig** (the camera section).
3. **A level scene** that spawns the player at a `Marker3D`.
4. **A simple HUD** listening to one signal (the UI section).
5. **Main menu and a scene change** to the level.
6. **Pause menu** and **game over** with restart.
7. **`Game` autoload** with states, once you have 3+ screens.
8. **`Events` bus**, when a direct reference first feels awkward.
9. **First enemy** with a state machine (the state machines section, the AI section).
10. **Save/load** and a test **export** (the saving and exporting section). Export early to catch problems when they are cheap.
11. **Polish:** animation, audio, screen shake, transitions.

### 6.12. Where the files go

Do not create a separate gameflow-specific folder scheme. Follow the feature-based layout in [Godot Project Structure](010_foundations.md#3-project-structure): keep `main.tscn` with its script in a main-scene feature folder; keep level scenes under `levels/`, player and UI scenes in their corresponding feature folders, and globally registered scripts in `autoload/`. The project-structure section owns the layout; this note covers scene lifecycle and responsibilities. Godot does not require these names, so adapt the example consistently rather than maintaining competing trees.

### 6.13. Common pitfalls

1. **Building the whole framework first.** Make the character feel good before architecting menus.
2. **Everything in autoloads.** They become a global junk drawer.
3. **Level referencing the HUD (or vice versa) by node path.** Use signals or the event bus.
4. **Run state stored inside the level**, then lost on restart.
5. **Forgetting to unpause** before changing scene, so the next scene starts frozen.
6. **Pause menu also paused** (Process Mode left on Inherit).
7. **Signals connected to autoloads and never disconnected** from freed nodes. Disconnect in `_exit_tree`, or connect with objects that live as long as the autoload.
8. **Relying on node order in the tree** for logic. Use explicit references or groups.
9. **Testing only from the main menu.** Make every level runnable alone with macOS Cmd+R / Windows/Linux F6 so iteration stays fast.
10. **Not exporting until the end.** Paths, case sensitivity and `user://` behave differently in an exported build.

---

<a id="7-resources"></a>
## 7. Resources

A curated list of documentation, communities, plugins, templates, and prototype assets. Companion to [project structure](010_foundations.md#3-project-structure), [terrain](050_rendering-and-world.md#15-terrain), and [gameflow](#6-gameflow).

Last reviewed: 2026-12-01. Link destinations and compatibility claims are time-sensitive; check upstream before adopting. The Godot Git Plugin's release binaries/build instructions and Terrain3D's current Asset Library listing were checked for this update.

> **Verification scope:** links and compatibility claims can change. Older link checks and approximate star counts in this curated list are not live guarantees; follow the project links and confirm current release, license, and engine support before adoption.

### Official documentation (start here)
- **Godot Docs (stable)**: https://docs.godotengine.org/en/stable/ - the reference. Use the search bar and the "Tutorials" section.
- **Godot Class Reference**: part of the docs. Open any class (e.g. `CharacterBody3D`) to see its properties, methods and signals.
- **Godot Demo Projects**: https://github.com/godotengine/godot-demo-projects - working examples of most features, organized by topic. Reading them is one of the fastest ways to learn idiomatic patterns.
- **GDScript Style Guide**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html - official naming and formatting conventions. Following it makes your code readable to other Godot devs.
- **GDScript Reference**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/index.html - language rules, static typing, exported properties, signals, annotations and documentation comments.

### Blog posts and articles
- **Godot Engine blog**: https://godotengine.org/blog/ (the older `/news/` address still works) - release notes and feature explanations. Read the notes of each release you upgrade to, because APIs change between versions.
- **GDQuest**: https://www.gdquest.com/ - free and paid tutorials on GDScript, shaders and game design. Includes the free in-browser course "Learn GDScript From Zero" and a GDScript formatter (a tool that rewrites code to a consistent style automatically).
- **KidsCanCode Godot Recipes (4.x)**: https://kidscancode.org/godot_recipes/4.x/ - recipe-style practical articles organized by topic. Use the `/4.x/` URL; the root page is just a redirect notice.

### Videos and courses
- **Brackeys**: many older tutorials are still useful for fundamentals, but they target outdated versions, so verify APIs. (Channel status not re-checked.)
- **GDQuest YouTube channel**: short, focused videos on specific techniques.

### Community
- **Godot Forum**: https://forum.godotengine.org/ - official Q&A, active.
- **Godot Discord**: https://discord.gg/godotengine - official server, fast help.
- **Reddit**: https://www.reddit.com/r/godot/ - official subreddit. Search before asking.

### Essential plugins and addons
Addons go in `res://addons/`, installed through `AssetLib` in the editor or copied manually. Two kinds exist, and the difference matters:
- **GDScript addons** are plain scripts: copy them in and they run on any platform, but can break if the engine API changes.
- **C++ / GDExtension addons** are compiled binaries: they must be built for your Godot version and your OS/CPU (e.g. Apple Silicon on macOS, x86_64 on Windows). On an unsupported version they will not load at all.

| Addon | Repo | Type | License | Compatibility (checked 2026-12-01) |
|---|---|---|---|---|
| Godot Git Plugin | https://github.com/godotengine/godot-git-plugin | C++ GDExtension | MIT | Godot Foundation plugin. Install a prebuilt release matching Godot/platform where available. Building from source is optional and requires recursive submodules, SCons, CMake, Perl, and C++17/C90 compilers; follow the repo build instructions. Version control inside the editor. |
| GUT (Godot Unit Test) | https://github.com/bitwes/Gut | GDScript | MIT | GUT 9.x for Godot 4. Match the GUT version to your Godot minor version (e.g. 9.7.1 for 4.7). |
| Terrain3D | https://github.com/TokisanGames/Terrain3D | C++ GDExtension | MIT | Asset Library v1.1.0 listing: Godot 4.5–4.8+, Windows/Linux/macOS/mobile; verify platform/rendering notes (see [terrain guide](050_rendering-and-world.md#15-terrain)). |
| Dialogic | https://github.com/dialogic-godot/dialogic | GDScript | MIT | Godot 4. Dialogue and visual novel system. |
| Beehave | https://github.com/bitbrain/beehave | GDScript | MIT | Use 2.10+ for Godot 4.5+. Behavior trees for AI (see the AI guide). |
| LimboAI | https://github.com/limbonaut/limboai | C++ (module or GDExtension) | MIT | Listed support up to Godot 4.6 - check before upgrading. Behavior trees + hierarchical state machines. |
| Phantom Camera | https://github.com/ramokz/phantom-camera | GDScript | MIT | Godot 4.4+, 2D and 3D. Follow/blend/framing presets, inspired by Unity's Cinemachine (see the camera guide). |

Note: this list is a starting point, not a ranking. Before adopting an addon, check its last update date, its issue tracker and whether it targets your Godot version.

### Template libraries and starter projects

A template is a ready-made project skeleton (menus, scene loading, settings) so you do not rebuild the same plumbing for every game. The trade-off: a template hides decisions. Read its code before adopting it, and delete what you do not need, otherwise you inherit complexity you do not understand.

#### Built into the engine
- **Script templates**: in the Script Editor, creating a new script offers a template choice (for example a basic movement script for `CharacterBody2D` / `CharacterBody3D`). You can add your own templates in the editor's script templates folder, so your team's patterns appear in the "new script" dialog. This is the best place for small reusable patterns.
- **Godot Demo Projects** (see Official documentation): working examples rather than templates, ideal to read and adapt.

#### Community starter projects (confirm upstream before adopting; link/claim checks are not a maintenance guarantee)

| Project | Language | Approx. stars | What it is for |
|---|---|---|---|
| https://github.com/bitbrain/godot-gamejam | GDScript | ~815 | Godot 4 starter for 2D or 3D games, aimed at game jams. Gives menus and scaffolding so you start from a working skeleton. |
| https://github.com/TinyTakinTeller/TakinGodotTemplate | GDScript | ~502 | General Godot 4 project template, inspired by Maaack's template. Contents not inspected, so review before adopting. |
| https://github.com/chickensoft-games/GodotGame | C# | ~431 | For C# users. Sets up debug launch configs, testing locally and in CI, code coverage and dependency update checks. |
| https://github.com/catprisbrey/Cats-Godot4-Modular-Souls-like-Template | GDScript | ~435 | Genre-specific souls-like template. Good to study how a combat and character system is split into loosely coupled parts. |

Maaack's game template (menus, options, scene loading) is commonly recommended and is the inspiration for the Takin template above. It was not verified in this session, so check it yourself before relying on it.

#### Related reference repositories
- **derkork/godot-statecharts**: https://github.com/derkork/godot-statecharts (~1,634 stars) - state charts for Godot 4, a more structured state machine supporting hierarchy (see the state machine guide).
- **gdquest-demos/godot-4-procedural-generation**: https://github.com/gdquest-demos/godot-4-procedural-generation - procedural generation algorithms explained in code.
- **gaea-godot/gaea**: https://github.com/gaea-godot/gaea - procedural generation addon.

#### Cautions
- **Godot version**: many older templates and character controllers target Godot 3 (`KinematicBody`), which Godot 4 replaced with `CharacterBody`. Do not pull those into a Godot 4 project.
- **Licenses**: record the license of every template you adopt in your project notes.
- **Maintenance**: check the last commit date and open issues before building on a template.

### Prototype textures and asset packs

Prototype assets let you block out levels and test gameplay before real art exists. Grid textures matter because you can judge scale, distance and proportion at a glance.

#### Kenney Prototype Textures (a useful starting pack)
- **Pack**: https://kenney.nl/assets/prototype-textures - 75 files in the full pack. License is **CC0** (public domain: free for commercial use, no credit required; optional donations).
- The Godot-packaged version has 13 grid textures in 6 colors, each 1024x1024.
- **Asset Library, textures only**: https://godotengine.org/asset-library/asset/781 - for Godot 4.1+, packaged by Calinou. Source: https://github.com/Calinou/kenney-prototype-textures. Installs to `addons/kenney_prototype_textures/`.
- **Kenney Prototype Tools**: https://godotengine.org/asset-library/asset/1630 - the same textures already applied to cube scenes, for blocking out levels. Source: https://github.com/GeroVeni/kenney_prototype_tools.
- **Dev Blocks**: https://godotengine.org/asset-library/asset/1420 - blocks using Kenney's textures, aligned and scaled properly.

#### Other free texture sources
CC0 or public domain unless noted. Licenses were taken from the Qodot documentation, not checked on each site.
- **AmbientCG**: https://ambientcg.com/
- **Poly Haven**: https://polyhaven.com/textures
- **FreePBR**: https://freepbr.com/
- **OpenGameArt**: https://opengameart.org/textures/all - licenses vary per asset, check each one.

#### Beyond textures
Kenney's site (https://kenney.nl/assets) offers many free CC0 packs: 2D art, 3D models, UI and audio. Browse it to see what is current.

#### Cautions
- **Replace before release**: grid textures are for prototyping only, and leaving them in makes a game look unfinished.
- **License tracking**: CC0 needs no credit, but other licenses (CC-BY for example) do. Record each asset's license in your vault.

---

<a id="8-scripting-deep-dive"></a>
## 8. Scripting Deep Dive

### Related notes

- [Godot primer](010_foundations.md#2-primer) — the node/scene model and essential GDScript overview.
- [Godot tips](010_foundations.md#4-tips) — editor workflow and practical reminders.
- [State machines](#9-state-machines) — organizing behavior into explicit states.

Companion to [Godot Primer](010_foundations.md#2-primer) (subsection 2.4). Assumes Godot 4.x. Each concept is briefly explained when introduced.

### 8.1. GDScript fundamentals

#### Variables, constants, and types

```gdscript
var health: Variant = 100   # dynamic type: can hold values of different types later
var speed: float = 6.0      # static type: assignments must be compatible with float
var jump := 5.0             # ":=" infers the type from the value (float here), then locks it
const MAX_HEALTH = 100      # constant: cannot change, evaluated at load time
```

**Why type things?** Types give the editor better autocomplete and let the parser catch many incompatible assignments before you run the game. Typed code can also be faster in some cases, but do not assume a measurable speedup without profiling.

Common built-in types: `int`, `float`, `bool`, `String`, `Vector2`, `Vector3` (a group of 2 or 3 floats, used for positions, directions, velocities), `Array`, `Dictionary`, `Color`, `NodePath`, and `Variant` (a value that can hold different types).

#### Typed collections

```gdscript
var enemies: Array[Enemy] = []                 # array that only accepts Enemy
var scores: Dictionary = {"alice": 10}         # key -> value lookup
```

An `Array` is an ordered list; a `Dictionary` is a lookup table. Typed arrays give you autocomplete on elements.

#### Control flow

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

#### Functions

```gdscript
func take_damage(amount: int, source: Node = null) -> void:
    health -= amount
    # `source` may be null when damage has no specific origin.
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
class_name Player           # registers this script as a global type named Player
extends CharacterBody3D
```

With `class_name`, other scripts can write `var p: Player`, and the type appears in the editor's "Create Node" dialog. Without it, you would have to `preload` the script file to reference it.

<a id="2-annotations-the-keywords"></a>
### 8.2. Annotations (the `@` keywords)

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

### 8.3. The full callback set

Beyond the ones in the primer:

- **`_init()`:** runs when the object is *constructed*, before it is in the tree. Children and the scene tree are not available. Use `_ready()` for almost everything.
- **`_enter_tree()` / `_exit_tree()`:** fire when the node joins or leaves the tree. `_enter_tree` runs parent-first (opposite of `_ready`), `_exit_tree` is where you clean up connections to things outside your scene.
- **`_ready()`:** called after this node and its children enter the tree. By default it runs only once for that node; removing and re-adding it does not run `_ready()` again unless you call `request_ready()` first.
- **`_process(delta)` vs `_physics_process(delta)`:** see primer. Rule of thumb: movement and collision in physics, camera smoothing/animation/UI in process.
- **`_input(event)` / `_unhandled_input(event)` / `_unhandled_key_input(event)`:** input flows through these in order; the first to mark the event handled stops it.
- **`_notification(what)`:** low-level hook for engine events (e.g. `NOTIFICATION_WM_CLOSE_REQUEST`, `NOTIFICATION_PAUSED`).

Callbacks can be turned on/off: `set_process(false)` stops `_process` for that node, which is a cheap optimization for idle nodes.

### 8.4. Finding and referencing nodes safely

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

### 8.5. Signals in depth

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

### 8.6. Instancing scenes from code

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

### 8.7. Math you will use constantly

- **`delta`:** seconds since last frame. Multiply any per-second quantity by it (`position.x += speed * delta`) so behavior doesn't depend on framerate.
- **`lerp(a, b, t)`:** linear interpolation, blends from a to b by t (0..1). `lerp(current, target, 5.0 * delta)` is a quick smoothing idiom.
- **`move_toward(from, to, step)`:** moves a value toward a target by at most `step`; ideal for acceleration/friction.
- **`clamp(x, min, max)`:** limits a value to a range.
- **`Vector3.normalized()`:** same direction, length 1. Needed so diagonal movement isn't faster.
- **`direction_to()`, `distance_to()`:** between two vectors/positions.
- **`look_at(target)`:** rotates a node to face a point.
- **Basis / Transform3D:** a node's `transform` holds its position + rotation + scale. `transform.basis.z` is the node's local Z axis in world space (remember forward is -Z).

### 8.8. Resources as data (custom resource scripts)

```gdscript
class_name ItemStats
extends Resource

@export var display_name: String
@export var damage: int = 1
@export var icon: Texture2D
```

Right-click in FileSystem > New Resource > ItemStats creates a `.tres` file you edit in the Inspector. Any script can then `@export var stats: ItemStats`. This separates **data** (resource) from **behavior** (node/script) and is the idiomatic way to define weapons, enemies, dialogue, etc.

### 8.9. Autoloads (global singletons) in practice

Project Settings > Globals (Autoload) > add a script/scene and give it a name, e.g. `Game`. It is then reachable everywhere as `Game.score`.

Good uses: game state, save/load, audio manager, scene transitions, a global **event bus** (a script holding only signals that unrelated nodes emit and listen to):

```gdscript
# events.gd (autoload named "Events")
extends Node
signal enemy_killed(enemy)
```

Bad uses: dumping everything global. Overuse makes code tangled and hard to test, because anything can touch anything.

### 8.10. Inheritance and composition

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

### 8.11. Duck typing and safe calls

```gdscript
if body.has_method("take_damage"):
    body.take_damage(10)
if body is Enemy:           # type check
    body.alert()            # body is narrowed to Enemy inside this branch
if body.is_in_group("enemies"):
    print("An enemy entered the area")
```

This lets an `Area3D` hit anything that *can* take damage without knowing its exact class.

### 8.12. Debugging and tooling

- **`print()`, `print_debug()`, `push_warning()`, `push_error()`:** log to the Output panel; the last two also appear in the Debugger with a stack trace.
- **`assert(condition, "message")`:** stops a debug run if a condition you believe is true isn't.
- **Breakpoints:** click the gutter next to a line number; the game pauses there and the Debugger shows variables and the call stack.
- **Remote Scene tree:** inspect and edit live nodes while the game runs.
- **Profiler / Monitors (Debugger tab):** frame time per function, memory, draw calls, physics objects.
- **Debug > Visible Collision Shapes:** shows colliders at runtime, which solves a large share of "why isn't it colliding" questions.
- **Common error: `Invalid access to property or key on a base value of type 'Nil'`**: a variable is `null`, usually a node path that didn't resolve or an `@onready` used too early.

### 8.13. Performance habits

- Don't call `get_node`/`$` every frame; cache in an `@onready` variable.
- Disable processing on nodes that don't need it.
- Use typed GDScript.
- Prefer signals over polling (checking a condition every frame).
- Use object pooling (reuse bullets) only after profiling shows spawn cost is a real problem.

### 8.14. GDScript vs C# vs C++ (GDExtension)

- **GDScript:** tightest editor integration, fastest iteration, no compile step. Best default.
- **C#:** requires the .NET build of Godot; stronger tooling and raw speed for heavy logic; slightly more friction (compile step, some features lag behind GDScript).
- **GDExtension (C++/Rust):** native code loaded as a library, no engine recompile. For performance-critical systems or wrapping native libraries.

You can mix them in one project.

### 8.15. Style conventions (official style guide)

- Files and variables/functions: `snake_case` (`player_controller.gd`, `take_damage`)
- Classes and nodes: `PascalCase` (`class_name PlayerController`)
- Constants and enum values: `CONSTANT_CASE`
- Private-by-convention members start with `_` (`_velocity_cache`); GDScript has no true private.
- Order inside a script: `class_name`, `extends`, docstring, signals, enums, constants, `@export` vars, regular vars, `@onready` vars, built-in callbacks, public methods, private methods.

### 8.16. Common beginner pitfalls (checklist)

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

<a id="9-state-machines"></a>
## 9. State Machines

### Related notes

- [Godot primer](010_foundations.md#2-primer) — nodes, scenes, and GDScript basics.
- [Godot animation](040_animation.md#13-animation) — AnimationTree setup and playback.
- [GDScript deep dive](#8-scripting-deep-dive) — signals and script organization.

### 9.1. Why state machines?

A character does different things at different times: idle, run, jump, fall, attack, get hurt. The naive approach is a pile of booleans (`is_jumping`, `is_attacking`, `is_hurt`) checked with nested `if`s. This breaks down fast: what happens if `is_jumping` and `is_attacking` are both true? Every new feature multiplies the number of combinations you must reason about.

A **state machine** fixes this with one rule: the object is in **exactly one state at a time**. Each state owns its own behavior, and the rules for moving between states are explicit. Bugs become local: "falling feels wrong" means you open the Fall state and nothing else.

Unreal equivalent: an Animation State Machine, or a hand-rolled enum plus switch in a Character class.

### 9.2. Level 1: enum + match (start here)

For a small controller, a single script is enough. An **enum** is a named list of constants; `match` is GDScript's switch statement.

```gdscript
extends CharacterBody3D

enum State { IDLE, RUN, JUMP, FALL }

var state: State = State.IDLE

@export var speed := 6.0
@export var jump_velocity := 5.0

func _physics_process(delta: float) -> void:
    match state:
        State.IDLE:
            _state_idle(delta)
        State.RUN:
            _state_run(delta)
        State.JUMP:
            _state_jump(delta)
        State.FALL:
            _state_fall(delta)
    move_and_slide()

func _change_state(new_state: State) -> void:
    if new_state == state:
        return
    state = new_state   # one place to hook enter/exit logic later

func _get_input_dir() -> Vector2:
    return Input.get_vector("move_left", "move_right", "move_up", "move_down")

func _apply_horizontal(dir: Vector2) -> void:
    velocity.x = dir.x * speed
    velocity.z = dir.y * speed

func _state_idle(delta: float) -> void:
    _apply_horizontal(Vector2.ZERO)
    if not is_on_floor():
        _change_state(State.FALL)
    elif Input.is_action_just_pressed("jump"):
        velocity.y = jump_velocity
        _change_state(State.JUMP)
    elif _get_input_dir() != Vector2.ZERO:
        _change_state(State.RUN)

func _state_run(delta: float) -> void:
    var dir := _get_input_dir()
    _apply_horizontal(dir)
    if not is_on_floor():
        _change_state(State.FALL)
    elif Input.is_action_just_pressed("jump"):
        velocity.y = jump_velocity
        _change_state(State.JUMP)
    elif dir == Vector2.ZERO:
        _change_state(State.IDLE)

func _state_jump(delta: float) -> void:
    velocity += get_gravity() * delta
    _apply_horizontal(_get_input_dir())
    if velocity.y <= 0.0:
        _change_state(State.FALL)

func _state_fall(delta: float) -> void:
    velocity += get_gravity() * delta
    _apply_horizontal(_get_input_dir())
    if is_on_floor():
        _change_state(State.IDLE)
```

**Pros:** one file, easy to read, no extra nodes.
**Cons:** the file grows with every state, and states can't be reused between characters (player, enemy).

### 9.3. Level 2: nodes as states (the idiomatic Godot way)

Because everything in Godot is a node, a state can be a **child node with its own script**. The state machine is a parent node that tracks which child is active.

```
Player (CharacterBody3D)
├── StateMachine (Node)          <- state_machine.gd
│   ├── Idle (Node)              <- idle.gd, extends State
│   ├── Run (Node)               <- run.gd, extends State
│   ├── Jump (Node)
│   └── Fall (Node)
├── MeshInstance3D
└── CollisionShape3D
```

#### Base class: `state.gd`

```gdscript
class_name State
extends Node

## Emitted when this state wants to hand control to another state.
## The argument is the NODE NAME of the target state (e.g. "Run").
signal transition_requested(next_state: StringName)

var actor: CharacterBody3D   # the Player, injected by the StateMachine

func enter() -> void:
    pass

func exit() -> void:
    pass

func physics_update(_delta: float) -> void:
    pass
```

`class_name State` registers a global type name so other scripts can say `extends State` or type a variable as `State`. The `##` comments are doc comments that show up in the editor's help tooltips.

#### The machine: `state_machine.gd`

```gdscript
class_name StateMachine
extends Node

@export var initial_state: State

var current: State

func _ready() -> void:
    # The actor is our parent (the Player). Children of ours are the states.
    var actor := get_parent() as CharacterBody3D
    for child in get_children():
        if child is State:
            child.actor = actor
            child.transition_requested.connect(_on_transition_requested)
    current = initial_state
    current.enter()

func _physics_process(delta: float) -> void:
    current.physics_update(delta)

func _on_transition_requested(next_state: StringName) -> void:
    var next := get_node_or_null(NodePath(next_state)) as State
    if next == null:
        push_warning("Unknown state: %s" % next_state)
        return
    current.exit()
    current = next
    current.enter()
```

Notes on what is happening:

- `@export var initial_state: State` lets you drag the starting state node into the Inspector.
- The states **never reference each other or the machine directly**. They emit `transition_requested` (signals up) and the machine listens (calls down). This is the "call down, signal up" rule from the primer applied.
- `get_node_or_null` returns `null` instead of crashing when the name doesn't exist, so a typo gives a readable warning.
- `push_warning` prints a yellow warning with a stack trace in the debugger.

#### A concrete state: `run.gd`

```gdscript
extends State

@export var speed := 6.0

func physics_update(delta: float) -> void:
    var dir := Input.get_vector("move_left", "move_right", "move_up", "move_down")
    actor.velocity.x = dir.x * speed
    actor.velocity.z = dir.y * speed
    actor.move_and_slide()

    if not actor.is_on_floor():
        transition_requested.emit(&"Fall")
    elif Input.is_action_just_pressed("jump"):
        transition_requested.emit(&"Jump")
    elif dir == Vector2.ZERO:
        transition_requested.emit(&"Idle")
```

`&"Fall"` is a **StringName** literal: an interned string that is faster to compare than a normal String. Godot uses it for node names, signal names and input actions.

**Pros:** each state is small and focused, reusable across characters, tweakable per state through `@export` in the Inspector.
**Cons:** more files and nodes; overkill for a 3-state prototype.

### 9.4. Which to choose?

| Situation | Use |
|---|---|
| Prototype, under ~5 states | enum + match |
| Player with many abilities, enemies sharing states | nodes as states |
| Purely visual animation transitions (blend walk to run) | AnimationTree (see [Godot animation](040_animation.md#13-animation)) |

Keep gameplay state in code and visual playback in an `AnimationTree`; see [Godot animation](040_animation.md#13-animation) for driving its state machine.

### 9.5. Design tips

- **Enter/exit hooks matter.** `enter()` is where you start an animation, reset a timer, or apply a one-time impulse (the jump velocity). `exit()` is where you clean up. This is the main reason to move beyond plain `if` chains.
- **Gravity placement.** Decide once whether gravity lives in each state or in the actor. Applying it in the actor (always, before the state runs) avoids forgetting it in a new state.
- **Coyote time and jump buffering** (forgiving platformer feel) are easy to add as timers inside Fall and Jump states:
  - *Coyote time:* allow a jump for ~0.1s after walking off a ledge.
  - *Jump buffering:* if jump is pressed ~0.1s *before* landing, jump on landing.
- **Print the current state** in a `Label` while developing. Most state bugs are visible instantly this way.
- **Hierarchical states:** if Run and Walk share code, make a base `GroundState` that extends `State`, and have both extend it. Inheritance gives you shared behavior without duplication.
- **Pushdown / state stack:** for "go back to what I was doing" (e.g. hurt, then return to previous state), keep an array of states and push/pop.

### 9.6. Common mistakes

1. **Transitioning every frame.** A state that emits a transition each tick causes flicker. Ensure the condition is genuinely exclusive.
2. **Forgetting `move_and_slide()`** in a state, so the character never moves.
3. **States holding stale data.** Reset in `enter()`, not in `_ready()`, since a state is entered many times.
4. **States reaching into each other.** Route everything through the machine.
5. **Using `_physics_process` in state nodes too.** Only the machine should tick; otherwise inactive states keep running. (This is why `State` uses `physics_update`, a plain function, instead of the engine callback.)

---

