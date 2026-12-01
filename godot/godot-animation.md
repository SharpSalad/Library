# Godot Animation

Last reviewed: 2026-12-01

## Related notes

- [Godot primer](godot-primer.md) — node and scene fundamentals.
- [Godot state machines](godot-state-machines.md) — gameplay state patterns.
- [GDScript deep dive](godot-scripting-deep-dive.md) — callbacks and `await`.

## 1. The four tools and when to use each

| Tool | What it is | Use for |
|---|---|---|
| `AnimatedSprite2D` | Plays a list of frames | Simple 2D flipbook animation |
| `AnimationPlayer` | Timeline that can animate **any property** of any node | Cutscenes, UI, doors, skeletal animation, anything |
| `AnimationTree` | Blends and switches between `AnimationPlayer` animations | Character locomotion |
| `Tween` | Code-driven, one-shot property animation | Juice: pop, fade, shake, slide |

Unreal equivalents: Flipbook, Sequencer/Animation assets, Animation Blueprint, and Timelines/Interp nodes.

## 2. AnimatedSprite2D

Holds a `SpriteFrames` resource (see Resources in the primer) containing named animations like `idle` and `run`, each a list of frames with its own speed and loop flag.

```gdscript
@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D

func _physics_process(_delta: float) -> void:
    if velocity.x != 0.0:
        sprite.play("run")
        sprite.flip_h = velocity.x < 0.0   # mirror instead of drawing left-facing frames
    else:
        sprite.play("idle")
```

`play()` on the animation that is already playing does nothing, so calling it every frame is safe.

The signal `animation_finished` fires when a non-looping animation ends.

## 3. AnimationPlayer

The most important animation node. It stores **Animation resources**, each with **tracks**. A track targets one property of one node (by path) and holds **keyframes**.

Track types:

- **Property track:** animate anything exposed in the Inspector: `position`, `modulate` (color tint), `visible`, `scale`, a light's `energy`, a material parameter.
- **Call Method track:** call a function at a given time (e.g. spawn a hit effect on the exact frame the sword swings).
- **Audio track:** play a sound at a timestamp.
- **Animation Playback track:** control another AnimationPlayer.
- **3D skeleton/bone tracks:** imported animations from Blender or Mixamo appear as these.

### Workflow

1. Add an `AnimationPlayer` node.
2. Open the Animation bottom panel, click **Animation → New**, name it (`open`, `hit`).
3. Select a node, click the key icon beside a property in the Inspector to insert a keyframe.
4. Scrub the timeline, change the value, key again. Godot interpolates between keys.
5. Set the length and loop mode at the top of the panel.

### Controlling it from code

```gdscript
@onready var anim: AnimationPlayer = $AnimationPlayer

func play_open_animation() -> void:
    anim.speed_scale = 2.0        # global playback speed
    anim.play("open")
    await anim.animation_finished # pause this function until it ends
    print("done")

func close_animation() -> void:
    anim.play_backwards("open")   # reuse the same animation to close

func stop_animation() -> void:
    anim.stop()
```

`await` suspends only the current function, not the game. See the scripting deep-dive.

Useful extras:

- **`RESET` animation:** a special animation storing default values. Godot uses it to restore the node state in the editor so scrubbing doesn't leave things in a modified state.
- **Animation libraries:** group animations by name, useful when sharing sets across characters.
- **Easing and interpolation:** each track has an interpolation mode (nearest, linear, cubic) and per-key easing curves.
- **Root motion:** available for 3D in AnimationTree if your animations move the character.

## 4. AnimationTree

An `AnimationTree` does not store animations. It **reads** them from an `AnimationPlayer` (set its `Anim Player` property) and decides how to combine them.

Set its `Tree Root` to one of:

