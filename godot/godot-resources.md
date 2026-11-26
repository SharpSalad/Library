# Godot Resources and Essential Plugins

A curated list of high-quality material every Godot developer should know. Links are given from memory and should be checked before relying on them, as URLs change.

## Official documentation (start here)
- **Godot Docs (stable)**: https://docs.godotengine.org/en/stable/ - the reference. Use the search bar and the "Tutorials" section.
- **Godot Class Reference**: part of the docs. Open any class (e.g. `CharacterBody3D`) to see its properties, methods and signals.
- **Godot Demo Projects**: https://github.com/godotengine/godot-demo-projects - working examples of most features, organized by topic. Reading them is one of the fastest ways to learn idiomatic patterns.
- **Godot Style Guide**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html - official naming and formatting conventions for GDScript. Following it makes your code readable to other Godot devs.
- **GDScript Reference**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/index.html - language rules, typing, signals and annotations.

## Blog posts and articles
- **Godot Engine blog**: https://godotengine.org/news/ - release notes and major feature explanations. Read the notes of each release you upgrade to, because APIs change between versions.
- **GDQuest**: https://www.gdquest.com/ - high-quality free and paid tutorials on GDScript, shaders and game design. Their GDScript and shader material is among the most cited.
- **KidsCanCode (Godot tutorials)**: https://kidscancode.org/godot_recipes/ - recipe-style articles, very practical, organized by topic.

## Videos and courses
- **Brackeys (archived)**: many older tutorials are still useful for fundamentals, but they target outdated versions, so verify APIs.
- **GDQuest YouTube channel**: short, focused videos on specific techniques.

## Community
- **Godot Forum**: https://forum.godotengine.org/ - official Q&A.
- **Godot Discord and Reddit (r/godot)**: fast help, but search before asking.

## Essential plugins and addons
Addons are installed through `AssetLib` in the editor or copied into `res://addons/`. Check that each supports your Godot version and Apple Silicon.

- **Godot Git Plugin**: version control inside the editor. Useful if you are not comfortable with the command line yet. Check your Git setup before relying on it.
- **GUT (Godot Unit Test)**: a testing framework so you can verify gameplay code automatically.
- **Terrain3D**: 3D terrain system with sculpting and texturing (see the terrain guide).
- **Dialogic**: dialogue and visual novel system, useful for story-heavy games.
- **Beehave**: behavior tree implementation for AI (see the AI guide).
- **LimboAI**: behavior trees and hierarchical state machines for AI.
- **Phantom Camera**: camera management with follow, blend and framing presets (see the camera guide).

Note: this list is a starting point rather than an exhaustive ranking. Before adopting any addon, check its last update date, its issue tracker and whether it targets your Godot version.
