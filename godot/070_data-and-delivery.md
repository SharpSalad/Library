# Data and Delivery

**Index:** [Table of Contents](000_table-of-contents.md) · [Foundations](010_foundations.md) · [Scripting and Architecture](020_scripting-and-architecture.md) · [Gameplay and AI](030_gameplay-and-ai.md) · [Animation](040_animation.md) · [Rendering and World](050_rendering-and-world.md) · [UI and Audio](060_ui-and-audio.md)

<a id="19-saving-and-exporting"></a>
## 19. Saving and Exporting

Companion to the primer section. Covers persisting game data, settings, and building your game for players.

### Part 1: Saving and loading

#### 19.1. Where files go: `res://` vs `user://`

- **`res://`** is your project folder. In an **exported** game it is **read-only** (packed inside the executable/PCK). Never save there.
- **`user://`** is a per-user, writable folder that Godot maps to the right place on each OS (e.g. `%APPDATA%\Godot\app_userdata\<project>` on Windows). **All save data goes here.**

You can open the folder from the editor: **Project → Open User Data Folder**. The project name (or `config/name`) decides the subfolder, so set a stable name early.

### 19.2. Choosing a format

| Method | Good for | Notes |
|---|---|---|
| `ConfigFile` | Settings (volume, keybinds, resolution) | INI-style, human-readable, easy |
| JSON | Save games, interoperability | Text, but only basic types (no Vector3, no Resources) |
| `var_to_str` / `FileAccess.store_var` | Save games using Godot types | Handles Vector2/3, Color, arrays natively |
| Custom `Resource` + `ResourceSaver` | Structured save data | Typed, editor-inspectable; **security caveat below** |

### 19.3. Settings with ConfigFile

```gdscript
const PATH := "user://settings.cfg"

func save_settings(volume: float, fullscreen: bool) -> void:
    var cfg := ConfigFile.new()
    cfg.set_value("audio", "master_volume", volume)   # section, key, value
    cfg.set_value("video", "fullscreen", fullscreen)
    cfg.save(PATH)

func load_settings() -> void:
    var cfg := ConfigFile.new()
    if cfg.load(PATH) != OK:
        return                                         # no file yet: keep defaults
    var volume: float = cfg.get_value("audio", "master_volume", 1.0)   # last arg = default
    var fullscreen: bool = cfg.get_value("video", "fullscreen", false)
```

`load()` returns an error code (`OK` is 0). Always check it, since the first launch has no file.

### 19.4. Save games with JSON

Build a plain `Dictionary` of what matters, then serialize it.

```gdscript
const SAVE_PATH := "user://save.json"

func save_game() -> void:
    var data := {
        "version": 1,
        "player": {
            "position": [global_position.x, global_position.y, global_position.z],
            "health": health,
        },
        "level": "res://scenes/level_2.tscn",
    }
    var file := FileAccess.open(SAVE_PATH, FileAccess.WRITE)
    if file == null:
        push_error("Save failed: %s" % error_string(FileAccess.get_open_error()))
        return
    file.store_string(JSON.stringify(data, "\t"))   # "\t" = pretty-print with tabs

func load_game() -> void:
    if not FileAccess.file_exists(SAVE_PATH):
        return
    var file := FileAccess.open(SAVE_PATH, FileAccess.READ)
    if file == null:
        push_error("Could not open save file")
        return
    var data = JSON.parse_string(file.get_as_text())   # returns null on bad JSON
    if data == null:
        push_error("Corrupt save file")
        return
    var p: Array = data["player"]["position"]
    global_position = Vector3(p[0], p[1], p[2])
    health = data["player"]["health"]
```

Points worth understanding:

- JSON has no Vector3, so store position as an array and rebuild it.
- **JSON numeric values may be parsed as integers or floats**, depending on their written form. Convert explicitly (for example, `int(value)`) when your game requires an integer.
- The `"version"` field lets future versions of the game migrate old saves instead of breaking them. Add it from day one.
- `FileAccess.open()` returns `null` on failure; `FileAccess.get_open_error()` tells you why.
- The file is closed automatically when the `FileAccess` variable goes out of scope.

### 19.5. The "persist" group pattern

Hard-coding one big save function doesn't scale. A common pattern: any node that has state to save joins a **group** (e.g. `"persist"`) and implements `save()` and `load_data()`. The save system just loops over the group.

```gdscript
# In any saveable node:
func _ready() -> void:
    add_to_group("persist")

func save() -> Dictionary:
    return { "path": get_path(), "health": health }

func load_data(d: Dictionary) -> void:
    health = d["health"]
```

```gdscript
# In the save manager:
func collect_save_data() -> Array:
    var all := []
    for node in get_tree().get_nodes_in_group("persist"):
        all.append(node.save())
    return all
```

This keeps each object responsible for its own data, which is the same "composition" thinking as the rest of Godot.

### 19.6. Custom Resources as save data

```gdscript
# save_data.gd
class_name SaveData
extends Resource

@export var health := 10
@export var position := Vector3.ZERO
@export var inventory: Array[String] = []
```

```gdscript
func save_and_reload() -> SaveData:
    var data := SaveData.new()
    data.health = 7
    ResourceSaver.save(data, "user://save.tres")        # .tres = text, .res = binary
    return ResourceLoader.load("user://save.tres") as SaveData
```