- **AnimationNodeStateMachine:** visual graph of states and transitions (for example, `idle -> run -> jump -> fall`). Control its playback in code through `parameters/playback` and `AnimationNodeStateMachinePlayback.travel()`. Transitions can use an `advance_condition` parameter; they do not provide arbitrary built-in condition expressions. Set named boolean conditions through `parameters/conditions/<name>`.
- **AnimationNodeBlendTree:** a node graph with blends, additive layers, time scaling, and one-shots.
- **BlendSpace1D / BlendSpace2D:** blend multiple animations by a scalar or `Vector2`, such as idle/walk/run by speed or directional movement by input vector.

**Remember to enable the tree** (`Active` checkbox) or nothing plays.

### Driving it from code

Parameters are set through the `parameters/` path:

```gdscript
@onready var tree: AnimationTree = $AnimationTree
@onready var playback: AnimationNodeStateMachinePlayback = tree.get("parameters/playback")

func _physics_process(_delta: float) -> void:
    # Blend space: speed drives idle <-> walk <-> run
    tree.set("parameters/Locomotion/blend_position", velocity.length() / max_speed)

    # State machine: travel to a named state along the graph
    if Input.is_action_just_pressed("jump"):
        playback.travel("Jump")

    # A transition can use this named advance_condition in the AnimationTree:
    tree.set("parameters/conditions/is_moving", velocity.length() > 0.1)
```

`travel()` requests a destination using the state machine graph and its transitions; conditions can be exposed as named booleans at `parameters/conditions/<name>`. For transition-condition behavior and state-graph design, see [Godot state machines](godot-state-machines.md).

### State machines: code vs AnimationTree

Keep **gameplay logic** in code and use the AnimationTree for **presentation**. See [Godot state machines](godot-state-machines.md) for gameplay-state design.

## 5. Tweens

A **Tween** animates properties from code, with no editor setup. It is created, runs once, and cleans itself up.

```gdscript
func flash_red() -> void:
    var tween := create_tween()
    tween.tween_property(self, "modulate", Color.RED, 0.1)
    tween.tween_property(self, "modulate", Color.WHITE, 0.2)
```

By default, tweeners run **one after another**. For simultaneous ones:

```gdscript
var tween := create_tween().set_parallel(true)
tween.tween_property(self, "scale", Vector2(1.2, 1.2), 0.15)
tween.tween_property(self, "modulate:a", 0.0, 0.15)   # ":a" targets just the alpha channel
```

Easing makes motion feel natural:

```gdscript
tween.set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)
```

Other tweeners: `tween_callback(func)`, `tween_interval(seconds)` (a delay), `tween_method`.

Important points:

- **Kill the previous tween** before starting a new one on the same property, or they fight:
  ```gdscript
  if tween: tween.kill()
  tween = create_tween()
  ```
- Tweens are tied to the node that created them: free the node and the tween stops.
- Use tweens for **one-off effects** and AnimationPlayer for **authored, reusable** animations.

## 6. 2D skeletal and 3D notes

- **2D cutout animation:** `Skeleton2D` + `Bone2D` + `Polygon2D`, keyed in AnimationPlayer.
- **3D models:** import `.glb`/`.gltf`. Animations arrive inside the imported scene; use **Open as Editable Children** or **New Inherited Scene** to add your own nodes. Set loop mode on the clips in the Import dock (they often import non-looping).
- **Mixamo / retargeting:** Godot 4 supports bone retargeting through the import settings with a `SkeletonProfileHumanoid`.

## 7. Common pitfalls

1. **AnimationTree not active**, so nothing animates.
2. **Animation fights your code.** If an animation keys `position` and your script also sets it, the last writer wins each frame. Animate a child node (e.g. the mesh) instead of the physics body.
3. **Looping imported clips** not set to loop in the Import dock.
4. **Animating a property on a node that was renamed or moved.** Track paths are text; renaming breaks them silently.
5. **Calling `play()` with a missing name** gives an error only at runtime.
6. **Tweens stacking** because a new one is created every frame or input.
7. **Animating physics bodies directly** can bypass collision. Move bodies with `velocity` and `move_and_slide()`.
