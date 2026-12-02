# UI and Audio

**Index:** [Table of Contents](000_table-of-contents.md) · [Foundations](010_foundations.md) · [Scripting and Architecture](020_scripting-and-architecture.md) · [Gameplay and AI](030_gameplay-and-ai.md) · [Animation](040_animation.md) · [Rendering and World](050_rendering-and-world.md) · [Data and Delivery](070_data-and-delivery.md)

<a id="17-ui"></a>
## 17. UI

Companion to the primer section. Covers how Godot builds interfaces: Control nodes, anchors, containers, themes, and wiring UI to gameplay.

### 17.1. The mental model

UI in Godot is just nodes again, but from a different family: everything inherits from **`Control`** (the 2D UI base class, itself a `CanvasItem`). Controls have a **rectangle** (position + size), not just a point, and they participate in a **layout system**.

Unreal equivalent: UMG widgets. The big difference is that a Godot UI element is a normal node you can instance, script, animate and signal like any other. A "widget blueprint" is simply a scene.

UI usually lives under a **`CanvasLayer`** node. A CanvasLayer draws on its own layer on top of (or behind) the game world and is **not affected by the world camera**, so your HUD stays fixed on screen while the camera moves. Its `layer` number sets draw order.

```
Level
├── World (Node3D)
└── HUD (CanvasLayer)
    └── MarginContainer
        └── HBoxContainer
            ├── TextureRect (heart icon)
            └── Label (health)
```

### 17.2. Common Control nodes

| Node | Purpose |
|---|---|
| `Label` | Display text |
| `Button` / `CheckBox` / `OptionButton` | Clickable controls |
| `TextureRect` | Show an image (stretches to its rect) |
| `TextureProgressBar` / `ProgressBar` | Health bars, loading bars |
| `LineEdit` / `TextEdit` | Text input |
| `Panel` / `PanelContainer` | Background box |
| `RichTextLabel` | Text with BBCode (colors, bold, images, effects) |
| `ItemList` / `Tree` | Lists and hierarchies |
| `TabContainer` | Tabs |

### 17.3. Layout: anchors, margins and containers

This is the part that confuses newcomers most. There are two ways to position controls.

#### Anchors (manual layout)

An **anchor** pins a side of a control to a fraction of its parent's rectangle: `0.0` is the left/top edge, `1.0` is the right/bottom edge. A control anchored to the bottom-right stays in the bottom-right when the window resizes. The toolbar's **Anchor Preset** menu sets these for you (Top Left, Center, Full Rect, etc.). **Full Rect** makes a control fill its parent, which is what you want for a root UI node.

#### Containers (automatic layout)

A **Container** controls its children's positions and sizes. You do not place those children by hand; the container arranges them.

- **`HBoxContainer` / `VBoxContainer`:** lay children out in a row / column.
- **`GridContainer`:** a grid with a set number of `columns`.
- **`MarginContainer`:** adds padding around its child (set through theme constants).
- **`CenterContainer`:** centers its child.
- **`PanelContainer`:** a background panel that sizes to its child.
- **`ScrollContainer`:** makes content scrollable.
- **`HFlowContainer` / `VFlowContainer`:** wrap like text.
- **`SplitContainer`:** a draggable divider.

**Rule of thumb:** prefer containers. They adapt to different resolutions and text lengths (including translations) without manual math. Use raw anchors only for a few pinned elements.

#### Size flags

Inside a container, a child's **Size Flags** tell the container what to do with it:

- **Fill:** stretch to fill the space allotted.
- **Expand:** ask for any leftover space in the container.
- **Shrink Center / End:** keep minimum size, aligned.

A common recipe: put a `Label` and a `Control` spacer in an `HBoxContainer`, and set the spacer to **Expand** to push things apart.

Controls also have a **Custom Minimum Size** that stops containers from squeezing them smaller.

### 17.4. Themes

