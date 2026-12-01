# Godot UI (Control nodes)

Last reviewed: 2026-12-01

Companion to `godot-primer.md`. Covers how Godot builds interfaces: Control nodes, anchors, containers, themes, and wiring UI to gameplay.

## 1. The mental model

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

## 2. Common Control nodes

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

## 3. Layout: anchors, margins and containers

This is the part that confuses newcomers most. There are two ways to position controls.

### Anchors (manual layout)

An **anchor** pins a side of a control to a fraction of its parent's rectangle: `0.0` is the left/top edge, `1.0` is the right/bottom edge. A control anchored to the bottom-right stays in the bottom-right when the window resizes. The toolbar's **Anchor Preset** menu sets these for you (Top Left, Center, Full Rect, etc.). **Full Rect** makes a control fill its parent, which is what you want for a root UI node.

### Containers (automatic layout)

A **Container** takes control of its children's position and size. You don't place children by hand; the container does.

- **`HBoxContainer` / `VBoxContainer`:** lay children out in a row / column.
- **`GridContainer`:** a grid with a set number of `columns`.
- **`MarginContainer`:** adds padding around its child (set through theme constants).
- **`CenterContainer`:** centers its child.
- **`PanelContainer`:** a background panel that sizes to its child.
- **`ScrollContainer`:** makes content scrollable.
- **`HFlowContainer` / `VFlowContainer`:** wrap like text.
- **`SplitContainer`:** a draggable divider.

**Rule of thumb:** prefer containers. They adapt to different resolutions and text lengths (including translations) without manual math. Use raw anchors only for a few pinned elements.

### Size flags

Inside a container, a child's **Size Flags** tell the container what to do with it:

- **Fill:** stretch to fill the space allotted.
- **Expand:** ask for any leftover space in the container.
- **Shrink Center / End:** keep minimum size, aligned.

A common recipe: put a `Label` and a `Control` spacer in an `HBoxContainer`, and set the spacer to **Expand** to push things apart.

Controls also have a **Custom Minimum Size** that stops containers from squeezing them smaller.

## 4. Themes

A **`Theme`** is a resource that holds fonts, colors, spacing constants and **StyleBoxes** (the backgrounds/borders of controls). Assign a theme to a top-level control and every child inherits it, like a CSS cascade.

- **StyleBoxFlat:** a rounded, colored rectangle with borders and shadows, with no image needed.
- **StyleBoxTexture:** a 9-slice image (the corners stay fixed, the middle stretches).
- **Theme Type Variations:** named variants (e.g. a "DangerButton" based on Button).
- Set one project-wide theme in **Project Settings → GUI → Theme → Custom**.

Per-control overrides exist in the Inspector under *Theme Overrides*, handy for one-offs, but a shared theme keeps the game consistent.

## 5. Signals: connecting UI to code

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

## 6. Connecting a HUD to gameplay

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

## 7. Focus, keyboard and gamepad navigation

Controls can have **focus**: the one control that receives keyboard/gamepad input. The built-in actions `ui_up`, `ui_down`, `ui_accept`, `ui_cancel` drive navigation between focusable controls. For gamepad support:

- Call `grab_focus()` on the first button when a menu opens, or nothing is selected.
- Set **Focus Neighbors** in the Inspector if the automatic order is wrong.
- Style the focus state in the theme so players can see the selection.

## 8. Mouse input and mouse filter

Each Control has a **Mouse Filter**:

- **Stop:** consumes mouse events (default for buttons).
- **Pass:** handles the event but also lets it continue to controls beneath.
- **Ignore:** this control does not receive mouse input; the event can pass through it to controls underneath.

A full-screen decorative `Control` set to *Stop* will **block clicks to everything under it**. Set decorative elements to **Ignore**. This is the cause of the classic "my button doesn't respond" bug.

In gameplay code, use `_unhandled_input` so clicks on UI don't also trigger game actions.

## 9. Pausing and menus

`get_tree().paused = true` freezes nodes whose **Process Mode** is *Inherit/Pausable*. Set your pause menu's **Process Mode to *When Paused*** (or *Always*) so it still works while the game is frozen.

Set the node running this handler (or an ancestor) to **Process Mode: Always** if it must receive the key while paused; set the pause menu to **When Paused** so its controls remain interactive.

```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("pause"):
        get_tree().paused = not get_tree().paused
        $PauseMenu.visible = get_tree().paused
```

## 10. Scaling to different screen sizes

In **Project Settings → Display → Window → Stretch**:

- **Mode `disabled`:** no scaling; UI is pixel-exact.
- **Mode `canvas_items`:** scales 2D/UI to fit the window. Best for most 2D and UI-heavy games.
- **Mode `viewport`:** renders at the base resolution and upscales the image. Best for pixel art.
- **Aspect:** `keep`, `expand` etc. decide what happens with different aspect ratios. `expand` plus anchors/containers lets the UI adapt to ultrawide screens.

Set a sensible **base window size** (e.g. 1920x1080) and build the UI at that size.

## 11. World-space and in-3D UI

- **Floating health bars over enemies:** use a `Sprite3D` or `Label3D`, or put Controls in a `SubViewport` and show it on a `Sprite3D`/`MeshInstance3D`.
- **Project a 3D position to screen:** `camera.unproject_position(world_pos)` gives the 2D screen point, handy for placing a marker over an object. Check `camera.is_position_behind(world_pos)` first.

## 12. Pitfalls

1. **Moving a container's child by hand.** The container resets it on the next layout pass. Change the container, margins or flags instead.
2. **Mouse Filter *Stop* on decorative nodes** blocking buttons.
3. **No focus on menu open**, so gamepad users can't navigate.
4. **Pause menu paused along with the game** because Process Mode wasn't changed.
5. **Hard-coded pixel positions** that break on other resolutions.
6. **HUD referencing the player by a long path** (`get_node("../../Player")`) that snaps when the tree changes. Use signals or exports.
7. **Drawing UI directly under the game world** instead of a CanvasLayer, so it moves with the camera.
8. **Updating text every frame** in `_process` when a signal on change would do.

## Related notes

- [Godot primer](godot-primer.md) — node and scene fundamentals.
- [Scripting deep dive](godot-scripting-deep-dive.md) — signals and event buses.
- [Game flow](godot-gameflow.md) — scene transitions and menus.
- [Animation](godot-animation.md) — animating controls and UI feedback.
