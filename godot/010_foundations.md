# Godot Documentation — Reference Guide

**Index:** [Scripting and Architecture](020_scripting-and-architecture.md) · [Gameplay and AI](030_gameplay-and-ai.md) · [Animation](040_animation.md) · [Rendering and World](050_rendering-and-world.md) · [UI and Audio](060_ui-and-audio.md) · [Data and Delivery](070_data-and-delivery.md)

## Table of Contents

- **[Foundations](010_foundations.md)**
  - [1. Reader Guide](010_foundations.md#1-reader-guide)
  - [8. Primer](010_foundations.md#8-primer)
  - [10. Project Structure](010_foundations.md#10-project-structure)
  - [17. Tips](010_foundations.md#17-tips)

- **[Scripting and Architecture](020_scripting-and-architecture.md)**
  - [6. Coroutines and Tweening](020_scripting-and-architecture.md#6-coroutines-and-tweening)
  - [7. Gameflow](020_scripting-and-architecture.md#7-gameflow)
  - [12. Resources](020_scripting-and-architecture.md#12-resources)
  - [14. Scripting Deep Dive](020_scripting-and-architecture.md#14-scripting-deep-dive)
  - [15. State Machines](020_scripting-and-architecture.md#15-state-machines)

- **[Gameplay and AI](030_gameplay-and-ai.md)**
  - [2. AI](030_gameplay-and-ai.md#2-ai)
  - [5. Camera](030_gameplay-and-ai.md#5-camera)
  - [11. Raycasting](030_gameplay-and-ai.md#11-raycasting)

- **[Animation](040_animation.md)**
  - [3. Animation](040_animation.md#3-animation)
  - [9. Procedural Animation](040_animation.md#9-procedural-animation)

- **[Rendering and World](050_rendering-and-world.md)**
  - [16. Terrain](050_rendering-and-world.md#16-terrain)
  - [19. Visual Effects](050_rendering-and-world.md#19-visual-effects)

- **[UI and Audio](060_ui-and-audio.md)**
  - [4. Audio](060_ui-and-audio.md#4-audio)
  - [18. UI](060_ui-and-audio.md#18-ui)

- **[Data and Delivery](070_data-and-delivery.md)**
  - [13. Saving and Exporting](070_data-and-delivery.md#13-saving-and-exporting)

---

<a id="1-reader-guide"></a>
## 1. Reader Guide

Written for Godot 4.x · Last reviewed: 2026-12-01

### Suggested reading order

Start with the primer, then learn GDScript and project organization. Add focused systems as needed; gameflow and save/export help turn systems into a shippable game.

1. [Primer](#8-primer)
2. [Scripting deep dive](020_scripting-and-architecture.md#14-scripting-deep-dive)
3. [Project structure](#10-project-structure)
4. [Tips](#17-tips)
5. [State machines](020_scripting-and-architecture.md#15-state-machines)
6. [Animation](040_animation.md#3-animation) and [coroutines/tweening](020_scripting-and-architecture.md#6-coroutines-and-tweening)
7. [UI](060_ui-and-audio.md#18-ui), [audio](060_ui-and-audio.md#4-audio), and [camera](030_gameplay-and-ai.md#5-camera)
8. [Raycasting](030_gameplay-and-ai.md#11-raycasting), [AI](030_gameplay-and-ai.md#2-ai), and [procedural animation](040_animation.md#9-procedural-animation)
9. [VFX](050_rendering-and-world.md#19-visual-effects), [terrain](050_rendering-and-world.md#16-terrain), and [resources](020_scripting-and-architecture.md#12-resources)
10. [Gameflow](020_scripting-and-architecture.md#7-gameflow) and [save/load/export](070_data-and-delivery.md#13-saving-and-exporting)

---

<a id="8-primer"></a>
## 8. Primer

### Related notes

- [GDScript deep dive](020_scripting-and-architecture.md#14-scripting-deep-dive) — language, callbacks, signals, and scene instancing.
- [Godot tips](#17-tips) — editor workflow and quick reminders.
- [Project structure](#10-project-structure) — organizing scenes and files.

I'm assuming Godot 4.x. Everything below is stable across the 4.x versions.

### 1. The core mental model: Nodes, Scenes, the SceneTree

Almost everything in Godot follows from three ideas.

- **Node:** the single building block. A node has a name, a type (e.g. `Sprite2D`, `Camera3D`, `Timer`), properties, and it can have children. There is no Actor/Component split as in Unreal: a "character" is just a node with child nodes (mesh, collider, camera) that each do one job.
- **Scene:** a tree of nodes saved to a file (`.tscn`). A scene can be *instanced* inside another scene, where it appears as a single node. A scene therefore plays the role of both Unreal's Blueprint class (a reusable player, enemy or bullet) and its Level (a world built from instances). Godot makes no distinction: a level is just a scene containing other scenes.
- **SceneTree:** the one live tree of nodes while the game runs. The engine loads your main scene, attaches it under a root node, and every frame walks the tree calling each node's callbacks. A node only "lives" (processes, draws, receives input) while it's inside this tree.

Children inherit their parent's transform (position, rotation and scale), so moving a parent moves everything under it. This is why a character's mesh and collider are children of its body.

Godot has no built-in gameplay framework: no GameMode, PlayerController or Pawn. You build that structure yourself from nodes.

### 2. The editor

- **Scene dock (top-left):** the node tree of the scene you're editing.
- **FileSystem dock (bottom-left):** your project folder. Paths start with `res://`, meaning the project root.
- **Inspector (right):** properties of the selected node.
- **Node dock (tab next to Inspector):** the selected node's signals and groups (both explained in section 5).
- **Center workspace:** switchable between 2D, 3D and Script views. The script editor is built in.
- **Bottom panel:** Output (your `print()` logs), Debugger (errors, profiler), Animation, and so on.

**F5** runs the project's main scene, which you set the first time you press it. **F6** runs the scene you currently have open. Being able to test any scene in isolation is a big part of the Godot workflow.

While the game runs, the Scene dock gains a **Remote** tab showing the live SceneTree. You can inspect and edit running nodes there.

### 3. What's on disk

- **`project.godot`:** project settings, in plain text.
- **`.tscn`:** scenes, in plain text.
- **`.gd`:** GDScript files.
- **`.tres`:** resources (see section 6), in plain text.
- **`.godot/`:** the engine's cache of imported assets. It is regenerated automatically, so it is the one folder to put in `.gitignore`.
- **`*.import`:** files that appear next to assets (a PNG, a GLB) and store their import settings. Commit these.

Since nearly everything is text, Git works well: diffs are readable, and you don't need the binary-asset locking you would in Unreal.

### 4. Scripting

GDScript is Godot's Python-like language. A script is a class that extends a node type, and you attach it to a node to give that node custom behavior. One node can hold one script.

```gdscript
extends CharacterBody3D   # this script IS a CharacterBody3D with extras

@export var speed: float = 6.0          # @export shows the variable in the Inspector
@onready var mesh: MeshInstance3D = $MeshInstance3D   # explained below

func _ready() -> void:
    print("I'm in the tree and my children are ready")

func _process(delta: float) -> void:
    pass  # every rendered frame

func _physics_process(delta: float) -> void:
    pass  # fixed rate, 60 times/second by default
```

**Lifecycle callbacks** are functions the engine calls for you (they start with `_`):

- **`_ready()`:** called once when the node and all its children have entered the tree. Children get `_ready` before parents, so a parent can safely use its children there. It is similar to BeginPlay.
- **`_process(delta)`:** called every rendered frame. `delta` is the number of seconds since the last frame. Use it for visuals and non-physics logic.
- **`_physics_process(delta)`:** called at a fixed tick, independent of framerate. All movement and collision code goes here so physics behaves the same at 30 or 144 FPS.
- **`_input(event)` and `_unhandled_input(event)`:** called when an input event occurs. The "unhandled" one only fires if the UI didn't consume the event, so it is the usual choice for gameplay.

**Getting other nodes:**

- **`$MeshInstance3D`:** shorthand for `get_node("MeshInstance3D")`, a path relative to this node.
- **`@onready`:** delays a variable's assignment until just before `_ready`. This is needed because children don't exist yet when the script is first constructed.
- **Cache node references:** use `@onready var` for nodes used repeatedly instead of calling `get_node()` or `$` inside `_process()`. Each lookup resolves a path through the scene tree; `@onready` resolves it once when the node is ready.

**Typing** is optional (`var x: float`, or `var x := 5.0` to infer it). Use it, because it gives you autocomplete, earlier errors and faster code.

### 5. How nodes talk to each other

The rule of thumb is "call down, signal up."

- **Calling down:** a parent knows its children, so it calls their functions directly (`$Gun.shoot()`).
- **Signals:** a node announces that something happened, without knowing who listens. Other nodes connect a function to the signal. They are the equivalent of Unreal's event dispatchers and delegates. For example, a `Button` emits `pressed` and an `Area3D` emits `body_entered`. You can define your own:

```gdscript
signal died
# ...
died.emit()                    # announce it
player.died.connect(_on_player_died)   # elsewhere: subscribe
```

  Signals keep a child scene reusable, because it never references its parent.
- **Groups:** tags on nodes (e.g. "enemies"). You can fetch or call everything in a group through the tree.
- **Autoloads:** scripts or scenes registered in Project Settings that the engine loads at startup and keeps alive across scene changes. They are accessible globally by name, which makes them Godot's singleton. Use them for things like game state or an audio manager.

### 6. Resources

A **Resource** is a data object, as opposed to a node, which is a behavior object. Meshes, textures, collision shapes, materials and audio are all resources, and nodes reference them. A `MeshInstance3D` node, for example, displays a `Mesh` resource.

Resources are shared by reference: if two nodes use the same material, editing it changes both. The Inspector's "Make Unique" option makes a separate copy when you don't want that.

You can define your own resource types (`extends Resource`) for things like item stats, similar to Unreal's Data Assets.

### 7. Input

In **Project Settings → Input Map** you define named **actions** ("jump", "move_left") and bind keys or gamepad buttons to them. Code only refers to action names:

```gdscript
Input.is_action_just_pressed("jump")   # true only on the frame it was pressed
Input.get_vector("move_left", "move_right", "move_up", "move_down")
# returns a Vector2 from 4 actions, already normalized, with stick deadzones handled
```

There are two styles. Polling (`Input.…` inside `_physics_process`) suits continuous input such as movement. Events (`_unhandled_input`) suit one-off presses.

### 8. Physics

Physics objects are nodes, with 2D and 3D versions of each:

- **StaticBody:** doesn't move (floors, walls).
- **RigidBody:** fully simulated by the physics engine (crates, debris).
- **CharacterBody:** moved by your code, but with collision help. You set its `velocity` and call `move_and_slide()`, which moves it, slides it along obstacles, and tells you things like `is_on_floor()`. This is the one you use for a player.
- **Area:** detects overlaps without blocking (triggers, pickups, hitboxes).

A body has no shape on its own. It needs a **CollisionShape** child node that holds a Shape resource (capsule, box, etc.). The editor shows a warning icon until you add one.

**Layers and masks:** each body has a *layer* (what I am) and a *mask* (what I want to detect). A can detect B when A's mask includes one of B's layers; configure reciprocal masks if both sides need to detect each other.

### 9. Coordinates

- **3D:** Y is up, units are meters, and "forward" is **-Z**. Unreal uses Z up and X forward, so this will trip you up at first.
- **2D:** units are pixels, the origin is top-left, and **Y points down**.

2D and 3D are separate engines with separate node families (`Node2D` and `Node3D` descendants). You pick one per game world.

### 10. A decision for your controller: 2D or 3D?

"Top-down inclined with jumping" can be built two ways:

- **3D with a tilted camera:** height is a real axis, so gravity, jumping and floor detection work out of the box. This is the fastest way to prototype.
- **2D (Zelda-style 3/4 view):** there's no height axis. You'd fake jumping by tracking a height variable yourself and visually offsetting the sprite above a shadow. It's more work, but right for pixel art.

Here is the 3D version as a preview, since it uses everything above:

```
Player (CharacterBody3D)        ← script attached here
├── MeshInstance3D              ← visual (give it a CapsuleMesh resource)
└── CollisionShape3D            ← collider (give it a CapsuleShape3D resource)
```

```gdscript
extends CharacterBody3D

@export var speed := 6.0
@export var jump_velocity := 5.0

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity += get_gravity() * delta      # gravity comes from project settings

    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity

    var dir := Input.get_vector("move_left", "move_right", "move_up", "move_down")
    velocity.x = dir.x * speed
    velocity.z = dir.y * speed                 # "up" input gives -Z, away from the camera

    move_and_slide()                           # uses velocity and handles collisions
```

You'd instance this Player scene in a Level scene, next to a `StaticBody3D` floor, a `Camera3D` angled downward, and a `DirectionalLight3D`.

Which direction do you want, 3D or faked-height 2D? Once you choose, we can build it step by step, including the camera setup and Input Map.

---

<a id="10-project-structure"></a>
## 10. Project Structure

Companion to [gameflow](020_scripting-and-architecture.md#7-gameflow) and [resources/plugins](020_scripting-and-architecture.md#12-resources). This explains how to organize a Godot project so it stays manageable as it grows; this note is the source of truth for the recommended folder layout.

Last reviewed: 2026-12-01 (Godot 4.4 UID behavior and Blender importer guidance checked against official documentation).

---

### 1. Why structure matters

Godot does not force a folder layout. Unreal gives you a `Content` folder with conventions; Godot gives you an empty `res://` and lets you do anything. That freedom is why projects turn messy by month three. A layout decided early costs nothing; reorganizing 400 files later costs a weekend.

**`res://`** is the project root as seen by Godot. Every resource path starts with it (e.g. `res://player/player.tscn`). It maps to the folder containing `project.godot`. Anything *outside* that folder does not exist for Godot (this matters for section 4, raw assets).

---

### 2. The big decision: organize by type or by feature

**By type** (all scripts together, all scenes together):
```
res://
  scripts/
  scenes/
  textures/
  sounds/
```
Simple at first, painful later: to change the player you open four folders.

**By feature** (everything about the player lives together):
```
res://
  player/
    player.tscn
    player.gd
    player_idle.png
    jump.wav
  enemies/
    slime/
      slime.tscn
      slime.gd
      slime.png
```
This follows the official guidance to group assets close to scenes so they are easier to maintain as the project grows. A scene and its script belong together because they are edited together. It also makes deleting or reusing a feature trivial: copy one folder.

**Recommended: by feature, with a few shared folders by type.**

Source: [Godot 4.4 docs, Project organization](https://docs.godotengine.org/en/4.4/tutorials/best_practices/project_organization.html).

---

### 3. A suggested layout (every line explained)

Read the comments top to bottom. Each one says **what goes there**, **why it has its own folder**, and sometimes **what does NOT go there**.

```
res://                       # Project root. Maps to the folder that holds project.godot.
                             # Everything Godot can load lives below this point.

  project.godot              # The project's settings file (plain text): input map, autoloads,
                             # window size, rendering options. Created by Godot; edit it through
                             # Project > Project Settings rather than by hand.

  icon.svg                   # The default project icon Godot generates. Used by the project
                             # manager and as the app icon on export. Replace it with your own.

  autoload/                  # Scripts/scenes registered as Autoloads (singletons that load at
                             # startup and live for the whole game). Keeping them together lets
                             # you see at a glance everything that is global.
                             # e.g. game.gd (state), events.gd (signal bus),
                             # audio.gd (music/sfx), save.gd (persistence)

  characters/                # Everything that has a body and acts in the world.
                             # Grouped by feature, so scene + script + art sit together.
    player/                  # player.tscn, player.gd, player sprites/model, player sounds.
                             # The player gets its own folder because it is usually the most
                             # complex scene in the project.
    enemies/                 # One subfolder per enemy type (slime/, skeleton/, boss_golem/).
                             # Each subfolder is self-contained: copy it to reuse the enemy.

  levels/                    # Playable maps. Separate from characters because a level
                             # *uses* characters but is not one.
    level_01/                # level_01.tscn plus art/props only this level uses.
    level_02/                # Art used by several levels does NOT go here, it goes in shared/.

  ui/                        # Everything drawn on screen as interface (Control nodes).
    hud/                     # In-game overlay: health bar, ammo, minimap, prompts.
    menus/                   # Standalone screens: main menu, pause, settings, game over.

  items/                     # Pickups, weapons, consumables, keys: things the player can
                             # collect or use. One scene per item, plus its icon.

  components/                # Small reusable nodes you attach to many things: HealthComponent,
                             # Hitbox, Hurtbox, Interactable. This is composition (building
                             # behavior by adding child nodes) instead of deep inheritance.
                             # See the [composition section of the scripting deep dive](020_scripting-and-architecture.md#14-scripting-deep-dive).

  resources/                 # Custom Resource scripts (extends Resource) and the .tres data
                             # files made from them: item stats, enemy definitions, dialogue.
                             # Separate from scenes because they are data, not behavior.

  shared/                    # Things used by MANY features. The rule: if two or more
                             # unrelated folders need it, it moves here.
    shaders/                 # .gdshader files (code that runs on the GPU to draw surfaces).
    materials/               # .tres materials reused across models and sprites.
    fonts/                   # .ttf/.otf font files.
    themes/                  # Theme resources: one place that styles every button/label.

  audio/                     # Sound that isn't tied to a single feature.
    music/                   # Long looping tracks (usually .ogg, streamed from disk).
    sfx/                     # Short effects (usually .wav, kept in memory for instant play).
                             # Sounds belonging to one character stay in that character's folder.

  vfx/                       # Particle scenes, hit flashes, screen effects, trail setups.

  addons/                    # Third-party plugins and third-party asset packs. Godot scans
                             # this folder for plugins (plugin.cfg). Never put YOUR game code
                             # here: it must stay safe to delete and reinstall.

  tests/                     # Test scenes/scripts (e.g. GUT or GdUnit4 tests). Kept apart so
                             # you can exclude it from exports.

  _source/                   # OPTIONAL, see section 4: raw authoring files (.psd, .blend, .kra)
    .gdignore                # inside the project but hidden from Godot. Empty file; tells Godot
                             # to skip this folder entirely.
```

Notes:
- **Start small.** Create only the folders you need today. An empty `vfx/` folder is clutter, not planning.
- **`addons/`** is special: Godot looks there for plugins. The official guidance is to keep third-party resources there *even if they are not editor plugins*, so you always know what you did not write. One exception: third-party art made for one character can sit in that character's folder.
- **`components/`** holds small reusable scenes/scripts you attach to many things.
- Level-specific art stays in the level folder; art used by many things goes in `shared/`.
- **Not everything has to be a top-level folder.** If `items/` only has three files, put them in `shared/` or next to their user.

---

### 4. Where do raw (source) asset files go?

**Raw asset** (also called *source* or *authoring* file) = the file you edit in an art tool: `.psd` (Photoshop), `.kra` (Krita), `.aseprite` (Aseprite), `.blend` (Blender), `.fbx` as exported from a DCC tool, `.wav` project sessions, `.xcf` (GIMP). **Game-ready asset** = the exported file Godot actually uses: `.png`, `.glb`, `.ogg`.

The distinction matters because Godot tries to **import** every file it recognizes inside `res://`. Importing converts the file into an optimized internal format stored in `.godot/imported/`. Source files you never use in-game waste import time, bloat the exported game, and clutter the FileSystem dock.

#### What Godot does with each format

| File | Does Godot import it? | Notes |
|---|---|---|
| `.png`, `.jpg`, `.svg`, `.webp` | Yes (as textures) | Game-ready 2D art. |
| `.glb` / `.gltf` | Yes | **glTF 2.0 is the format Godot recommends** for 3D. `.glb` = one binary file; `.gltf` = JSON plus separate texture/buffer files. |
| `.fbx` | Yes (Godot 4.3+ uses the built-in `ufbx` importer by default) | Common from asset stores and Maya/3ds Max/Mixamo. Works, but glTF is preferred when you have the choice. |
| `.blend` | Yes, **if Blender is installed** | Godot calls Blender in the background to convert to glTF. See below. |
| `.dae`, `.obj` | Yes | Older formats; still supported. |
| `.psd`, `.kra`, `.aseprite`, `.xcf` | **No** (not natively) | Godot has no importer for these. Export a `.png` and use that. |
| `.wav`, `.ogg`, `.mp3` | Yes | Game-ready audio. |

Sources: [Godot 4.4: importing 3D scenes](https://docs.godotengine.org/en/4.4/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html) and [import process](https://docs.godotengine.org/en/4.4/tutorials/assets_pipeline/import_process.html). The listed image-authoring formats are not included in the native importer formats; third-party add-ons may add support, so check the add-on if you rely on one.

#### Option A (recommended for most): keep sources OUTSIDE the Godot project

Put authoring files in a sibling folder next to the project, in the same Git repo:

```
my_game/                     # The Git repository root
  game/                      # The Godot project: THIS is the folder with project.godot
    project.godot
    characters/...
  art_source/                # Raw files. Godot never sees this folder.
    characters/
      player/
        player.blend
        player_sheet.psd
    ui/
      icons.kra
    audio/
      jump_session.aup3
  docs/                      # Design notes, pitch, README images
  reader guide
```

**Why this is the safest option:**
- Godot cannot import, index, or accidentally export what it cannot see.
- No `.gdignore` to remember.
- Artists can have their own folder rules.
- Matches the guidance from a Godot best-practice reference: *"keep editable sources in an authoring directory outside the Godot project"* ([Blender pipeline notes](https://github.com/gigio1023/godot-best-practice), a community document, not official).

**Cost:** the workflow is two steps (export from the art tool into `game/`, then Godot imports). That is normal and keeps the pipeline explicit. In Blender/Krita, set the export path once and re-export with one click.

#### Option B: keep sources INSIDE the project, hidden with `.gdignore`

Useful if you want the project to be a single folder (small teams, solo work):

```
res://
  _source/
    .gdignore                # EMPTY file. The leading dot is required.
    player.psd
    player.blend
```

**How `.gdignore` works:** an empty file named `.gdignore` in a folder tells Godot to ignore that folder completely. Per the docs:
- Godot does **not import** anything inside it (faster project opening).
- The folder is **hidden from the FileSystem dock**.
- Its contents are **not exported** with the game (smaller `.pck`).
- You **cannot `load()` or `preload()`** anything from it (it is invisible to the engine).
- The file's *contents* are ignored; it does not support patterns like `.gitignore`.

Creating it: on macOS/Linux terminal `touch .gdignore`; on Windows Command Prompt `type nul > .gdignore`. Note that Finder and Explorer can be awkward with dot-files, so the terminal is easier. Because the folder is hidden *in Godot*, create it in Finder/Explorer or your terminal, not in the editor.

Source: [Project organization, Ignoring specific folders](https://docs.godotengine.org/en/4.4/tutorials/best_practices/project_organization.html).

#### Option C: `.blend` files directly in the project (the Blender shortcut; official guidance checked 2026-12-01)

Godot 4 can import `.blend` files directly: save in Blender, switch to Godot, and the change appears. Behind the scenes it calls Blender's glTF exporter. The official 4.4 docs recommend Blender 3.5 or later and an official build; every machine that imports the project, including CI, needs a compatible Blender installation. Trade-offs:
- If Godot cannot find Blender, set the path in **Editor Settings > Filesystem > Import > Blender**.
- To keep `.blend` files in the project **without** importing them, disable **Filesystem > Import > Blender > Enabled** in the advanced Project Settings.
- The exported game does not need Blender; only the editor does.

If teammates or build machines may lack Blender, export `.glb` from Blender and commit that instead.

#### Which one should I pick?

| Situation | Choice |
|---|---|
| Solo, simple, want fastest Blender iteration | Option C (`.blend` in project) |
| Team, CI builds, or non-Blender artists | Option A (sources outside, commit `.glb`) |
| Want one folder but clean exports | Option B (`_source/` + `.gdignore`) |
| Not sure | **Option A.** It is the easiest to migrate away from. |

#### Rules that apply to all options

1. **Commit the game-ready export too** (`.glb`, `.png`), not only the source. A fresh checkout should open and run without anyone re-exporting.
2. **Large binary files and Git:** `.psd`, `.blend`, and `.wav` sessions are big and cannot be merged. Use **Git LFS** (Large File Storage: Git stores a small pointer and the real file lives on a separate server) for them, and set it up *before* the first commit of those files. Check your hosting plan's LFS quota first.
3. **Name sources to match the export:** `player.blend` exports to `player.glb`. You will thank yourself in a year.
4. **Use `snake_case` and lowercase for source files too** (see section 5).
5. **Third-party packs you downloaded** (Kenney, itch.io, asset store) go in `addons/` or the consuming feature's folder as game-ready files. Keep the original zip outside the project, with its license text. Record the license in your vault.

---

### 5. Naming conventions

Godot's official style guide:

| Thing | Convention | Example |
|---|---|---|
| Files and folders | `snake_case` | `player_controller.gd` |
| Scenes | `snake_case.tscn` (node root is PascalCase) | `main_menu.tscn` |
| Node names | `PascalCase` | `PlayerSprite` |
| Classes (`class_name`) | `PascalCase` | `HealthComponent` |
| Variables, functions | `snake_case` | `max_health` |
| Constants | `CONSTANT_CASE` | `MAX_SPEED` |
| Signals | `snake_case`, past tense | `health_changed` |

The one exception from the docs: C# scripts are named after their class in PascalCase (`PlayerController.cs`).

**Why lowercase filenames:** macOS and Windows file systems are case-insensitive by default; Linux and web exports are case-sensitive. `Player.tscn` loaded as `player.tscn` works on your Mac and can break in an export. Always-lowercase removes the whole class of bug.

**Script next to scene, same name:** `player.tscn` + `player.gd`. You find them instantly.

**Prefix with an underscore to sort to the top:** `_source/` and `_archive/` stay visible at the top of the list and signal "not part of the game".

---

### 6. Scenes as the unit of organization

In Godot, a **scene** is a reusable tree of nodes saved to a file. Think of it as Unreal's Blueprint class, but lighter. Rules of thumb:

- **One scene = one concept** (a player, a door, a health bar).
- **Scenes should work alone.** You should be able to press `Cmd+R` (macOS) / `F6` (Windows/Linux) to run just that scene and see it behave. If it crashes because it expects a parent that isn't there, it is too coupled.
- **Call down, signal up:** a parent may call methods on its children; children should emit signals and let the parent react. This keeps children reusable. (Detailed in the scripting deep dive section.)
- **Don't reach across the tree** with long paths like `get_node("../../UI/Health")`. If you need to, a signal or an autoload event bus is better.

---

### 7. Autoloads: global scripts

Project Settings -> Globals (Autoload) registers a script or scene that loads at startup and lives forever, accessible by name from anywhere. Good for: game state, event bus, audio manager, save system. Bad for: anything that belongs to one level or one character. See [gameflow](020_scripting-and-architecture.md#7-gameflow) for a recommended set.

Keep autoloads in `res://autoload/` so you can see at a glance what is global.

---

### 8. Resources and data

A **Resource** is a data object that can be saved to a file (`.tres` text format or `.res` binary). Examples: weapon stats, enemy configuration, dialogue, a material. Multiple scenes can share one Resource. This is different from a **Node**, which lives in the SceneTree and can process per frame. Put custom Resource scripts and their data in `resources/`.

---

### 9. Things Godot creates that you should know about

| Item | What it is | Commit to Git? |
|---|---|---|
| `.godot/` | Import cache and editor state | **No** (regenerated) |
| `*.tscn`, `*.tres`, `*.gd` | Your content | Yes |
| `*.uid` | Sidecar resource identifiers (Godot 4.4+ for scripts/shaders) | Yes; keep with its source file |
| `*.import` | Import settings for each asset | Yes |
| `export_presets.cfg` | Normally commit export target settings, but never include secrets such as passwords or signing keys; supply secrets through environment variables or CI secrets. | Yes, only when secret-free |
| `.DS_Store` | macOS folder metadata | **No** |

A starter `.gitignore`:
```
.godot/
.DS_Store        # macOS Finder metadata
*.tmp
export/          # your exported builds
```

For large editable source files, use Git LFS:
```
*.psd filter=lfs diff=lfs merge=lfs -text
*.blend filter=lfs diff=lfs merge=lfs -text
```

**UID note (Godot 4.4):** resource UIDs let references survive resource moves/renames when the UID is valid and tracked. Godot 4.4 adds sidecar `.uid` files for scripts and shaders; commit these files and move them with their source files. Do not ignore `*.uid`. UID references complement rather than replace readable paths. See [ResourceUID in the Godot 4.4 class reference](https://docs.godotengine.org/en/4.4/classes/class_resourceuid.html) and the [Godot 4.4 release notes](https://godotengine.org/releases/4.4/index.html).

---

### 10. Moving and renaming files safely

- **Inside the Godot editor:** use the FileSystem dock to move/rename. Godot updates references.
- **Outside the editor:** if you do it in Finder, Explorer or GitHub, reopen the project and let the editor scan. Check the Output panel for broken resource paths. For scripts and shaders on Godot 4.4+, move the `.uid` sidecar file together with its `.gd` or `.gdshader` file. Moving the source without its sidecar outside the editor can break UID references. After moving files outside the editor, reopen the project and let Godot scan; check the Output panel for broken resource paths and repair any references that did not update. On macOS, move files in Finder only when necessary; on Windows, use Explorer only when necessary. Prefer Godot's FileSystem dock on either platform.

---

### 11. Common mistakes

1. **Organizing by type and never revisiting.** Switch to feature folders early.
2. **Mixed-case filenames** causing export-only bugs (see section 5).
3. **Moving files in Finder (macOS) or Explorer (Windows)** without reopening the project and checking references.
4. **One giant scene** with everything in it. Split into scenes you can run alone.
5. **Putting game code in `addons/`.**
6. **Committing `.godot/`**, which bloats the repo and creates merge conflicts.
7. **Too many autoloads.** Each one is a hidden dependency for everything.
8. **Deep nesting.** More than 3-4 folder levels usually means over-organizing.
9. **Dumping `.psd`/`.blend` files into `res://` unprotected.** They slow imports, inflate exports, and clutter the dock. Use section 4.
10. **Committing big binaries without Git LFS**, which permanently bloats the repository history.
11. **Creating folders "just in case".** Empty structure is noise.

---

### 12. Checklist for a new project

- [ ] Decide where raw sources live (section 4) **before** the first art file is added.
- [ ] Create the folder skeleton from section 3 (only the folders you need now).
- [ ] Add the `.gitignore` from section 9 before the first commit.
- [ ] Set up Git LFS for `.psd`/`.blend`/audio sessions if you will commit them.
- [ ] Decide naming conventions (section 5) and stick to them.
- [ ] Put reusable pieces in `components/`.
- [ ] Register only essential autoloads.
- [ ] Write the folder layout in your README so future-you remembers.

---

<a id="17-tips"></a>
## 17. Tips

### Related notes

- [Primer](#8-primer) and [Scripting deep dive](020_scripting-and-architecture.md#14-scripting-deep-dive) — Godot concepts and GDScript explained.
- [State machines](020_scripting-and-architecture.md#15-state-machines) — structuring behavior.
- [Animation](040_animation.md#3-animation), [Camera](030_gameplay-and-ai.md#5-camera), [UI](060_ui-and-audio.md#18-ui), [Save/load/export](070_data-and-delivery.md#13-saving-and-exporting), [AI](030_gameplay-and-ai.md#2-ai), and [Game flow](020_scripting-and-architecture.md#7-gameflow) — focused topic guides.

Short, practical habits. Longer explanations live in those topic notes.

**Shortcut notation:** macOS first, then Windows/Linux. `Cmd` (⌘) on Mac corresponds to `Ctrl` on Windows/Linux, and `Option` (⌥) corresponds to `Alt`. For example, `Cmd+S` / `Ctrl+S`. Bindings can vary by Godot version and editor settings; verify them in **Editor → Editor Settings → Shortcuts**.

### Editor shortcuts

| macOS | Windows / Linux | What it does |
|---|---|---|
| `F5` | `F5` | Run the project (main scene) on either platform |
| `F6` | `F6` | Run the **currently open** scene, great for testing in isolation |
| `Cmd+D` | `Ctrl+D` | Duplicate the selected node(s) |
| `Cmd+A` | `Ctrl+A` | Add a child node to the selected node (Scene dock) |
| `Enter` (Finder-style) or `F2` | `F2` | Rename the selected node |
| `Cmd+Shift+A` | `Ctrl+Shift+A` | Instantiate a scene as a child node |
| `Cmd+K` | `Ctrl+K` | Comment/uncomment lines in the script editor |
| `Cmd+Shift+F` | `Ctrl+Shift+F` | Find in all files |
| `Cmd+Click` on a symbol | `Ctrl+Click` | Jump to its definition |
| `Ctrl+Space` | `Ctrl+Space` | Force autocomplete (Ctrl on both; Cmd+Space is Spotlight on Mac) |
| `Cmd+S` / `Cmd+Option+S` | `Ctrl+S` / `Ctrl+Shift+Alt+S` | Save scene / save all scenes |
| `Q W E R` | `Q W E R` | Select / Move / Rotate / Scale tool in the viewport |

**Verify on your machine:** the exact bindings differ between Godot versions and change when you rebind keys. The authoritative list is **Editor → Editor Settings → Shortcuts** (on Mac the Editor menu is under the `Godot` app menu: Godot → Editor Settings). Search for an action there and you will see its binding for your OS. The F5/F6 keys are the safest to remember because they are the same everywhere; some Mac keyboards need `Fn` held for F-keys.

### Drag and drop tricks

- **Drag a node from the Scene dock into a script** to paste its `$Path`. Hold `Cmd` (Mac) / `Ctrl` (Windows) while dropping to get a `@onready` variable line.
- **Drag a node into an `@export` slot** in the Inspector to assign a node reference.
- **Drag a scene from the FileSystem into the viewport** to instance it where you drop it.
- **Drag a resource file onto a property** (a texture onto `texture`) to assign it.

### Scene and node habits

- **Right-click a node → Access as Unique Name** (`%Name`) so scripts keep working when you rearrange the tree.
- **Right-click → Save Branch as Scene** to turn part of a scene into a reusable scene.
- **Right-click → Change Type** to swap a node's type without rebuilding it.
- **Build small scenes.** One scene per thing (Player, Enemy, Bullet, Coin). Test each alone with the run-current-scene shortcut.
- **Name nodes clearly.** The name is part of paths, signals and debugging output.
- **Group related nodes** under plain `Node`, `Node2D` or `Node3D` parents to keep the tree tidy.
- **Use Editable Children sparingly.** Prefer exposing what you need through `@export` variables on the scene's root script.

### Scripting habits

- **Use types** (`var speed: float`, `var dir := Vector3.ZERO`) for better editor hints and earlier type-error feedback. See [GDScript types](020_scripting-and-architecture.md#1-gdscript-fundamentals).
- **Use `print()` freely while learning**, and `print_debug()` for the file and line. Remove noise later.
- **`push_warning()` and `push_error()`** show up in the debugger with stack traces, better than plain print for real problems.
- **`assert(condition, "message")`** documents assumptions; it triggers in debug builds only.
- **Never hard-code input keys.** Use Input Map actions.
- **Put collision-based movement in `_physics_process`, visuals in `_process`.** See the [callback overview](020_scripting-and-architecture.md#3-the-full-callback-set).
- **Multiply per-second changes by `delta`** (speed, rotation, timers) so they do not depend on frame rate. See [frame-time math](020_scripting-and-architecture.md#7-math-you-will-use-constantly).
- **Prefer signals over polling.** Don't check every frame if something can announce when it changes.
- **Expose tuning values with `@export`** to edit them in the Inspector; see [annotations](020_scripting-and-architecture.md#2-annotations-the-keywords).
- **Use `class_name`** when a script should have a globally recognized type; see [class names](020_scripting-and-architecture.md#1-gdscript-fundamentals).

### Live tweaking

- While the game runs, open the **Remote** tab in the Scene dock. Select a node and change properties in the Inspector. The change is live and **not saved**, so note values you like and re-enter them in the editor scene.
- Enable **Debug → Visible Collision Shapes** to see colliders. Most "why isn't it colliding" bugs become obvious.
- **Debug → Visible Navigation** does the same for navigation meshes (important for the AI guide).
- **Debug → Synchronize Scene Changes** pushes editor changes into the running game.

### Debugging workflow

1. **Read the red error text.** It names the script, the line, and often the cause.
2. A `Nil` error ("Invalid access to a property on a base object of type 'Nil'") means a variable is empty: a wrong node path, a node not yet in the tree, or a missing export assignment.
3. **Click a breakpoint margin** (the dot left of a line number) to pause there and inspect variables in the Debugger.
4. Use the **Profiler** and **Monitors** tabs in the Debugger to check frame time, memory and node counts before guessing about performance.
5. A growing **Object count / Orphan nodes** number means you create nodes but never free them. Use `queue_free()`.

### Project organization

```
res://
├── scenes/        (player/, enemies/, levels/, ui/)
├── scripts/       (or keep each script next to its scene)
├── assets/        (art/, audio/, fonts/)
├── resources/     (.tres data: items, themes, stats)
└── autoloads/     (global scripts)
```

- Use **`snake_case` for file and folder names**. **This matters especially for you:** macOS filesystems are usually case-insensitive, so `Player.png` and `player.png` are the same file on your Mac. Windows behaves the same. Linux and Web exports are case-sensitive, so a case mismatch works on your machine and breaks in the export.
- Keep a scene and its script together and named the same (`player.tscn`, `player.gd`).
- **Don't move or rename files outside the editor.** Doing it in the FileSystem dock updates references automatically; doing it in Finder or Explorer can break them.

### Git and version control

- **Commit:** `project.godot`, `.tscn`, `.gd`, `.tres`, `*.import`, assets, `export_presets.cfg`.
- **Ignore:** `.godot/` (the import cache), export output folders, keystores and credentials.
- **Ignore `.DS_Store`** (macOS Finder metadata) so it never lands in the repo.
- Godot can generate a `.gitignore` for you when you choose Git as the version control plugin in the Project Manager.
- **Commit small and often.** Scene files are text but can produce large diffs if you shuffle many nodes at once.
- **Use branches for experiments.** Merge conflicts in `.tscn` files are usually resolvable by hand since they are readable text.
- Add a `.gitattributes` with `* text=auto eol=lf` to avoid line-ending churn when you work on both macOS and Windows.

### Performance reminders

- Cache node lookups in `@onready` variables instead of calling `get_node` / `$` every frame. See the [node-reference guide](020_scripting-and-architecture.md#4-finding-and-referencing-nodes-safely).
- Turn off processing on nodes that do not need it: `set_process(false)` stops per-frame `_process` callbacks.
- Use **`MultiMeshInstance3D`** (or `MultiMeshInstance2D` in 2D) for thousands of identical objects, such as grass or repeated effects.
- Reuse (pool) frequently spawned objects instead of instancing and freeing every time.
- Profile first. Measure the problem before optimizing.

### Learning and ecosystem

- **The in-editor help:** press `F1` (or open Help if your OS captures it), or use `Cmd+Click` / `Ctrl+Click` on a class name to open its offline class reference.
- **Official docs:** docs.godotengine.org. Pick the version that matches your editor.
- **Asset Library** (the AssetLib tab in the editor) for plugins and demos. Read a plugin's code before trusting it.
- **Official demo projects** (`godot-demo-projects` on GitHub) show idiomatic examples of nearly every feature.
- **Read other people's scenes.** Everything is text and node-based, so open-source Godot projects are easy to learn from.

### macOS and Windows notes

- **Gatekeeper:** on Mac, an exported game that isn't signed and notarized triggers a warning on other people's machines. Fine for testing on your own Mac (see the saving and exporting section).
- **Windows SmartScreen** gives a similar warning for unsigned `.exe` files.
- **Mac F-keys:** if F5/F6 trigger brightness or media, hold `Fn` or enable "Use F1, F2 etc. keys as standard function keys" in System Settings → Keyboard.
- **Moving the project between machines:** use Git, not a shared folder. The `.godot/` cache is machine-specific and regenerates on first open.

### Mindset

- **Think in scenes.** If a thing could appear more than once, or be tested alone, it is a scene.
- **Call down, signal up.** Parents command children; children announce events.
- **Data in Resources, behavior in Nodes.**
- **Start with the smallest working version**, then add one feature at a time. Get the character moving and jumping before building the world around it.

---