A **`Theme`** is a resource that holds fonts, colors, spacing constants and **StyleBoxes** (the backgrounds/borders of controls). Assign a theme to a top-level control and every child inherits it, like a CSS cascade.

- **StyleBoxFlat:** a rounded, colored rectangle with borders and shadows, with no image needed.
- **StyleBoxTexture:** a 9-slice image (the corners stay fixed, the middle stretches).
- **Theme Type Variations:** named variants (e.g. a "DangerButton" based on Button).
- Set one project-wide theme in **Project Settings → GUI → Theme → Custom**.

Per-control overrides exist in the Inspector under *Theme Overrides*, handy for one-offs, but a shared theme keeps the game consistent.

### 17.5. Signals: connecting UI to code

Controls communicate through signals.

```gdscript
extends Control

@onready var start_button: Button = %StartButton   # %Name = unique node name

func _ready() -> void:
    start_button.pressed.connect(_on_start_pressed)

func _on_start_pressed() -> void:
    get_tree().change_scene_to_file("res://scenes/level.tscn")
```

`get_tree().change_scene_to_file()` frees the current scene and loads another. `%StartButton` works if you right-click the node and choose **Access as Unique Name**; it survives reorganizing the tree.

Useful signals: `Button.pressed`, `Button.toggled(pressed)`, `LineEdit.text_submitted(text)`, `Range.value_changed(value)` (sliders), `Control.gui_input(event)`, `mouse_entered` / `mouse_exited`.

### 17.6. Connecting a HUD to gameplay

The HUD should **listen**, not be reached into. The player emits a signal; the HUD updates. The player never knows the HUD exists.

```gdscript
# player.gd
signal health_changed(current: int, maximum: int)

@export var max_health := 10
var health := 10:
    set(value):
        health = clampi(value, 0, max_health)
        health_changed.emit(health, max_health)
```

The `set(value):` block is a **setter**: code that runs automatically whenever `health` is assigned, so you can't forget to emit the signal.

```gdscript
# hud.gd
extends CanvasLayer

@export var player: Node            # assigned in the Inspector
@onready var bar: ProgressBar = %HealthBar

func _ready() -> void:
    player.health_changed.connect(_on_health_changed)

func _on_health_changed(current: int, maximum: int) -> void:
    bar.max_value = maximum
    bar.value = current
```

If HUD and player live in different scenes, route through an **event bus autoload** (see the scripting deep-dive) instead of an exported reference.

### 17.7. Focus, keyboard and gamepad navigation

Controls can have **focus**: the one control that receives keyboard/gamepad input. The built-in actions `ui_up`, `ui_down`, `ui_accept`, `ui_cancel` drive navigation between focusable controls. For gamepad support:

- Call `grab_focus()` on the first button when a menu opens, or nothing is selected.
- Set **Focus Neighbors** in the Inspector if the automatic order is wrong.
- Style the focus state in the theme so players can see the selection.

### 17.8. Mouse input and mouse filter

Each Control has a **Mouse Filter**:

- **Stop:** consumes mouse events (default for buttons).
- **Pass:** handles the event but also lets it continue to controls beneath.
- **Ignore:** this control does not receive mouse input; the event can pass through it to controls underneath.

A full-screen decorative `Control` set to *Stop* will **block clicks to everything under it**. Set decorative elements to **Ignore**. This is the cause of the classic "my button doesn't respond" bug.

In gameplay code, use `_unhandled_input` so clicks on UI don't also trigger game actions.

### 17.9. Pausing and menus

`get_tree().paused = true` freezes nodes whose **Process Mode** is *Inherit/Pausable*. Set your pause menu's **Process Mode to *When Paused*** (or *Always*) so it still works while the game is frozen.

Set the node running this handler (or an ancestor) to **Process Mode: Always** if it must receive the pause key while paused; set the pause menu to **When Paused** so its controls remain interactive.

```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("pause"):
        get_tree().paused = not get_tree().paused
        $PauseMenu.visible = get_tree().paused
```

