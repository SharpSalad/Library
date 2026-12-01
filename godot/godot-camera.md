# Godot Cameras (with a tilted top-down focus)

Last reviewed: 2026-12-01

## Related notes

- [Godot primer](godot-primer.md) — 2D vs. 3D and coordinate conventions.
- [Godot animation](godot-animation.md) — AnimationPlayer and Tween camera effects.
- [Godot procedural animation](godot-procedural-animation.md) — procedural motion and effects.

## 1. Camera basics

A camera is a node: `Camera2D` or `Camera3D`. The game renders what the **current** camera sees. Only one camera per viewport is current at a time; call `make_current()` to switch to another camera (or enable the desired `Camera2D`).

Since a camera is a node, **parenting decides how it follows**:

- Child of the player: moves and rotates rigidly with it.
- Sibling: independent, and you control it with code.

Unreal equivalent: CameraComponent plus a SpringArm, but with no PlayerCameraManager. You compose behavior yourself.

## 2. Camera3D properties

- **Projection:**
  - *Perspective:* things shrink with distance. Controlled by `fov` (field of view, vertical by default).
  - *Orthogonal:* no perspective; parallel lines stay parallel. Controlled by `size`. Common for isometric and strategy looks.
  - *Frustum:* off-center perspective, for special effects.
- **Near / Far:** clipping distances. Anything closer than near or farther than far is not drawn. Keep near as large as you can (e.g. 0.1 not 0.001) to avoid depth precision artifacts (z-fighting).
- **Cull Mask:** which visual layers this camera renders (useful for minimaps).
- **Environment / Attributes:** per-camera environment overrides and depth of field.

## 3. Building the tilted top-down camera

A tilted view is a camera pitched downward, placed behind and above the player. The cleanest structure uses a pivot node:

```
Level
├── Player (CharacterBody3D)
└── CameraRig (Node3D)         <- camera_rig.gd, follows the player
    └── Camera3D               <- offset and tilted
```

**Why a rig?** The `CameraRig` handles *where the camera is* (following the target). The `Camera3D` child handles *how it is oriented* (the fixed tilt and distance). You can then rotate the rig to orbit, or shake the camera child, without disturbing the follow logic.

Setup of the `Camera3D` child:

- Position, e.g. `(0, 8, 6)` (up and back).
- Rotation X around `-50°` (look down). The steeper the angle, the more top-down it feels.
- Perspective with a modest `fov` (~40-50) feels flatter and more "strategic"; or switch to Orthogonal for a classic isometric look.

Remember Godot's forward is **-Z**, so a camera "behind" the player is at positive Z.

### Follow script

```gdscript
extends Node3D

@export var target: Node3D            # drag the Player here
@export var follow_speed := 6.0

func _process(delta: float) -> void:
    if target == null:
        return
    # Smoothly move toward the target instead of snapping.
    global_position = global_position.lerp(target.global_position, 1.0 - exp(-follow_speed * delta))
```

Explanation of the smoothing line: `lerp(a, b, t)` moves a fraction `t` of the way from `a` to `b`. A fixed `t` makes the result depend on framerate. `1.0 - exp(-speed * delta)` is the **framerate-independent** form: it behaves identically at 30 or 144 FPS.

**Jitter warning:** if the player moves in `_physics_process` (fixed tick) and the camera follows in `_process` (every frame), the two rates differ and the player can appear to stutter. Fixes:

- Enable **Physics Interpolation** in Project Settings (Godot 4.3+), which smooths rendering between physics ticks.
- Or move the camera in `_physics_process` too.

### Making movement camera-relative

With a tilted camera that can rotate, "up" input should mean "away from the camera", not world -Z. Rotate the input by the camera's yaw:

```gdscript
func _physics_process(_delta: float) -> void:
    var input := Input.get_vector("move_left", "move_right", "move_up", "move_down")
    var yaw := $"../CameraRig".global_rotation.y
    var dir := Vector3(input.x, 0.0, input.y).rotated(Vector3.UP, yaw)
    velocity.x = dir.x * speed
    velocity.z = dir.z * speed
```

`rotated(axis, angle)` spins a vector around an axis. Using `Vector3.UP` (the Y axis) rotates the input on the ground plane only.

## 4. Camera2D

In 2D, add a `Camera2D` as a child of the player and it follows automatically. Key properties:

- **Zoom:** `Vector2(2, 2)` is 2x magnification (larger = closer).
- **Position smoothing:** enable `position_smoothing_enabled` and tune `position_smoothing_speed` for built-in follow smoothing.
- **Drag margins:** a dead zone where the target can move without the camera moving.
- **Limits:** set `limit_left`, `limit_right`, `limit_top`, and `limit_bottom` to constrain the camera to level bounds; enable `limit_enabled`.
- **Pixel art tip:** set the project's stretch mode to `canvas_items` or `viewport` and use integer zoom to avoid shimmering pixels.

## 5. Effects

### Screen shake

Shake the **camera child**, never the follow rig, and decay it over time.

```gdscript
extends Camera3D

var trauma := 0.0   # 0..1

func add_trauma(amount: float) -> void:
    trauma = clampf(trauma + amount, 0.0, 1.0)

func _process(delta: float) -> void:
    trauma = move_toward(trauma, 0.0, delta * 1.5)
    var shake := trauma * trauma          # squaring makes small hits subtle, big hits violent
    h_offset = randf_range(-1.0, 1.0) * shake * 0.3
    v_offset = randf_range(-1.0, 1.0) * shake * 0.3
```

`h_offset` / `v_offset` shift the view without changing the node's transform, so the shake never fights the follow logic.

### Other ideas

- **Look-ahead:** offset the target in the player's velocity direction.
- **Zoom on action:** tween `fov` or `size`.
- **Camera zones:** `Area3D` triggers that change the camera's target or offset per room.
- **Occlusion:** in a tilted 3D view, walls may hide the player. Options: fade walls near the camera with a shader, raycast from camera to player and hide what it hits, or design levels with low walls.

## 6. SpringArm3D

For a third-person camera that must not clip through walls, use `SpringArm3D`. It casts a shape along its local **-Z** direction and shortens the camera offset when it detects an obstruction. Put the `Camera3D` under the arm (commonly under a pivot); configure the collision mask and margin for your level. It is less useful for a fixed top-down tilt, but common for over-the-shoulder cameras.

## 7. Multiple cameras and viewports

- **Switch cameras:** call `make_current()` on the one you want.
- **Split screen / minimap:** use a `SubViewport` containing its own camera and display it through a `SubViewportContainer` or as a texture.
- **Cutscenes:** animate a dedicated camera with an AnimationPlayer, then switch to it.

## 8. Pitfalls

1. **No current camera**, which gives a gray screen. Check the `Current` property.
2. **Camera parented to the player with a rotating player**, so the view spins with every turn. Use a separate rig that copies only position.
3. **Framerate-dependent lerp** (`lerp(a, b, 0.1)`) feels different at different FPS.
4. **Near plane too small**, causing flickering surfaces in the distance.
5. **Shaking the rig**, which breaks the follow.
6. **Forgetting forward is -Z** when placing a camera "behind" something.