Pros: typed fields, no manual dictionary keys. **Security caveat:** resource files can refer to custom/script-backed resources, and loading serialized resources is not a safe way to accept untrusted input. Only load resource files you trust; for downloaded or shared saves, prefer a validated data format such as JSON.

### 19.7. Save design advice

- **Separate data from nodes.** Save plain values (numbers, strings, arrays), not references to nodes. Rebuild the nodes on load.
- **Write safely:** save to a temp file, then rename, so a crash mid-write can't destroy the only copy.
- **Multiple slots:** `user://save_1.json`, `save_2.json`. List them with `DirAccess.open("user://").get_files()`.
- **Don't save every frame.** Save on events: checkpoint, scene change, quit.
- **Autosave on quit** by handling `NOTIFICATION_WM_CLOSE_REQUEST` in `_notification`.
- **Web exports:** `user://` maps to the browser's IndexedDB, which can be cleared by the user.

### Part 2: Exporting your game

#### 19.8. Concepts

- An **export preset** is a saved configuration for one platform (Windows, Linux, macOS, Android, iOS, Web).
- **Export templates** are prebuilt engine binaries for each platform. The editor does not contain them; you download them once through **Editor → Manage Export Templates**, and the version must **match your editor version exactly**.
- The export produces your executable plus a **`.pck`** file (your packed project data), or embeds the PCK inside the executable.

#### 19.9. Steps for a first export

1. **Editor → Manage Export Templates → Download and Install.** (The templates must match the editor version.)
2. **Project → Export → Add…** and pick a platform (e.g. Windows Desktop).
3. Fix any red errors shown in the dialog (missing templates, missing icon, etc.).
4. Check the **Resources** tab: by default everything is exported. Use filters to exclude files such as documentation notes or source art.
5. Optionally enable **Embed PCK** for a single file.
6. Click **Export Project**, choose a folder **outside** `res://`, and run the result.

Tip: **Export Project** vs **Export PCK/ZIP**: the former builds the full game, the latter only the data pack.

#### 19.10. Platform notes

- **Windows:** straightforward. To set the exe icon and metadata you need `rcedit` configured; otherwise the default Godot icon appears. Unsigned executables may trigger SmartScreen warnings.
- **Linux:** export the binary and make sure it is marked executable.
- **macOS:** requires notarization/signing for distribution outside your own machine; this is the most involved platform.
- **Web (HTML5):** needs the files served over **HTTP(S)** (you can't just open the HTML file). Threading features need specific `Cross-Origin` headers; Godot 4.3+ offers a single-threaded mode to avoid that. itch.io handles hosting well.
- **Android:** needs the Android SDK, a JDK, and a keystore for signing. Set these in **Editor Settings → Export → Android**.

#### 19.11. Debug vs release

- **Debug exports** include debugging support and are bigger and slower. Use them while testing.
- **Release exports** are optimized. Untick *Export With Debug* in the dialog.
- Detect the mode in code: `OS.is_debug_build()`, or `OS.has_feature("editor")` to know if you're running inside the editor.
- **Feature tags** (`OS.has_feature("windows")`, `"web"`, `"mobile"`) let you branch behavior per platform.

#### 19.12. Project settings worth checking before exporting

- **Application → Config → Name and Icon.**
- **Application → Run → Main Scene** (an unset main scene means the exported game does nothing).
- **Display → Window:** base size, stretch mode, fullscreen defaults.
- **Rendering:** the renderer choice (Forward+, Mobile, Compatibility). Compatibility is the safest for web and old hardware.
- Version number: store it in a project setting such as `application/config/version` and show it in your UI.

#### 19.13. Automating and distributing

- **Command line:** `godot --headless --export-release "Windows Desktop" build/game.exe` exports without opening the editor, which suits **CI** (e.g. GitHub Actions with a Godot Docker image).
- Commit `export_presets.cfg` (it's text). **Do not commit** keystores, passwords or signing credentials; `export_credentials.cfg` is kept separate for that reason, and should be git-ignored.
- **Distribution:** itch.io (simplest, supports a `butler` CLI uploader), Steam (needs the GodotSteam plugin and Steamworks), Google Play and App Store.

#### 19.14. Pitfalls

1. **Saving to `res://`**, which works in the editor and fails in the exported game.
2. **Template version mismatch** with the editor version.
3. **Missing files in the export** because a resource is only loaded by a string path built at runtime. Godot can't detect those, so add them under the *Resources* filters (non-resource files need an include filter).
4. **Case-sensitive paths:** `Player.png` works on Windows and fails on Linux/Web if the code says `player.png`. Match the exact case.
5. **Opening the Web build via `file://`**, which won't work.
6. **No save version number**, which makes future migration painful.
7. **Trusting loaded `.tres` files** from outside sources.
8. **Forgetting to test an exported build**; things like paths and `user://` behave differently than in the editor.

### Related notes

- [Godot primer](010_foundations.md#2-primer) — resources, nodes, and project basics.
- [Resources](020_scripting-and-architecture.md#7-resources) — custom Resource authoring and reuse.
- [Project structure](010_foundations.md#3-project-structure) — project files and paths.
- [Tips](010_foundations.md#4-tips) — debugging and release workflow.

---

