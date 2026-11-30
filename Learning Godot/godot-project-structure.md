# Godot Project Structure

Companion to `godot-primer.md`. This explains how to organize a Godot project so it stays manageable as it grows.

---

## 1. Why structure matters

Godot does not force a folder layout. Unreal gives you a `Content` folder with conventions; Godot gives you an empty `res://` and lets you do anything. That freedom is why projects turn messy by month three. A layout decided early costs nothing; reorganizing 400 files later costs a weekend.

**`res://`** is the project root as seen by Godot. Every resource path starts with it (e.g. `res://player/player.tscn`). It maps to the folder containing `project.godot`. Anything *outside* that folder does not exist for Godot (this matters for section 4, raw assets).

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
This is what the official docs recommend: *"the most common approach is to group assets as close to scenes as possible; when a project grows, it makes it more maintainable."* A scene and its script belong together because they are edited together. It also makes deleting or reusing a feature trivial: copy one folder.

**Recommended: by feature, with a few shared folders by type.**

Source: [Godot docs, Project organization](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html).

---

## 3. A suggested layout (every line explained)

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
                             # See the composition section of godot-scripting-deep-dive.md.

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

## 4. Where do raw (source) asset files go?

**Raw asset** (also called *source* or *authoring* file) = the file you edit in an art tool: `.psd` (Photoshop), `.kra` (Krita), `.aseprite` (Aseprite), `.blend` (Blender), `.fbx` as exported from a DCC tool, `.wav` project sessions, `.xcf` (GIMP). **Game-ready asset** = the exported file Godot actually uses: `.png`, `.glb`, `.ogg`.

The distinction matters because Godot tries to **import** every file it recognizes inside `res://`. Importing converts the file into an optimized internal format stored in `.godot/imported/`. Source files you never use in-game waste import time, bloat the exported game, and clutter the FileSystem dock.

### What Godot does with each format

| File | Does Godot import it? | Notes |
|---|---|---|
| `.png`, `.jpg`, `.svg`, `.webp` | Yes (as textures) | Game-ready 2D art. |
| `.glb` / `.gltf` | Yes | **glTF 2.0 is the format Godot recommends** for 3D. `.glb` = one binary file; `.gltf` = JSON plus separate texture/buffer files. |
| `.fbx` | Yes (Godot 4.3+ uses the built-in `ufbx` importer by default) | Common from asset stores and Maya/3ds Max/Mixamo. Works, but glTF is preferred when you have the choice. |
| `.blend` | Yes, **if Blender is installed** | Godot calls Blender in the background to convert to glTF. See below. |
| `.dae`, `.obj` | Yes | Older formats; still supported. |
| `.psd`, `.kra`, `.aseprite`, `.xcf` | **No** (not natively) | Godot has no importer for these. Export a `.png` and use that. |
| `.wav`, `.ogg`, `.mp3` | Yes | Game-ready audio. |