### 17.10. Scaling to different screen sizes

In **Project Settings → Display → Window → Stretch**:

- **Mode `disabled`:** no scaling; UI is pixel-exact.
- **Mode `canvas_items`:** scales 2D/UI to fit the window. Best for most 2D and UI-heavy games.
- **Mode `viewport`:** renders at the base resolution and upscales the image. Best for pixel art.
- **Aspect:** `keep`, `expand` etc. decide what happens with different aspect ratios. `expand` plus anchors/containers lets the UI adapt to ultrawide screens.

Set a sensible **base window size** (e.g. 1920x1080) and build the UI at that size.

### 17.11. World-space and in-3D UI

- **Floating health bars over enemies:** use a `Sprite3D` or `Label3D`, or put Controls in a `SubViewport` and show it on a `Sprite3D`/`MeshInstance3D`.
- **Project a 3D position to screen:** `camera.unproject_position(world_pos)` gives the 2D screen point, handy for placing a marker over an object. Check `camera.is_position_behind(world_pos)` first.

### 17.12. Pitfalls

1. **Moving a container's child by hand.** The container resets it on the next layout pass. Change the container, margins or flags instead.
2. **Mouse Filter *Stop* on decorative nodes** blocking buttons.
3. **No focus on menu open**, so gamepad users can't navigate.
4. **Pause menu paused along with the game** because Process Mode wasn't changed.
5. **Hard-coded pixel positions** that break on other resolutions.
6. **HUD referencing the player by a long path** (`get_node("../../Player")`) that snaps when the tree changes. Use signals or exports.
7. **Drawing UI directly under the game world** instead of a CanvasLayer, so it moves with the camera.
8. **Updating text every frame** in `_process` when a signal on change would do.

### Related notes

