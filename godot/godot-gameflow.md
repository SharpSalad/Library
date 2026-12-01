# Godot Gameflow and Suggested Gameplay Framework

Companion to [project structure](godot-project-structure.md), the source of truth for the project folder layout, and [state machines](godot-state-machines.md). Assumes Godot 4.x.

Last reviewed: 2026-12-01.

Related notes: [UI and pausing](godot-ui.md), [saving](godot-save-load-export.md), [AI](godot-ai.md), and [project structure](godot-project-structure.md).

## 1. The problem Godot leaves to you

Unreal gives you a ready-made framework: GameMode, GameState, PlayerController, Pawn, PlayerState, HUD, GameInstance. Godot gives you **none of that**. There is only the SceneTree and nodes. This is freeing, but a new project with no structure turns into spaghetti: the player reaches into the HUD, the HUD reaches into the level, everything reaches into everything.

## 2. A small framework (add only what you need)

| Godot piece | Responsibility | Unreal equivalent |
|---|---|---|
| **Main scene** | The persistent root that swaps levels/menus; optional for tiny games | GameInstance + part of GameMode |
| **Level scene** | One playable map, its environment and rules | Level + GameMode |
| **Player scene** | The player character and its input | Pawn + PlayerController |
| **UI scene** | HUD, menus, pause | HUD + UMG |
| **Autoloads** | Global state, events, audio, saves | GameInstance / Subsystems |
| **Resources** | Data assets: weapons, enemies, dialogue | DataAssets |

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

- **Anything that must survive a reload** (score, progress) must live outside the level: in the `Game` autoload or a saved resource.

## 5. State machine sketch

A game-level state machine can coordinate transitions without making each scene responsible for the entire application. Keep state transitions explicit and make each state's entry/exit behavior easy to inspect.

```gdscript
enum State { MENU, PLAYING, PAUSED, GAME_OVER }
var state := State.MENU

func change_state(next_state: State) -> void:
    if state == next_state:
        return
    state = next_state
    match state:
        State.MENU:
            show_main_menu()
        State.PLAYING:
            start_or_resume_level()
        State.PAUSED:
            pause_tree()
        State.GAME_OVER:
            show_game_over()
```

Treat this as a sketch; adapt the state transitions to your game's requirements.

## 6. Persistent scene tree

A persistent scene can keep global UI and transitions alive while its World child is replaced:

```
Main (Node)
├── World (Node)
├── UI (CanvasLayer)
└── Transition (CanvasLayer)
```

The `Main` script owns the active world scene. The HUD can listen to events or receive explicit references; avoid making every level discover global nodes through hard-coded paths.

## 7. Scene transitions

Use a direct scene change for small projects. For transitions, load the next packed scene, show a fade/loading UI if needed, then install it. Manage pausing deliberately and ensure a newly installed scene is not left paused accidentally.

## 8. Pause and restart

Use `get_tree().paused` for a whole-tree pause and set the pause menu's process mode so it continues to process while the rest of the tree is paused. Before a restart or scene replacement, restore the tree's intended pause state.

## 9. Signals and the event bus

Prefer direct references for tightly owned objects and signals for communication up or across unrelated branches. An autoload event bus can reduce coupling, but should contain signals rather than turning into a general-purpose service locator. Disconnect long-lived listeners from short-lived objects when necessary.

## 10. Save and persistent state

Separate per-run state from level-local state. Values that must survive level reloads belong in a deliberate owner such as the `Game` autoload or save system. See [saving](godot-save-load-export.md) for persistence and export considerations.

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
