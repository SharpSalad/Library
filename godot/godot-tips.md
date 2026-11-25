# Godot Tips

Short, practical habits. Longer explanations live in the topic files: `godot-primer.md`, `godot-scripting-deep-dive.md`, `godot-state-machines.md`, `godot-animation.md`, `godot-camera.md`, `godot-ui.md`, `godot-save-load-export.md`.

## Editor shortcuts

| Shortcut | What it does |
|---|---|
| `F5` | Run the project (main scene) |
| `F6` | Run the **currently open** scene, great for testing in isolation |
| `F7` / `F8` | Pause / stop the running game (varies by version; see Debug menu) |
| `Ctrl+D` | Duplicate the selected node(s) |
| `Ctrl+A` | Add a child node to the selected node (Scene dock) |
| `F2` | Rename the selected node |
| `Ctrl+Shift+A` | Instantiate a scene as a child node |
| `Ctrl+K` | Comment/uncomment lines in the script editor |
| `Ctrl+Shift+F` | Find in all files |
| `Ctrl+Click` on a symbol | Jump to its definition |
| `Ctrl+Space` | Force autocomplete |
| `Ctrl+S` / `Ctrl+Shift+S` | Save scene / save all |
| `Q W E R` | Select / Move / Rotate / Scale tool in the viewport |

Shortcuts can be rebound in **Editor → Editor Settings → Shortcuts** (macOS uses `Cmd` instead of `Ctrl`).

## Drag and drop tricks

- **Drag a node from the Scene dock into a script** to paste its `$Path` (hold `Ctrl` while dropping to get a `@onready` variable line).
- **Drag a node into an `@export` slot** in the Inspector to assign a node reference.
- **Drag a scene from the FileSystem into the viewport** to instance it where you drop it.
- **Drag a resource file onto a property** (a texture onto `texture`) to assign it.

## Scene and node habits

- **Right-click a node → Access as Unique Name** (`%Name`) so scripts keep working when you rearrange the tree.
- **Right-click → Save Branch as Scene** to turn part of a scene into a reusable scene.
- **Right-click → Change Type** to swap a node's type without rebuilding it.
- **Build small scenes.** One scene per thing (Player, Enemy, Bullet, Coin). Test each alone with `F6`.
- **Name nodes clearly.** The name is part of paths, signals and debugging output.
- **Group related nodes** with Node2D/Node3D or plain `Node` parents to keep the tree tidy.
- **Use Editable Children** sparingly. Prefer exposing what you need through `@export` variables on the scene's root script.

## Scripting habits

- **Type your variables** (`var speed: float`, `var dir := Vector3.ZERO`). You get autocomplete and earlier errors.
- **Use `print()` freely while learning**, and `print_debug()` for the file and line. Remove noise later.
- **`push_warning()` and `push_error()`** show up in the debugger with stack traces, better than plain print for real problems.
- **`assert(condition, "message")`** documents assumptions; it triggers in debug builds only.
- **Never hard-code input keys.** Use Input Map actions.
- **Put movement in `_physics_process`, visuals in `_process`.**
- **Multiply by `delta`** whenever you change something per second (speed, rotation, timers).
- **Prefer signals over polling.** Don't check every frame if something can announce when it changes.
- **Use `@export` for tuning values** so you can tweak them in the Inspector, even while the game runs (see below).
- **Use `class_name`** on scripts you reference from many places.

## Live tweaking

- While the game runs, open the **Remote** tab in the Scene dock. Select a node and change properties in the Inspector. The change is live and **not saved**, so note down values you like and re-enter them in the editor scene.
- Enable **Debug → Visible Collision Shapes** to see colliders. Most "why isn't it colliding" bugs become obvious.
- **Debug → Visible Navigation** does the same for navigation meshes.
- **Debug → Synchronize Scene Changes** pushes editor changes into the running game.

## Debugging workflow

1. **Read the red error text.** It names the script, the line, and often the cause.
2. A `null instance` error ("Invalid access to property on a base object of type 'Nil'") means a variable is empty: a wrong node path, a node not yet in the tree, or a missing export assignment.
3. **Click a breakpoint margin** (the dot left of a line number) to pause there and inspect variables in the Debugger.
4. Use the **Profiler** and **Monitors** tabs in the Debugger to check frame time, memory and node counts before guessing about performance.
5. A growing **Object count / Orphan nodes** number means you create nodes but never free them. Use `queue_free()`.

## Project organization

A simple structure that scales:

```
res://
├── scenes/        (player/, enemies/, levels/, ui/)
├── scripts/       (or keep each script next to its scene)
├── assets/        (art/, audio/, fonts/)
├── resources/     (.tres data: items, themes, stats)
└── autoloads/     (global scripts)
```

- Use **`snake_case` for file and folder names**. Case sensitivity differs between operating systems, and consistent lowercase avoids export bugs.
- Keep a scene and its script together and named the same (`player.tscn`, `player.gd`).
- **Don't move or rename files outside the editor.** Moving inside the FileSystem dock updates references automatically; doing it in your OS file manager can break them. (If you must, use the **Dependencies** fix-up dialog.)

## Git and version control

- **Commit:** `project.godot`, `.tscn`, `.gd`, `.tres`, `*.import`, assets, `export_presets.cfg`.
- **Ignore:** `.godot/` (the import cache) and any export output folder, keystores and credentials.
- Godot can generate a `.gitignore` for you when you choose Git as the version control plugin in the Project Manager.
- **Commit small and often.** Scene files are text but can produce large diffs if you shuffle many nodes at once.
- **Use branches for experiments.** Merge conflicts in `.tscn` files are usually resolvable by hand since they are readable text.
- Add a `.gitattributes` with `* text=auto eol=lf` to avoid line-ending churn between Windows and Linux.

## Performance reminders

- Cache node lookups in `@onready` variables instead of calling `get_node` / `$` every frame.
- Turn off processing on nodes that don't need it: `set_process(false)`.
- Use **`MultiMeshInstance`** for thousands of identical objects (grass, bullets).
- Reuse (pool) frequently spawned objects instead of instancing and freeing every time.
- Profile first. Measure the problem before optimizing.

## Learning and ecosystem

- **The in-editor help:** press `F1` (or `Ctrl+Click` a class name) to open the offline class reference. It documents every node, property, method and signal.
- **Official docs:** docs.godotengine.org. Pick the version that matches your editor.
- **Asset Library** (inside the editor, AssetLib tab) for plugins and demos. Read a plugin's code before trusting it.
- **Official demo projects** (`godot-demo-projects` on GitHub) show idiomatic examples of nearly every feature.
- **Read other people's scenes.** Because everything is text and node-based, open-source Godot projects are easy to learn from.

## Mindset

- **Think in scenes.** If a thing could appear more than once, or be tested alone, it is a scene.
- **Call down, signal up.** Parents command children; children announce events.
- **Data in Resources, behavior in Nodes.**
- **Start with the smallest working version**, then add one feature at a time. Get the character moving and jumping before building the world around it.
