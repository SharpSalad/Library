# Godot Gameflow and Suggested Gameplay Framework

Companion to [project structure](godot-project-structure.md), the source of truth for the project folder layout, and [state machines](godot-state-machines.md). Assumes Godot 4.x.

Last reviewed: 2026-12-01.

Related notes: [UI and pausing](godot-ui.md), [saving](godot-save-load-export.md), [AI](godot-ai.md), and [project structure](godot-project-structure.md).

## 1. The problem Godot leaves to you

Unreal gives you a ready-made framework: GameMode, GameState, PlayerController, Pawn, PlayerState, HUD, GameInstance. Godot gives you **none of that**. There is only the SceneTree and nodes. This is freeing, but a new project with no structure turns into spaghetti: the player reaches into the HUD, the HUD reaches into the level, everything reaches into everything.

**Gameflow** is the question "how does the game move between states and who owns what?": boot, main menu, loading, playing, paused, game over, next level. This file proposes a small, sturdy framework you can copy, with Unreal equivalents so you can map your existing mental model.

## 2. Unreal to Godot mapping

| Unreal | Godot equivalent |
|---|---|
| GameInstance | An **autoload** (e.g. `Game`) that lives for the whole run |
| GameMode | A script on the **level's root node** (rules for this level) |
| GameState | A node/autoload holding shared match data (score, wave) |
| PlayerController | A separate node/script that turns input into commands (optional) |
| Pawn / Character | The **Player scene** (`CharacterBody3D`) |
| PlayerState | Data on the player or a `Resource` |
| HUD / UMG | A `CanvasLayer` scene (see `godot-ui.md`) |
| Level / Map | A scene (`.tscn`) |
| Subsystems | Autoloads |
| Gameplay Tags | Groups, enums, `StringName` constants |
| Event Dispatchers | Signals |

You do not need all of these. Add a piece only when a real problem asks for it.

## 3. Scenes and the lifecycle of a run

The typical flow of a small game:

```
Boot  ->  Main Menu  ->  (Loading)  ->  Level  ->  Game Over / Victory  ->  Main Menu
                                           ^           |
                                           |-- Pause <-|
```

Each box is a **scene**. Moving between them is a **scene change**. Two ways to do it:

1. **Replace the whole scene:** `get_tree().change_scene_to_file("res://levels/level_01/level_01.tscn")`. Simple and fine for small games. The old scene is freed completely.
2. **A persistent Main scene that swaps children:** a `Main` scene is always loaded and you add or remove the current Level/Menu as its child. This keeps persistent things (HUD, music, transition effects) alive across levels and gives you full control. Recommended once you have more than a couple of screens.

### Persistent Main scene

For a persistent Main scene, use a root with World, UI, and Transition children as shown in the small scene-tree sketch in section 6. **Put the scene and script in the folder structure from [godot-project-structure.md](godot-project-structure.md), which is the source of truth**; this note explains runtime ownership, not a second directory convention.

Autoloads (Project Settings → Globals):

| Autoload | Role |
|---|---|
| `Game` | Game state machine, scene switching, run data |
| `Events` | Event bus: signals only |
| `Audio` | Music and sound playback |
| `Save` | Save/load (see `godot-save-load-export.md`) |

Keep this list short. Four is plenty for most games.

## 4. The Game autoload: a top-level state machine

The game itself has states, and it is the same pattern as `godot-state-machines.md`, one level up.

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

Other nodes react to `state_changed`. The HUD shows the pause menu when the state becomes `PAUSED`; the audio manager swaps music. Nobody needs a reference to anybody else. Setting `get_tree().paused` in one place avoids the classic bug of the game being paused with no way to unpause (see Pausing in `godot-ui.md`).

## 5. Loading and switching levels

```gdscript
# In Main (main.gd)
@onready var world: Node = $World
var current_level: Node

func load_level(path: String) -> void:
    if current_level:
        current_level.queue_free()          # remove the old level safely
        await current_level.tree_exited     # wait until it is really gone
    var packed: PackedScene = load(path)
    current_level = packed.instantiate()
    world.add_child(current_level)
```

- `PackedScene` is the resource type for a `.tscn` file; `instantiate()` makes a live copy.
- `await current_level.tree_exited` pauses this function until the old level is out of the tree, so two levels never coexist for a frame.
- **Fade transition:** tween an overlay's alpha to 1, switch the level, then tween it back to 0. Use `await` on the tween's `finished` signal.

### Loading big scenes without freezing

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

## 6. The level as GameMode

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

## 7. Communication rules (so it does not become spaghetti)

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

## 8. Player: input and character separation

For a single-player game, keep input handling inside the Player scene. If you later want AI control, replays or local multiplayer, split it:

- **Input source** (reads keyboard/gamepad, or an AI): produces `move_dir`, `jump_pressed`.
- **Character** (physics body): consumes those values and moves.

That is Unreal's PlayerController/Pawn split, and it is how an enemy can reuse the same movement code as the player (see `godot-ai.md`). Do not build it on day one; build it when you need a second kind of controller.

## 9. Game data and run state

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

Start a new run with `Game.run = RunData.new()`, and saving becomes saving one resource (mind the security caveat in `godot-save-load-export.md`).

## 10. Pause, game over, restart

- **Pause:** `get_tree().paused = true`, and set the pause menu's **Process Mode** to *When Paused* so it still runs.
- **Game over:** change `Game` state, show a screen, offer retry or menu.
- **Restart a level:** `get_tree().reload_current_scene()` re-instantiates the current scene from disk, resetting everything in it. If you use a persistent Main scene, call your own `load_level()` with the same path.
- **Quit:** `get_tree().quit()`. On the web this does nothing useful, so hide the button on web builds with `OS.has_feature("web")`.
- **Anything that must survive a reload** (score, progress) must live outside the level: in the `Game` autoload or a saved resource.

## 11. Suggested build order

A sequence that keeps you playable at every step. Do not build the framework before the game.

1. **Player scene** moving and jumping in an empty test level. Run with macOS Cmd+R / Windows/Linux F6.
2. **Camera rig** (`godot-camera.md`).
3. **A level scene** that spawns the player at a `Marker3D`.
4. **A simple HUD** listening to one signal (`godot-ui.md`).
5. **Main menu and a scene change** to the level.
6. **Pause menu** and **game over** with restart.
7. **`Game` autoload** with states, once you have 3+ screens.
8. **`Events` bus**, when a direct reference first feels awkward.
9. **First enemy** with a state machine (`godot-state-machines.md`, `godot-ai.md`).
10. **Save/load** and a test **export** (`godot-save-load-export.md`). Export early to catch problems when they are cheap.
11. **Polish:** animation, audio, screen shake, transitions.

## 12. Where the files go

Do not create a separate gameflow-specific folder scheme. Follow the feature-based layout and explanations in [Godot Project Structure](godot-project-structure.md): keep `main.tscn` in a main-scene feature folder alongside its script; keep level scenes under `levels/`, player and UI scenes in their corresponding feature folders, and globally registered scripts in `autoload/`. `godot-project-structure.md` owns the layout; this note owns the scene lifecycle and responsibilities. Godot does not require these names, so adapt the source-of-truth example consistently rather than maintaining two competing trees.

## 13. Common pitfalls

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
