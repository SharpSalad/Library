# Godot Tips

Last reviewed: 2026-12-01

## Related notes

- [Primer](godot-primer.md)
- [Project structure](godot-project-structure.md)
- [Scripting deep dive](godot-scripting-deep-dive.md)
- [Coroutines and tweening](godot-coroutines-tweening.md)

## Editor shortcuts

| macOS | Windows / Linux | What it does |
|---|---|---|
| `Cmd+S` | `Ctrl+S` | Save the scene/project |
| `Cmd+Shift+S` | `Ctrl+Shift+S` | Save As |
| `Cmd+Z` | `Ctrl+Z` | Undo |
| `Cmd+Shift+Z` | `Ctrl+Y` | Redo |
| `Cmd+D` | `Ctrl+D` | Duplicate the selected node(s) |
| `Cmd+A` | `Ctrl+A` | Select all nodes in the Scene tree |
| `Cmd+Shift+F` | `Ctrl+Shift+F` | Find in all files |

Shortcuts can vary by editor version and keymap; check **Editor > Editor Settings > Shortcuts** if one doesn't match.

## Drag and drop tricks

- Drag a texture from FileSystem into the 2D viewport to create a `Sprite2D`.
- Drag an audio file into a scene to create an `AudioStreamPlayer`.
- Drag a `.tscn` into another scene to instance it.
- Drag a script from FileSystem onto a node to attach it.
- Drag a Resource from FileSystem into a compatible Inspector field.

## Scene and node habits

- Rename nodes with descriptive, stable names; scripts often reference those names.
- Use **Groups** for shared roles, not as a substitute for every direct reference.
- Use **Unique Name in Owner** (`%NodeName`) for stable scene-local references.
- Turn on **Editable Children** only when the instance must expose inherited child structure.
- Keep reusable components in their own scenes; compose scenes rather than building a monolith.

## Scripting habits

- **Use tabs** for indentation (official GDScript style).
- Name callbacks with the underscore prefix (e.g. `_on_button_pressed`).
- Use `@export` for values designers should tune in the Inspector.
- Use `@onready` for node references that need the scene tree.
- **Never hard-code input keys.** Use Input Map actions.
- In physics callbacks, use `delta` consistently and call `move_and_slide()` for CharacterBody motion.
- Prefer clear types at API boundaries; don't annotate every temporary variable if inference is obvious.

## Live tweaking

You can often change Inspector values while the game runs. Many changes persist when you stop, but don't assume every runtime change will be saved. Use remote scene inspection to distinguish the running game from the local edited scene.

## Debugging workflow

1. Read the first error in the Output panel; later errors may be cascading symptoms.
2. Use breakpoints and inspect locals in the Debugger.
3. Print key values temporarily, then remove the noise.
4. Use the **Remote** scene tree to inspect the running game.
5. Test one small change at a time; use Git to compare or revert.

## Project organization

A lightweight starting layout:

```
res://
├── scenes/
├── scripts/
├── assets/        (art/, audio/, fonts/)
├── resources/
└── autoloads/     (global scripts)
```

Godot projects don't require this layout. Prefer a structure that helps you find and reuse things without excessive nesting.

## Git and version control

- Commit `project.godot`, scenes, scripts, and source assets.
- Usually ignore `.godot/` and generated imports; decide based on your team workflow.
- Work in small commits, inspect diffs, and avoid committing generated noise.
- Text scenes/resources diff cleanly, so review the actual changes.

## Performance reminders

- Profile before optimizing; use the built-in Profiler and monitors.
- Avoid repeated scene-tree searches in hot paths; store references when appropriate.
- Disable `_process()` when a node no longer needs per-frame work.
- Use object pooling only when profiling shows spawning/freeing is costly.

## Learning and ecosystem

- The built-in class reference and demo projects are useful and version-aware.
- Check documentation for the exact Godot major version you're using.
- Asset Library addons can help, but inspect permissions, maintenance, and licensing.
- Keep third-party addons under version control so the project is reproducible.

## macOS and Windows notes

On macOS, editor shortcuts generally use **Cmd**; on Windows/Linux, use **Ctrl**. Check the editor's shortcut settings if your OS, keyboard layout, or configured keymap differs.

## Mindset

- **Nodes own behavior; Resources hold reusable data.**
- **Scenes are composition.** Keep them small enough to understand and reuse.
- **Data in Resources, behavior in Nodes.**

