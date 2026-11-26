# Godot Resources and Essential Plugins

A curated list of high-quality material every Godot developer should know.

**Verification status:** Repository links were checked on GitHub on 2026-11-26. Website links (docs, blogs, forums, Discord, Reddit) were NOT checked, because the tools used could only reach GitHub. Check them in a browser before relying on them.

## Official documentation (start here)
- **Godot Docs (stable)**: https://docs.godotengine.org/en/stable/ - the reference. Use the search bar and the "Tutorials" section.
- **Godot Class Reference**: part of the docs. Open any class (e.g. `CharacterBody3D`) to see its properties, methods and signals.
- **Godot Demo Projects**: https://github.com/godotengine/godot-demo-projects - verified official repo. Working examples of most features. Default branch is `master`.
- **Godot Style Guide**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html - official naming and formatting conventions for GDScript.
- **GDScript Reference**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/index.html - language rules, typing, signals and annotations.

## Blog posts and articles
- **Godot Engine blog**: https://godotengine.org/news/ - release notes. Read the notes of each release you upgrade to, because APIs change between versions.
- **GDQuest**: https://www.gdquest.com/ - high-quality tutorials on GDScript, shaders and game design.
- **KidsCanCode (Godot tutorials)**: https://kidscancode.org/godot_recipes/ - recipe-style, practical articles.

## Videos and courses
- **Brackeys**: archived. Useful for fundamentals, but targets outdated versions, so verify APIs.
- **GDQuest YouTube channel**: short, focused videos on specific techniques.

## Community
- **Godot Forum**: https://forum.godotengine.org/ - official Q&A.
- **Godot Discord and Reddit (r/godot)**: fast help, but search before asking.

## Essential plugins and addons
Install through `AssetLib` in the editor or copy into `res://addons/`. Check each one supports your Godot version and Apple Silicon.

- **Godot Git Plugin** (`godotengine/godot-git-plugin`, verified, official): version control inside the editor. **Requires a compiled build (C++ GDExtension)**, so it is not always a simple AssetLib install. It has many open issues; check its status before relying on it.
- **GUT** (unit tests): the real repo is `bitwes/Gut` (from memory, NOT verified on GitHub).
- **Terrain3D** (`TokisanGames/Terrain3D`, verified, active, Godot 4): 3D terrain with sculpting and texturing. See the terrain guide.
- **Dialogic** (`dialogic-godot/dialogic`, verified, active, Godot 4): dialogue and visual novel system.
- **Beehave** (behavior trees): the real repo is `bitbrain/beehave` (from memory, NOT verified on GitHub).
- **LimboAI** (behavior trees and state machines): the real repo is `limbonaut/limboai` (from memory, NOT verified on GitHub).
- **Phantom Camera** (camera management): the real repo is `ramokz/phantom-camera` (from memory, NOT verified on GitHub). See the camera guide.

Before adopting any addon, check its last update date, its issue tracker and whether it targets your Godot version.
