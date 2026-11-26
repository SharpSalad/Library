# Godot Resources and Essential Plugins

A curated list of high-quality material every Godot developer should know.

> **Last checked: 26 Nov 2026.** All links below were opened and confirmed working on that date, except the Brackeys status (not checked). At that date Godot was on 4.7.x stable, with 4.8 in beta. URLs and addon compatibility change, so re-check before relying on them.

## Official documentation (start here)
- **Godot Docs (stable)**: https://docs.godotengine.org/en/stable/ - the reference. Use the search bar and the "Tutorials" section.
- **Godot Class Reference**: part of the docs. Open any class (e.g. `CharacterBody3D`) to see its properties, methods and signals.
- **Godot Demo Projects**: https://github.com/godotengine/godot-demo-projects - working examples of most features, organized by topic. Reading them is one of the fastest ways to learn idiomatic patterns.
- **GDScript Style Guide**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html - official naming and formatting conventions. Following it makes your code readable to other Godot devs.
- **GDScript Reference**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/index.html - language rules, static typing, exported properties, signals, annotations and documentation comments.

## Blog posts and articles
- **Godot Engine blog**: https://godotengine.org/blog/ (the older `/news/` address still works) - release notes and feature explanations. Read the notes of each release you upgrade to, because APIs change between versions.
- **GDQuest**: https://www.gdquest.com/ - free and paid tutorials on GDScript, shaders and game design. Includes the free in-browser course "Learn GDScript From Zero" and a GDScript formatter (a tool that rewrites code to a consistent style automatically).
- **KidsCanCode Godot Recipes (4.x)**: https://kidscancode.org/godot_recipes/4.x/ - recipe-style practical articles organized by topic. Use the `/4.x/` URL; the root page is just a redirect notice.

## Videos and courses
- **Brackeys**: many older tutorials are still useful for fundamentals, but they target outdated versions, so verify APIs. (Channel status not re-checked.)
- **GDQuest YouTube channel**: short, focused videos on specific techniques.

## Community
- **Godot Forum**: https://forum.godotengine.org/ - official Q&A, active.
- **Godot Discord**: https://discord.gg/godotengine - official server, fast help.
- **Reddit**: https://www.reddit.com/r/godot/ - official subreddit. Search before asking.

## Essential plugins and addons
Addons go in `res://addons/`, installed through `AssetLib` in the editor or copied manually. Two kinds exist, and the difference matters:
- **GDScript addons** are plain scripts: copy them in and they run on any platform, but can break if the engine API changes.
- **C++ / GDExtension addons** are compiled binaries: they must be built for your Godot version and your OS/CPU (e.g. Apple Silicon on macOS, x86_64 on Windows). On an unsupported version they will not load at all.

| Addon | Repo | Type | License | Compatibility (as of 26 Nov 2026) |
|---|---|---|---|---|
| Godot Git Plugin | https://github.com/godotengine/godot-git-plugin | C++ GDExtension | MIT | Official. Needs a compiled release matching your platform. Version control inside the editor. |
| GUT (Godot Unit Test) | https://github.com/bitwes/Gut | GDScript | MIT | GUT 9.x for Godot 4. Match the GUT version to your Godot minor version (e.g. 9.7.1 for 4.7). |
| Terrain3D | https://github.com/TokisanGames/Terrain3D | C++ GDExtension | MIT | Godot 4. 3D terrain sculpting and texturing (see the terrain guide). |
| Dialogic | https://github.com/dialogic-godot/dialogic | GDScript | MIT | Godot 4. Dialogue and visual novel system. |
| Beehave | https://github.com/bitbrain/beehave | GDScript | MIT | Use 2.10+ for Godot 4.5+. Behavior trees for AI (see the AI guide). |
| LimboAI | https://github.com/limbonaut/limboai | C++ (module or GDExtension) | MIT | Listed support up to Godot 4.6 - check before upgrading. Behavior trees + hierarchical state machines. |
| Phantom Camera | https://github.com/ramokz/phantom-camera | GDScript | MIT | Godot 4.4+, 2D and 3D. Follow/blend/framing presets, inspired by Unity's Cinemachine (see the camera guide). |

Note: this list is a starting point, not a ranking. Before adopting an addon, check its last update date, its issue tracker and whether it targets your Godot version.
