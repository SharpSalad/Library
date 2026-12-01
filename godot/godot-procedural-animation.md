# Godot Procedural Animation: Bob, Spring, Lean and Look-at

Companion to [animation](godot-animation.md) and [coroutines / tweening](godot-coroutines-tweening.md). These techniques create secondary motion in code without authored keyframes. Godot 4.x.

Last reviewed: 2026-12-01.

## 1. When to use it

Use procedural motion for small, *continuous* effects: floating pickups, character breathing, a lagging tail, foot placement, look-at aiming. Use **AnimationPlayer** for authored sequences and a **Tween** for one-shot transitions (see the related notes above).

The core ingredients are:

- `sin(time)` for loops.
- `lerp` / `lerp_angle` for smoothing.
- Springs for elastic response.
- Bone transforms for aiming or secondary motion.

## 2. Oscillation and bob

`sin` goes from -1 to 1. Multiply to set amplitude and input frequency:

```gdscript
var time := 0.0
func _process(delta: float) -> void:
	time += delta
	$Sprite.position.y = sin(time * 4.0) * 3.0   # frequency 4, amplitude 3
```
`sin` outputs -1 to 1 smoothly. Multiply the input to change speed, multiply the output to change size. Use for floating pickups, idle breathing, hovering enemies.

### Squash and stretch

Scale on one axis while compensating on another so volume feels preserved:
```gdscript
func _process(_delta: float) -> void:
    var s := 1.0 + velocity.y * 0.002
    scale = Vector3(1.0 / s, s, 1.0 / s)
```

### Procedural walk bob and lean
Tilt the body toward the movement direction:
```gdscript
func _process(delta: float) -> void:
    var target_tilt := -velocity.x * 0.02
    rotation.z = lerp_angle(rotation.z, target_tilt, 1.0 - exp(-10.0 * delta))
```
`lerp_angle` interpolates angles correctly across the 360/0 wraparound (a plain `lerp` would spin the long way).

---

## 3. Spring and damper motion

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
This is a spring-damper using acceleration. Larger `stiffness` snaps harder; larger `damping` settles faster. Keep `delta` small; for very stiff springs, use `_physics_process` or substeps to avoid instability.

---

## 4. AnimationTree and bones

For a character with imported animations, use `AnimationTree` for the main motion and layer small procedural adjustments on top. Skeleton bone indices are **not stable across imports**: look them up by name instead of hardcoding an index.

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
For a stable result, cache the index in `_ready()`. Bone poses are in skeleton space; convert transforms if the target is in world space.

**Godot 4 note:** `Skeleton3D.set_bone_global_pose_override()` is deprecated in recent Godot 4 releases; use the current pose modification workflow for your exact minor version. Check the official docs.

---

## 5. Foot placement with a ray

Cast downward from each foot, then move it toward the floor hit. Query physics from `_physics_process` (see [raycasting](godot-raycasting.md)).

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
In a full character, blend this correction with the animation; do not replace the whole walk cycle. A `SkeletonIK3D` or a custom IK solver gives more natural knee bends than moving the foot alone.

---

## 6. Wobble and noise

A spring is periodic but not random. For irregular motion use `FastNoiseLite` sampled by time:

```gdscript
@export var noise: FastNoiseLite
var t := 0.0

func _process(delta: float) -> void:
	t += delta
	var wobble := noise.get_noise_1d(t * 2.0) * 0.05
	rotation.z = wobble
```

Keep noise subtle; large random offsets look broken rather than organic.

---

## 7. Look-at and aiming

To turn a node toward a target:
```gdscript
look_at(target.global_position, Vector3.UP)   # snaps instantly; -Z faces target
```
Smooth version:
```gdscript
func look_at_target(target: Node3D, delta: float) -> void:
    var dir := (target.global_position - global_position).normalized()
    var target_basis := Basis.looking_at(dir, Vector3.UP)
    basis = basis.slerp(target_basis, 1.0 - exp(-8.0 * delta))
```
`slerp` (spherical interpolation) smoothly blends rotations. Limit the turn angle for realistic head tracking: clamp the angle so heads don't rotate 180 degrees.

---

## 8. Ragdolls and physical animation

`PhysicalBone3D` nodes provide physics bodies that drive corresponding skeleton bones. In the Skeleton3D inspector choose **Create Physical Skeleton** to generate the physical-bone setup, then tune each generated body and joint. With Godot 4's explicit workflow, place a `PhysicalBoneSimulator3D` under the `Skeleton3D`; starting simulation on it activates the connected bones. A minimal death toggle is:
```gdscript
@onready var physical_bones: PhysicalBoneSimulator3D = $Armature/Skeleton3D/PhysicalBoneSimulator3D

func die() -> void:
	physical_bones.physical_bones_start_simulation()  # all configured physical bones

func restore_pose() -> void:
	physical_bones.physical_bones_stop_simulation()
```

Use the exact method names from your Godot 4.x minor version; the PhysicalBoneSimulator3D API has changed over time.

---

## 9. Common pitfalls

1. **Using a physics value in `_process`** and getting jitter. Match the callback to the data source.
2. **Wrong coordinate space** when mixing world positions and bone-local transforms.
3. **Too much noise or spring stiffness**, causing jitter/instability.
4. **Fighting AnimationPlayer:** apply procedural offsets after the animation or on a separate child/bone layer.
5. **Hardcoded bone indices**, which change when the model is reimported.
