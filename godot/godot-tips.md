# Godot Tips

Last reviewed: 2026-12-01

## Related notes

- [Primer](godot-primer.md) and [Scripting deep dive](godot-scripting-deep-dive.md) — Godot concepts and GDScript explained.
- [State machines](godot-state-machines.md) — structuring behavior.
- [Animation](godot-animation.md), [Camera](godot-camera.md), [UI](godot-ui.md), [Save/load/export](godot-save-load-export.md), [AI](godot-ai.md), and [Game flow](godot-gameflow.md) — focused topic guides.

Short, practical habits. Longer explanations live in those topic notes.

**Shortcut notation:** macOS first, then Windows/Linux. `Cmd` (⌘) on Mac corresponds to `Ctrl` on Windows/Linux, and `Option` (⌥) corresponds to `Alt`. For example, `Cmd+S` / `Ctrl+S`. Bindings can vary by Godot version and editor settings; verify them in **Editor → Editor Settings → Shortcuts**.

## Editor shortcuts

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

## Drag and drop tricks

- **Drag a node from the Scene dock into a script** to paste its `$Path`. Hold `Cmd` (Mac) / `Ctrl` (Windows) while dropping to get a `@onready` variable line.
- **Drag a node into an `@export` slot** in the Inspector to assign a node reference.
- **Drag a scene from the FileSystem into the viewport** to instance it where you drop it.
- **Drag a resource file onto a property** (a texture onto `texture`) to assign it.

## Scene and node habits

- **Right-click a node → Access as Unique Name** (`%Name`) so scripts keep working when you rearrange the tree.
- **Right-click → Save Branch as Scene** to turn part of a scene into a reusable scene.
- **Right-click → Change Type** to swap a node's type without rebuilding it.
- **Build small scenes.** One scene per thing (Player, Enemy, Bullet, Coin). Test each alone with the run-current-scene shortcut.
- **Name nodes clearly.** The name is part of paths, signals and debugging output.
- **Group related nodes** under plain `Node`, `Node2D` or `Node3D` parents to keep the tree tidy.
- **Use Editable Children sparingly.** Prefer exposing what you need through `@export` variables on the scene's root script.

## Scripting habits

- **Use types** (`var speed: float`, `var dir := Vector3.ZERO`) for better editor hints and earlier type-error feedback. See [GDScript types](godot-scripting-deep-dive.md#1-gdscript-fundamentals).
- **Use `print()` freely while learning**, and `print_debug()` for the file and line. Remove noise later.
- **`push_warning()` and `push_error()`** show up in the debugger with stack traces, better than plain print for real problems.
- **`assert(condition, "message")`** documents assumptions; it triggers in debug builds only.
- **Never hard-code input keys.** Use Input Map actions.
- **Put collision-based movement in `_physics_process`, visuals in `_process`.** See the [callback overview](godot-scripting-deep-dive.md#3-the-full-callback-set).
- **Multiply per-second changes by `delta`** (speed, rotation, timers) so they do not depend on frame rate. See [frame-time math](godot-scripting-deep-dive.md#7-math-you-will-use-constantly).
- **Prefer signals over polling.** Don't check every frame if something can announce when it changes.
- **Expose tuning values with `@export`** to edit them in the Inspector; see [annotations](godot-scripting-deep-dive.md#2-annotations-the--keywords).
- **Use `class_name`** when a script should have a globally recognized type; see [class names](godot-scripting-deep-dive.md#1-gdscript-fundamentals).

## Live tweaking

- While the game runs, open the **Remote** tab in the Scene dock. Select a node and change properties in the Inspector. The change is live and **not saved**, so note values you like and re-enter them in the editor scene.
- Enable **Debug → Visible Collision Shapes** to see colliders. Most "why isn't it colliding" bugs become obvious.
- **Debug → Visible Navigation** does the same for navigation meshes (important for the AI guide).
- **Debug → Synchronize Scene Changes** pushes editor changes into the running game.

## Debugging workflow

1. **Read the red error text.** It names the script, the line, and often the cause.
2. A `Nil` error ("Invalid access to a property on a base object of type 'Nil'") means a variable is empty: a wrong node path, a node not yet in the tree, or a missing export assignment.
3. **Click a breakpoint margin** (the dot left of a line number) to pause there and inspect variables in the Debugger.
4. Use the **Profiler** and **Monitors** tabs in the Debugger to check frame time, memory and node counts before guessing about performance.
5. A growing **Object count / Orphan nodes** number means you create nodes but never free them. Use `queue_free()`.

## Project organization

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

## Git and version control

- **Commit:** `project.godot`, `.tscn`, `.gd`, `.tres`, `*.import`, assets, `export_presets.cfg`.
- **Ignore:** `.godot/` (the import cache), export output folders, keystores and credentials.
- **Ignore `.DS_Store`** (macOS Finder metadata) so it never lands in the repo.
- Godot can generate a `.gitignore` for you when you choose Git as the version control plugin in the Project Manager.
- **Commit small and often.** Scene files are text but can produce large diffs if you shuffle many nodes at once.
- **Use branches for experiments.** Merge conflicts in `.tscn` files are usually resolvable by hand since they are readable text.
- Add a `.gitattributes` with `* text=auto eol=lf` to avoid line-ending churn when you work on both macOS and Windows.

## Performance reminders

- Cache node lookups in `@onready` variables instead of calling `get_node` / `$` every frame. See the [node-reference guide](godot-scripting-deep-dive.md#4-finding-and-referencing-nodes-safely).
- Turn off processing on nodes that do not need it: `set_process(false)` stops per-frame `_process` callbacks.
- Use **`MultiMeshInstance3D`** (or `MultiMeshInstance2D` in 2D) for thousands of identical objects, such as grass or repeated effects.
- Reuse (pool) frequently spawned objects instead of instancing and freeing every time.
- Profile first. Measure the problem before optimizing.

## Learning and ecosystem

- **The in-editor help:** press `F1` (or open Help if your OS captures it), or use `Cmd+Click` / `Ctrl+Click` on a class name to open its offline class reference.
- **Official docs:** docs.godotengine.org. Pick the version that matches your editor.
- **Asset Library** (the AssetLib tab in the editor) for plugins and demos. Read a plugin's code before trusting it.
- **Official demo projects** (`godot-demo-projects` on GitHub) show idiomatic examples of nearly every feature.
- **Read other people's scenes.** Everything is text and node-based, so open-source Godot projects are easy to learn from.

## macOS and Windows notes

- **Gatekeeper:** on Mac, an exported game that isn't signed and notarized triggers a warning on other people's machines. Fine for testing on your own Mac (see `godot-save-load-export.md`).
- **Windows SmartScreen** gives a similar warning for unsigned `.exe` files.
- **Mac F-keys:** if F5/F6 trigger brightness or media, hold `Fn` or enable "Use F1, F2 etc. keys as standard function keys" in System Settings → Keyboard.
- **Moving the project between machines:** use Git, not a shared folder. The `.godot/` cache is machine-specific and regenerates on first open.

## Mindset

- **Think in scenes.** If a thing could appear more than once, or be tested alone, it is a scene.
- **Call down, signal up.** Parents command children; children announce events.
- **Data in Resources, behavior in Nodes.**
- **Start with the smallest working version**, then add one feature at a time. Get the character moving and jumping before building the world around it.