- [Godot primer](010_foundations.md#2-primer) — node and scene fundamentals.
- [Scripting deep dive](020_scripting-and-architecture.md#8-scripting-deep-dive) — signals and event buses.
- [Game flow](020_scripting-and-architecture.md#6-gameflow) — scene transitions and menus.
- [Animation](040_animation.md#13-animation) — animating controls and UI feedback.

---

<a id="18-audio"></a>
## 18. Audio

Companion to the primer section. Covers playing sounds, music, the mixing system and common patterns. Unreal equivalents: Sound Cue/MetaSounds, Sound Class/Submix, Attenuation. Shortcuts are macOS first, then Windows/Linux.

**Default shortcuts:** macOS first: **Cmd+R** runs the current scene; Windows/Linux: **F6**. To run the project, use **Cmd+B** on macOS or **F5** on Windows/Linux. These are Godot 4.x editor defaults; check Editor > Editor Settings > Shortcuts if customized. See [Godot’s default key mapping](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [running the current scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html).

Related notes: [coroutines and tweening](020_scripting-and-architecture.md#5-coroutines-and-tweening), [animation-synced sound](040_animation.md#13-animation), and [saving settings](070_data-and-delivery.md#19-saving-and-exporting).

---

### 18.1. The three layers

1. **Audio files** (`AudioStream` resources): the sound data.
2. **Players** (nodes): play a stream.
3. **Buses** (mixer): where sound is routed, with volume and effects.

---

### 18.2. Importing audio

| Format | Use |
|---|---|
| **WAV** | Short sound effects: uncompressed, instant playback, big files |
| **OGG Vorbis** | Music and long sounds: compressed, streamed |
| **MP3** | Supported, but OGG is preferred (looping is cleaner) |

Select a file in the FileSystem dock, open the **Import** tab to set **Loop** (for music/ambience) and press **Reimport**. Without Loop checked, `play()` plays once.

Keep SFX in `res://audio/sfx/` and music in `res://audio/music/` (see the project structure section).

---

### 18.3. The player nodes

| Node | Behavior |
|---|---|
| `AudioStreamPlayer` | Plays the same everywhere: music, UI sounds, global ambience |
| `AudioStreamPlayer2D` | Positional in 2D: louder when closer, panned left/right |
| `AudioStreamPlayer3D` | Positional in 3D, with distance falloff and optional Doppler |

Key properties:
- **Stream:** the audio file.
- **Volume dB:** decibels, a logarithmic scale. 0 dB is original volume, -6 dB is about half, -80 dB is silent. Never multiply linear volume by hand: use `linear_to_db()` / `db_to_linear()`.
- **Pitch Scale:** 1.0 normal, 2.0 an octave up and twice as fast.
- **Autoplay:** plays when the scene loads.
- **Bus:** which mixer bus it outputs to.
- **Max Polyphony:** how many overlapping plays of the same player are allowed.

```gdscript
@onready var sfx: AudioStreamPlayer = $Jump

func jump() -> void:
	sfx.play()
```

**Polyphony** is the number of simultaneous voices allowed from one player. With **Max Polyphony** at 1 (the usual default), calling `play()` while that player is already playing restarts its stream instead of layering another sound. Raise the limit for rapid footsteps or gunfire that should overlap; use a separate one-shot player when each sound needs independent position, pitch, or lifetime.

---

### 18.4. Positional audio (2D/3D)

`AudioStreamPlayer3D` simulates distance:

- **Unit Size / Max Distance:** how quickly it fades and where it cuts off.
- **Attenuation Model:** how volume falls with distance (inverse, inverse-square, logarithmic, disabled).
- **Panning:** left/right placement is based on the position relative to the active **`AudioListener3D`**. By default the listener is the current `Camera3D`. For a tilted top-down game, the camera is far from the action, so sounds may feel faint or poorly panned. Add an `AudioListener3D` on or near the player and call `make_current()` so distance is measured from the character.

---

### 18.5. Buses: the mixer

Open the **Audio** panel at the bottom of the editor (Audio tab). By default there is one bus, **Master**.

Create buses such as **Music**, **SFX**, **UI**, **Ambience**, all sending to Master. Then:

- Set each player's **Bus** property.
- Players' volumes are set individually; the bus volume scales everything on it. This is how a settings menu has "Music" and "SFX" sliders.
- Add **effects** on a bus: Reverb, Low-pass filter (muffled sound underwater), Compressor, Limiter, EQ, Delay.
- Buses can **Mute**, **Solo** and **Bypass effects** for testing.

The bus layout is saved as `default_bus_layout.tres` in your project root.

#### Controlling a bus from code (volume sliders)

```gdscript
func set_bus_volume(bus_name: String, linear: float) -> void:
	var idx := AudioServer.get_bus_index(bus_name)
	AudioServer.set_bus_volume_db(idx, linear_to_db(linear))
	AudioServer.set_bus_mute(idx, linear <= 0.001)
```
Use a slider from 0.0 to 1.0 and convert. `linear_to_db(0)` is negative infinity, which is why the mute line exists.

---

### 18.6. A simple audio manager (autoload)

Playing a sound from a node that gets freed cuts the sound off (an enemy that dies mid-sound). An autoload spawns throwaway players:

```gdscript
# autoload/audio.gd
extends Node

func play_sfx(stream: AudioStream, bus := "SFX", volume_db := 0.0, pitch := 1.0) -> void:
	var p := AudioStreamPlayer.new()
	p.stream = stream
	p.bus = bus
	p.volume_db = volume_db
	p.pitch_scale = pitch
	add_child(p)
	p.finished.connect(p.queue_free)   # clean up when done
	p.play()

func play_sfx_at(stream: AudioStream, pos: Vector3) -> void:
	var p := AudioStreamPlayer3D.new()
	p.stream = stream
	p.bus = "SFX"
	get_tree().current_scene.add_child(p)
	p.global_position = pos
	p.finished.connect(p.queue_free)
	p.play()
```
Register it in Project Settings -> Globals (Autoload) as `Audio`. (See the gameflow section.)

---

### 18.7. Making repeated sounds less repetitive

The same sample over and over sounds fake. Use **`AudioStreamRandomizer`** (a resource): add several streams, set random pitch and volume ranges, assign it as a player's Stream. Each `play()` picks a variation. Or do it in code:

```gdscript
func randomize_pitch(player: AudioStreamPlayer) -> void:
	player.pitch_scale = randf_range(0.92, 1.08)
```

---

### 18.8. Music

- Use an `AudioStreamPlayer` on the **Music** bus with a looping OGG.
- **Crossfade** between tracks with a Tween (see the coroutines and tweening section): fade the old player's `volume_db` to -80 while fading the new one up.
- **Keep music alive across scenes:** put the player in an autoload or in a persistent Main scene, otherwise it restarts or stops when the scene changes.
- **Adaptive music:** `AudioStreamInteractive` (Godot 4.3+) supports clips and transitions between them; `AudioStreamSynchronized` layers stems in sync. Check your version's docs.

```gdscript
var _current: AudioStreamPlayer  # Keep the active track reference on this persistent music manager.

func crossfade_to(new_stream: AudioStream, time := 1.0) -> void:
	var old := _current  # Snapshot the outgoing track before changing the active reference.
	var fade_in := AudioStreamPlayer.new()
	fade_in.stream = new_stream
	fade_in.volume_db = -80.0
	fade_in.bus = "Music"
	add_child(fade_in)
	fade_in.play()
	var t := create_tween().set_parallel(true)
	t.tween_property(fade_in, "volume_db", 0.0, time)
	if is_instance_valid(old):
		t.tween_property(old, "volume_db", -80.0, time)
	await t.finished
	if is_instance_valid(old):
		old.queue_free()
	_current = fade_in
```
Initialize `_current` to the player already playing the current track (or handle it as `null` on the first call). The snapshot prevents the completion step from freeing the wrong track if `_current` is reassigned. For a production manager, also serialize or cancel overlapping crossfade requests so two fades do not compete. This code assumes the manager outlives both players.

---

### 18.9. Syncing sound to animation

- Add an **audio track** or **Call Method track** in `AnimationPlayer` so footsteps trigger on the exact frame the foot lands (see the animation section).
- Or emit a signal from an animation call and play the sound in a script.

---

### 18.10. Procedural and generated audio

`AudioStreamGenerator` + `AudioStreamGeneratorPlayback` let you push audio samples from code (synth tones, procedural effects). Advanced and rarely needed at first. `AudioEffectSpectrumAnalyzer` on a bus lets visuals react to music.

---

### 18.11. Platform notes

- **Web export:** browsers block audio until the user interacts (click/key). Show a "Click to start" screen.
- **macOS:** if no sound plays, check the system output device and that the project's audio driver isn't set to Dummy (Project Settings -> Audio -> Driver).
- **Latency:** the output latency setting trades crackling against delay; defaults are fine for most games.

---

### 18.12. Common mistakes

1. **Forgetting Loop in Import** and music stops.
2. **Sound cut off** when the emitter is freed. Use a spawned one-shot player or autoload.
3. **Linear volume math on dB.** Use `linear_to_db`.
4. **Everything on Master**, so settings sliders cannot separate music and SFX.
5. **Overlap not allowed** (Max Polyphony 1), so rapid sounds restart.
6. **3D audio inaudible** because the listener (camera) is far away. Use an `AudioListener3D` near the player.
7. **Using WAV for long music** (huge files) or OGG for tiny frequent SFX (slight decode cost). Follow the table in subsection 18.2.
8. **Clipping.** Add a Limiter on Master.
9. **Web audio silent** until a click.

---

### 18.13. Suggested setup

- Buses: Master -> Music, SFX, UI, Ambience.
- Limiter on Master, Reverb on SFX as needed.
- An `Audio` autoload with `play_sfx()` and a music crossfade.
- Volume sliders in the settings menu wired to bus volumes and saved (see the saving and exporting section).

---

