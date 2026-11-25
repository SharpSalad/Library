# Godot Project Structure

Companion to `godot-primer.md`. This explains how to organize a Godot project so it stays manageable as it grows. Shortcuts are given macOS first, then Windows/Linux.

---

## 1. Why structure matters

Godot does not force a folder layout. Unreal gives you a `Content` folder with conventions; Godot gives you an empty `res://` and lets you do anything. That freedom is why projects turn messy by month three. A layout decided early costs nothing; reorganizing 400 files later costs a weekend.

**`res://`** is the project root as seen by Godot. Every resource path starts with it (e.g. `res://player/player.tscn`). It maps to the folder containing `project.godot`.

---

## 2. The big decision: organize by type or by feature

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
This is what most Godot developers recommend, and the official docs favor it. A scene and its script belong together because they are edited together. It also makes deleting or reusing a feature trivial: copy one folder.

**Recommended: by feature, with a few shared folders by type.**

---

## 3. A suggested layout

```
res://
  project.godot
  autoload/            # global scripts (Game, Events, Audio, Save)
  characters/
    player/
    enemies/
  levels/
    level_01/
    level_02/
  ui/
    hud/
    menus/
  items/
  components/          # reusable nodes: HealthComponent, Hitbox, etc.
  resources/           # custom Resource scripts and .tres data files
  shared/
    shaders/
    materials/
    fonts/
    themes/
  audio/
    music/
    sfx/
  vfx/
  addons/              # third-party plugins (managed by Godot)
  tests/
```

Notes:
- **`addons/`** is a special folder: Godot looks there for plugins. Never put your own game code in it.
- **`components/`** holds small reusable scenes/scripts you attach to many things (see the composition section of `godot-scripting-deep-dive.md`).
- Level-specific art stays in the level folder; art used by many things goes in `shared/`.

---

## 4. Naming conventions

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

**Why lowercase filenames:** macOS and Windows file systems are case-insensitive by default; Linux and web exports are case-sensitive. `Player.tscn` loaded as `player.tscn` works on your Mac and breaks in an export. Always-lowercase removes the whole class of bug.

**Script next to scene, same name:** `player.tscn` + `player.gd`. You find them instantly.

---

## 5. Scenes as the unit of organization

In Godot, a **scene** is a reusable tree of nodes saved to a file. Think of it as Unreal's Blueprint class, but lighter. Rules of thumb:

- **One scene = one concept** (a player, a door, a health bar).
- **Scenes should work alone.** You should be able to press `Cmd+R` (macOS) / `F6` (Windows) to run just that scene and see it behave. If it crashes because it expects a parent that isn't there, it is too coupled.
- **Call down, signal up:** a parent may call methods on its children; children should emit signals and let the parent react. This keeps children reusable. (Detailed in `godot-scripting-deep-dive.md`.)
- **Don't reach across the tree** with long paths like `get_node("../../UI/Health")`. If you need to, a signal or an autoload event bus is better.

---

## 6. Autoloads: global scripts

Project Settings -> Globals (Autoload) registers a script or scene that loads at startup and lives forever, accessible by name from anywhere. Good for: game state, event bus, audio manager, save system. Bad for: anything that belongs to one level or one character. See `godot-gameflow.md` for a recommended set.

Keep autoloads in `res://autoload/` so you can see at a glance what is global.

---

## 7. Resources and data

A custom `Resource` (`extends Resource` with `class_name`) lets you create data files in the editor: item stats, enemy definitions, dialogue. They are saved as `.tres` (text) or `.res` (binary).

- Put the **script** and the **data files** in `res://resources/` (or next to the feature that uses them).
- Remember resources are **shared by reference**: two nodes using the same `.tres` share one object. Use **Make Unique** in the Inspector, or `duplicate()` in code, when you want an independent copy.

---

## 8. Things Godot creates that you should know about

| Item | What it is | Commit to Git? |
|---|---|---|
| `project.godot` | Project settings, input map, autoloads | Yes |
| `*.tscn`, `*.tres`, `*.gd` | Your content | Yes |
| `*.import` | Import settings for each asset | Yes |
| `.godot/` | Cache (imported data, editor state) | **No** |
| `export_presets.cfg` | Export settings | Yes (but may contain secrets: check) |
| `.DS_Store` | macOS folder metadata | **No** |

**Why `.import` files are committed but `.godot/` is not:** `.import` files hold your choices (compression, looping). `.godot/` holds the generated result, which Godot rebuilds on open.

A starter `.gitignore`:
```
.godot/
.DS_Store
*.translation
export/
builds/
```

---

## 9. Moving and renaming files safely

**Always move and rename inside Godot's FileSystem dock**, not in Finder/Explorer. Godot updates every reference to the file (scenes that use a script, scripts that `preload` a scene). If you move a file outside the editor, references break and you have to fix them by hand.

If you did move something outside: Godot will show "Dependencies" errors when opening scenes; use **Scene -> Open** and the repair dialog, or fix the path in a text editor since `.tscn` files are plain text.

---

## 10. Common mistakes

1. **Organizing by type and never revisiting.** Switch to feature folders early.
2. **Mixed-case filenames** causing export-only bugs (see section 4).
3. **Moving files in Finder/Explorer**, breaking references.
4. **One giant scene** with everything in it. Split into scenes you can run alone.
5. **Putting game code in `addons/`.**
6. **Committing `.godot/`**, which bloats the repo and creates merge conflicts.
7. **Too many autoloads.** Each one is a hidden dependency for everything.
8. **Deep nesting.** More than 3-4 folder levels usually means over-organizing.

---

## 11. Checklist for a new project

- [ ] Create the folder skeleton from section 3 (only the folders you need now).
- [ ] Add the `.gitignore` from section 8 before the first commit.
- [ ] Decide naming conventions (section 4) and stick to them.
- [ ] Put reusable pieces in `components/`.
- [ ] Register only essential autoloads.
- [ ] Write the folder layout in your README so future-you remembers.
