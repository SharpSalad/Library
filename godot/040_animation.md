# Animation

**Index:** [Table of Contents](000_table-of-contents.md) · [Foundations](010_foundations.md) · [Scripting and Architecture](020_scripting-and-architecture.md) · [Gameplay and AI](030_gameplay-and-ai.md) · [Rendering and World](050_rendering-and-world.md) · [UI and Audio](060_ui-and-audio.md) · [Data and Delivery](070_data-and-delivery.md)

<a id="13-animation"></a>
## 13. Animation

### Related notes

- [Godot primer](010_foundations.md#2-primer) — node and scene fundamentals.
- [Godot state machines](020_scripting-and-architecture.md#9-state-machines) — gameplay state patterns.
- [GDScript deep dive](020_scripting-and-architecture.md#8-scripting-deep-dive) — callbacks and `await`.

### 13.1. The four tools and when to use each

| Tool | What it is | Use for |
|---|---|---|
| `AnimatedSprite2D` | Plays a list of frames | Simple 2D flipbook animation |
| `AnimationPlayer` | Timeline that can animate **any property** of any node | Cutscenes, UI, doors, skeletal animation, anything |
| `AnimationTree` | Blends and switches between `AnimationPlayer` animations | Character locomotion |
| `Tween` | Code-driven, one-shot property animation | Juice: pop, fade, shake, slide |

Unreal equivalents: Flipbook, Sequencer/Animation assets, Animation Blueprint, and Timelines/Interp nodes.

### 13.2. AnimatedSprite2D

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

### 13.3. AnimationPlayer

The most important animation node. It stores **Animation resources**, each with **tracks**. A track targets one property of one node (by path) and holds **keyframes**.

Track types:

- **Property track:** animate anything exposed in the Inspector: `position`, `modulate` (color tint), `visible`, `scale`, a light's `energy`, a material parameter.
- **Call Method track:** call a function at a given time (e.g. spawn a hit effect on the exact frame the sword swings).
- **Audio track:** play a sound at a timestamp.
- **Animation Playback track:** control another AnimationPlayer.
- **3D skeleton/bone tracks:** imported animations from Blender or Mixamo appear as these.

#### Workflow

1. Add an `AnimationPlayer` node.
2. Open the Animation bottom panel, click **Animation → New**, name it (`open`, `hit`).
3. Select a node, click the key icon beside a property in the Inspector to insert a keyframe.
4. Scrub the timeline, change the value, key again. Godot interpolates between keys.
5. Set the length and loop mode at the top of the panel.

#### Controlling it from code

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

- **`RESET` animation:** a special animation storing default values. It helps restore node properties after previewing or scrubbing animations in the editor.
- **Animation libraries:** group animations by name, useful when sharing sets across characters.
- **Easing and interpolation:** each track has an interpolation mode (nearest, linear, cubic) and per-key easing curves.
- **Root motion:** available for 3D in AnimationTree if your animations move the character.

### 13.4. AnimationTree

An `AnimationTree` does not store animations. It **reads** them from an `AnimationPlayer` (set its `Anim Player` property) and decides how to combine them.

Set its `Tree Root` to one of:

- **AnimationNodeStateMachine:** visual graph of states and transitions (for example, `idle -> run -> jump -> fall`). Control its playback in code through `parameters/playback` and `AnimationNodeStateMachinePlayback.travel()`. Transitions can use an `advance_condition` parameter; they do not provide arbitrary built-in condition expressions. Set named boolean conditions through `parameters/conditions/<name>`.
- **AnimationNodeBlendTree:** a node graph with blends, additive layers, time scaling, and one-shots.
- **BlendSpace1D / BlendSpace2D:** blend multiple animations by a scalar or `Vector2`, such as idle/walk/run by speed or directional movement by input vector.

**Remember to enable the tree** (`Active` checkbox) or nothing plays.

#### Driving it from code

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

`travel()` requests a destination using the state machine graph and its transitions; conditions can be exposed as named booleans at `parameters/conditions/<name>`. For transition-condition behavior and state-graph design, see [Godot state machines](020_scripting-and-architecture.md#9-state-machines).

#### State machines: code vs AnimationTree

Keep **gameplay logic** in code and use the AnimationTree for **presentation**. See [Godot state machines](020_scripting-and-architecture.md#9-state-machines) for gameplay-state design.

### 13.5. Tweens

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

### 13.6. 2D skeletal and 3D notes

- **2D cutout animation:** `Skeleton2D` + `Bone2D` + `Polygon2D`, keyed in AnimationPlayer.
- **3D models:** import `.glb`/`.gltf`. Animations arrive inside the imported scene; use **Open as Editable Children** or **New Inherited Scene** to add your own nodes. Set loop mode on the clips in the Import dock (they often import non-looping).
- **Mixamo / retargeting:** Godot 4 supports bone retargeting through the import settings with a `SkeletonProfileHumanoid`.

### 13.7. Common pitfalls

1. **AnimationTree not active**, so nothing animates.
2. **Animation fights your code.** If an animation keys `position` and your script also sets it, the last writer wins each frame. Animate a child node (e.g. the mesh) instead of the physics body.
3. **Looping imported clips** not set to loop in the Import dock.
4. **Animating a property on a node that was renamed or moved.** Track paths are text; renaming breaks them silently.
5. **Calling `play()` with a missing name** gives an error only at runtime.
6. **Tweens stacking** because a new one is created every frame or input.
7. **Animating physics bodies directly** can bypass collision. Move bodies with `velocity` and `move_and_slide()`.

---

<a id="14-procedural-animation"></a>
## 14. Procedural Animation

Companion to the animation section. **Procedural animation** means motion computed by code at runtime instead of authored as keyframes. It reacts to the world: feet land on uneven ground, a head turns to look at something, a tail trails behind. Unreal equivalents: **Control Rig**, **IK Rig**, **Look At / Two Bone IK** nodes. Shortcuts are macOS first, then Windows/Linux.

Related notes: [authored animation](#13-animation), [raycasting](030_gameplay-and-ai.md#12-raycasting), and [coroutines and tweening](020_scripting-and-architecture.md#5-coroutines-and-tweening).

---

### 14.1. When to use it

| Authored (AnimationPlayer) | Procedural (code) |
|---|---|
| Attacks, emotes, cutscenes | Foot placement on slopes |
| Fixed, art-directed motion | Look-at, aiming |
| Predictable | Secondary motion (tails, cloth-like, antennae) |
| | Anything that must adapt to the world |

Most games **mix both**: authored base animation plus a procedural layer on top.

---

### 14.2. Simple procedural motion with math

The cheapest techniques need no skeleton at all.

#### Sine wave bobbing
```gdscript
var time := 0.0
func _process(delta: float) -> void:
	time += delta
	$Sprite.position.y = sin(time * 4.0) * 3.0   # frequency 4, amplitude 3
```
`sin` outputs -1 to 1 smoothly. Multiply the input to change speed, multiply the output to change size. Use for floating pickups, idle breathing, hovering enemies.

#### Squash and stretch
Scale on one axis while compensating on another so volume feels preserved (in a `CharacterBody3D` script, where `velocity` exists):
```gdscript
func _physics_process(_delta: float) -> void:
	var s := 1.0 + velocity.y * 0.002
	scale = Vector3(1.0 / s, s, 1.0 / s)
```

#### Procedural walk bob and lean
Tilt the body toward the movement direction:
```gdscript
func _physics_process(delta: float) -> void:
	var target_tilt := -velocity.x * 0.02
	rotation.z = lerp_angle(rotation.z, target_tilt, 1.0 - exp(-10.0 * delta))
```
`lerp_angle` interpolates angles correctly across the 360/0 wraparound (a plain `lerp` would spin the long way).

---

### 14.3. Spring and damper motion

A **spring** pulls a value toward a target with overshoot, producing organic follow-through: hair, antennas, camera lag, UI wobble.

```gdscript
var pos := Vector3.ZERO
var vel := Vector3.ZERO
@export var stiffness := 120.0    # pull strength toward target
@export var damping := 12.0       # friction; higher = less bouncing

func update(target: Vector3, delta: float) -> void:
	var force := (target - pos) * stiffness - vel * damping
	vel += force * delta
	pos += vel * delta
```

- Low damping = bouncy, long oscillation.
- High damping = sluggish, no overshoot.
- Critical damping (about `2 * sqrt(stiffness)`) is the fastest settle with no overshoot.

This is a simulation, so keep `delta` stable; call from `_physics_process` for consistency.

---

### 14.4. Skeleton basics (3D)

For skeletal characters you work with:

- **`Skeleton3D`**: the bone hierarchy.
- **`MeshInstance3D`** (skinned): the mesh deformed by bones.
- **`AnimationPlayer` / `AnimationTree`**: drive the bones from authored clips.
- **`BoneAttachment3D`**: a node that follows a bone (a sword in a hand).

You can read and set bone poses in code:
```gdscript
@onready var skel: Skeleton3D = $Armature/Skeleton3D
var head: int = -1

func _ready() -> void:
	# find_bone() is an instance method: ask this Skeleton3D for its own bone index.
	head = skel.find_bone("Head")
	if head == -1:
		push_warning("The Skeleton3D has no bone named Head")

func _process(_delta: float) -> void:
	if head == -1:
		return
	var pose := skel.get_bone_global_pose(head)
	# Modify pose, then apply it to this Skeleton3D instance.
	skel.set_bone_global_pose_override(head, pose, 1.0, true)
```
(Method names and the preferred approach have changed between 4.x releases: see the next section for the modern route.)

---

### 14.5. SkeletonModifier3D and built-in IK (Godot 4.3+)

**Inverse Kinematics (IK)** solves "given where the hand/foot should be, what angles do the joints need?", the opposite of normal animation (angles -> position).

Godot 4.3 introduced **`SkeletonModifier3D`**, a node type placed as a child of `Skeleton3D` that adjusts the pose after animation runs. Built-in modifiers include:

- **`LookAtModifier3D`**: make a bone (head, eyes) aim at a target.
- **`SkeletonIK3D`** (older, still present): simple IK chain.
- Newer IK modifiers (two-bone, chain, etc.) have been added in later releases: **check your version's class reference** (Help -> Search Help: `Cmd+Shift+F1`? the shortcut varies; use the Help menu to be safe).

Basic workflow: add the modifier as a child of the `Skeleton3D`, set the bone name(s), assign a target `Node3D`, adjust influence. Move the target in code and the limb follows. Verify exact property names in your editor version, as this area evolves quickly.

---

### 14.6. Foot placement (classic procedural technique)

Goal: feet plant correctly on slopes and stairs.

1. Cast a ray down from each foot (see [raycasting](030_gameplay-and-ai.md#12-raycasting)) to find the ground point and normal.
2. Move an **IK target** node to that point (plus a small foot-height offset).
3. Let IK bend the leg to reach it.
4. Lower the hips toward the lower foot so the leg doesn't overextend.
5. Rotate the foot to match the ground normal (`Basis` from the normal).
6. **Smooth** the targets with the exp-lerp from subsection 14.2 to avoid popping.

```gdscript
func update_foot(target_node: Node3D, foot_pos: Vector3) -> void:
	var from := foot_pos + Vector3.UP * 0.5
	var to := foot_pos + Vector3.DOWN * 1.0
	var q := PhysicsRayQueryParameters3D.create(from, to)
	var hit := get_world_3d().direct_space_state.intersect_ray(q)
	if hit:
		target_node.global_position = target_node.global_position.lerp(
			hit.position, 0.3)
```

---

### 14.7. Procedural walking for creatures (spiders, robots)

Instead of an animation, decide *where each foot should be* and step when too far:

1. Each leg has a **rest point** relative to the body.
2. If the foot is farther than a threshold from its rest point, **step**: tween the foot to the new rest point along an arc (lift mid-step; see [coroutines and tweening](020_scripting-and-architecture.md#5-coroutines-and-tweening)).
3. Only let a leg step if its **neighbors are grounded**, so legs alternate.
4. IK bends each leg to its foot target.

The leg motion looks alive and adapts to any terrain with no authored walk cycle.

---

### 14.8. Look-at and aiming

To turn a node toward a target:
```gdscript
func face_target_instantly(target: Node3D) -> void:
	look_at(target.global_position, Vector3.UP)   # snaps instantly; -Z faces target
```
Smooth version:
```gdscript
@export var target: Node3D

func _process(delta: float) -> void:
	var dir := (target.global_position - global_position).normalized()
	var target_basis := Basis.looking_at(dir, Vector3.UP)
	basis = basis.slerp(target_basis, 1.0 - exp(-8.0 * delta))
```
`slerp` (spherical interpolation) smoothly blends rotations. Limit the turn angle for realistic head tracking: clamp the angle so heads don't rotate 180 degrees.

---

### 14.9. Ragdolls and physical animation

`PhysicalBone3D` nodes provide physics bodies that drive corresponding skeleton bones. In the Skeleton3D inspector choose **Create Physical Skeleton** to generate the physical-bone setup, then tune each generated body and joint. With Godot 4's explicit workflow, place a `PhysicalBoneSimulator3D` under the `Skeleton3D`; starting simulation on it activates the connected bones. A minimal death toggle is:
```gdscript
@onready var physical_bones: PhysicalBoneSimulator3D = $Armature/Skeleton3D/PhysicalBoneSimulator3D

func die() -> void:
	physical_bones.physical_bones_start_simulation()  # all configured physical bones

func restore_pose() -> void:
	physical_bones.physical_bones_stop_simulation()
```
The path must match the scene tree and the skeleton must have correctly mapped physical bones, collision shapes, and joints. To simulate only selected bones, pass their bone names as an array of `StringName`s. Ragdolls need sensible masses, joint limits, collision layers, and collision exceptions; otherwise the body may explode, jitter, or collide with its own character. Confirm the precise setup against the class reference for your Godot 4 release.

---

### 14.10. Procedural animation in 2D

- Bob, squash, and spring techniques above work on `Node2D` too.
- **`Skeleton2D` + `Bone2D`** support cutout animation and 2D IK (`SkeletonModification2D` stack).
- Trail effects with `Line2D`: add the node's position to its points each frame and drop old points.

---

### 14.11. Layering with authored animation

Order of evaluation matters:

1. `AnimationTree` plays authored clips.
2. `SkeletonModifier3D` nodes adjust the pose on top.
3. Your code only moves **targets**, not bones directly.

Moving bones directly in `_process` can be overwritten by the animation system on the same frame. Use modifiers and targets, or apply changes in the signal emitted after animation processing.

---

### 14.12. Common mistakes

1. **Fighting the AnimationPlayer** by setting bone poses it overwrites.
2. **Plain `lerp` on angles** causing spins; use `lerp_angle` / `slerp`.
3. **Frame-rate-dependent smoothing.** Use `1.0 - exp(-k * delta)`.
4. **No smoothing on IK targets**, so feet pop.
5. **Following old tutorials.** Skeleton and IK APIs changed a lot in 4.x; match the tutorial's version to yours.
6. **Concave or too many physical bones** hurting ragdoll performance.
7. **Forgetting the ray exclusion**, so foot rays hit the character's own collider.

---

### 14.13. Suggested learning path

1. Sine bob and spring on a sprite or mesh.
2. `look_at` + smooth slerp head turn.
3. A `LookAtModifier3D` on a rigged character.
4. Foot IK with raycasts.
5. Creature procedural stepping.

---