Sources: [Importing 3D scenes](https://docs.godotengine.org/en/latest/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html) and [Import process](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/import_process.html). I have not checked behavior for `.psd`/`.kra`/`.aseprite` in the docs: that row is from my own experience, plus community add-ons exist that import some of them. Verify in your editor version if it matters.

### Option A (recommended for most): keep sources OUTSIDE the Godot project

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
  README.md
```

**Why this is the safest option:**
- Godot cannot import, index, or accidentally export what it cannot see.
- No `.gdignore` to remember.
- Artists can have their own folder rules.
- Matches the guidance from a Godot best-practice reference: *"keep editable sources in an authoring directory outside the Godot project"* ([Blender pipeline notes](https://github.com/gigio1023/godot-best-practice/blob/main/skills/godot-best-practice/references/blender-pipeline.md), a community document, not official).

**Cost:** the workflow is two steps (export from the art tool into `game/`, then Godot imports). That is normal and keeps the pipeline explicit. In Blender/Krita, set the export path once and re-export with one click.

### Option B: keep sources INSIDE the project, hidden with `.gdignore`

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

Source: [Project organization, Ignoring specific folders](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html).

### Option C: `.blend` files directly in the project (the Blender shortcut)

Godot 4 can import `.blend` files directly: save in Blender, switch to Godot, and the change appears. Behind the scenes it calls Blender's glTF exporter. Trade-offs from the docs:
- **Every teammate needs Blender installed** (and a compatible version, 3.0+, 3.5+ recommended, official release from blender.org rather than a Linux package).
- If Godot cannot find Blender, set the path in **Editor Settings > Filesystem > Import > Blender**.
- To keep `.blend` files in the project **without** importing them, disable **Filesystem > Import > Blender > Enabled** in the advanced Project Settings.
- The exported game does not need Blender; only the editor does.

If teammates or build machines may lack Blender, export `.glb` from Blender and commit that instead.

### Which one should I pick?

| Situation | Choice |
|---|---|
| Solo, simple, want fastest Blender iteration | Option C (`.blend` in project) |
| Team, CI builds, or non-Blender artists | Option A (sources outside, commit `.glb`) |
| Want one folder but clean exports | Option B (`_source/` + `.gdignore`) |
| Not sure | **Option A.** It is the easiest to migrate away from. |

### Rules that apply to all options

1. **Commit the game-ready export too** (`.glb`, `.png`), not only the source. A fresh checkout should open and run without anyone re-exporting.
2. **Large binary files and Git:** `.psd`, `.blend`, and `.wav` sessions are big and cannot be merged. Use **Git LFS** (Large File Storage: Git stores a small pointer and the real file lives on a separate server) for them, and set it up *before* the first commit of those files. Check your hosting plan's LFS quota first.
3. **Name sources to match the export:** `player.blend` exports to `player.glb`. You will thank yourself in a year.
4. **Use `snake_case` and lowercase for source files too** (see section 5).
5. **Third-party packs you downloaded** (Kenney, itch.io, asset store) go in `addons/` or the consuming feature's folder as game-ready files. Keep the original zip outside the project, with its license text. Record the license in your vault.

---

## 5. Naming conventions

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

## 6. Scenes as the unit of organization

In Godot, a **scene** is a reusable tree of nodes saved to a file. Think of it as Unreal's Blueprint class, but lighter. Rules of thumb:

- **One scene = one concept** (a player, a door, a health bar).
- **Scenes should work alone.** You should be able to press `Cmd+R` (macOS) / `F6` (Windows) to run just that scene and see it behave. If it crashes because it expects a parent that isn't there, it is too coupled.
- **Call down, signal up:** a parent may call methods on its children; children should emit signals and let the parent react. This keeps children reusable. (Detailed in `godot-scripting-deep-dive.md`.)
- **Don't reach across the tree** with long paths like `get_node("../../UI/Health")`. If you need to, a signal or an autoload event bus is better.

---

## 7. Autoloads: global scripts

Project Settings -> Globals (Autoload) registers a script or scene that loads at startup and lives forever, accessible by name from anywhere. Good for: game state, event bus, audio manager, save system. Bad for: anything that belongs to one level or one character. See `godot-gameflow.md` for a recommended set.

Keep autoloads in `res://autoload/` so you can see at a glance what is global.

---

## 8. Resources and data

A custom `Resource` (`extends Resource` with `class_name`) lets you create data files in the editor: item stats, enemy definitions, dialogue. They are saved as `.tres` (text) or `.res` (binary).

- Put the **script** and the **data files** in `res://resources/` (or next to the feature that uses them).
- Remember resources are **shared by reference**: two nodes using the same `.tres` share one object. Use **Make Unique** in the Inspector, or `duplicate()` in code, when you want an independent copy.

---

## 9. Things Godot creates that you should know about

| Item | What it is | Commit to Git? |
|---|---|---|
| `project.godot` | Project settings, input map, autoloads | Yes |
| `*.tscn`, `*.tres`, `*.gd` | Your content | Yes |
| `*.import` | Import settings for each asset | Yes |
| `*.uid` | Stable unique ID per script/resource (Godot 4.4+), so references survive moves and renames | Yes |
| `.godot/` | Cache (imported data, editor state) | **No** |
| `export_presets.cfg` | Export settings | Yes (but may contain secrets: check) |
| `.DS_Store` | macOS folder metadata | **No** |

**Why `.import` files are committed but `.godot/` is not:** `.import` files hold your choices (compression, looping). `.godot/` holds the generated result, which Godot rebuilds on open.

**About `*.uid` files:** I am stating this from memory of Godot 4.4 changes, not from a source I checked this session. If your version does not create them, ignore the row.

A starter `.gitignore` (the file that tells Git what to skip):
```
.godot/          # generated cache, rebuilt automatically
.DS_Store        # macOS Finder metadata
*.translation    # compiled translation files, regenerated from your CSV/PO
export/          # your exported builds
builds/          # same idea, if you use this name instead
```
If you use Git LFS for raw assets (section 4), also add a `.gitattributes` file, for example:
```
*.psd filter=lfs diff=lfs merge=lfs -text
*.blend filter=lfs diff=lfs merge=lfs -text
```

---

## 10. Moving and renaming files safely

**Always move and rename inside Godot's FileSystem dock**, not in Finder/Explorer. Godot updates every reference to the file (scenes that use a script, scripts that `preload` a scene). If you move a file outside the editor, references break and you have to fix them by hand.

If you did move something outside: Godot will show "Dependencies" errors when opening scenes; use the repair dialog, or fix the path in a text editor since `.tscn` files are plain text.

**Exception:** source files in `art_source/` or `_source/` are invisible to Godot, so move them freely.

---

## 11. Common mistakes

1. **Organizing by type and never revisiting.** Switch to feature folders early.
2. **Mixed-case filenames** causing export-only bugs (see section 5).
3. **Moving files in Finder/Explorer**, breaking references.
4. **One giant scene** with everything in it. Split into scenes you can run alone.
5. **Putting game code in `addons/`.**
6. **Committing `.godot/`**, which bloats the repo and creates merge conflicts.
7. **Too many autoloads.** Each one is a hidden dependency for everything.
8. **Deep nesting.** More than 3-4 folder levels usually means over-organizing.
9. **Dumping `.psd`/`.blend` files into `res://` unprotected.** They slow imports, inflate exports, and clutter the dock. Use section 4.
10. **Committing big binaries without Git LFS**, which permanently bloats the repository history.
11. **Creating folders "just in case".** Empty structure is noise.

---

## 12. Checklist for a new project

- [ ] Decide where raw sources live (section 4) **before** the first art file is added.
- [ ] Create the folder skeleton from section 3 (only the folders you need now).
- [ ] Add the `.gitignore` from section 9 before the first commit.
- [ ] Set up Git LFS for `.psd`/`.blend`/audio sessions if you will commit them.
- [ ] Decide naming conventions (section 5) and stick to them.
- [ ] Put reusable pieces in `components/`.
- [ ] Register only essential autoloads.
- [ ] Write the folder layout in your README so future-you remembers.
