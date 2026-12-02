# Resources and Links

A curated reference for Godot documentation, communities, plugins, project templates, and prototype assets. Check current compatibility and licensing upstream before adopting them.

A curated list of documentation, communities, plugins, templates, and prototype assets. Companion to [project structure](010_foundations.md#3-project-structure), [terrain](050_rendering-and-world.md#1-terrain), and [gameflow](020_scripting-and-architecture.md#2-gameflow).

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
| Terrain3D | https://github.com/TokisanGames/Terrain3D | C++ GDExtension | MIT | Asset Library v1.1.0 listing: Godot 4.5–4.8+, Windows/Linux/macOS/mobile; verify platform/rendering notes (see [terrain guide](050_rendering-and-world.md#1-terrain)). |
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
