# Godot Raycasting

Companion to `godot-primer.md`. A raycast asks the physics world: "if I shoot an invisible line from A to B, what does it hit first?" It is the tool behind line of sight, ground detection, mouse picking, hitscan weapons, and interaction prompts. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Godot 4.x; verify version-specific APIs against the docs)


**Default shortcuts:** macOS first: **Cmd+R** runs the current scene; Windows/Linux: **F6**. To run the project, use **Cmd+B** on macOS or **F5** on Windows/Linux. These are Godot 4.x editor defaults; check Editor > Editor Settings > Shortcuts if customized. See [Godot’s default key mapping](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [running the current scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html).

Related notes: [enemy line of sight](godot-ai.md) and [procedural foot placement](godot-procedural-animation.md).

---

## 1. The concept

A **ray** is a line with a start point and an end point (or a direction and length). The physics engine checks every collider along that line and tells you about the **first** one hit: where, which object, and which way its surface faces.

Unreal equivalent: **Line Trace by Channel**. Godot uses **collision layers and masks** instead: a collider belongs to one or more numbered layers, while a query mask selects the layers it can detect. For example, a mask containing only layer 3 ignores objects on all other layers. The bit-mask examples below show how to combine layer bits; readable layer names can be configured under Project Settings.

---

## 2. Two ways to raycast

| Approach | What it is | Use when |
|---|---|---|
| **RayCast3D / RayCast2D node** | A node that casts every physics frame automatically | A ray that is always there: ground check, forward feeler, interaction reach |
| **Direct space state query** | Code that casts once, on demand | One-off casts: shooting, mouse picking, line-of-sight checks |

Choose the node when you want to *look at a result every frame*, and the query when you want to *ask a question occasionally*.

---

## 3. The RayCast node

Add a `RayCast3D` as a child of whatever should cast (the player, an enemy's head). Set:

- **Target Position:** the ray's end relative to the node, in the node's local space. `(0, 0, -2)` shoots 2 meters forward (remember -Z is forward in 3D).
- **Collision Mask:** which layers it can hit.
- **Collide with Bodies / Areas:** bodies are solid things, areas are trigger zones.
- **Exclude Parent:** on by default, so the ray ignores the body it belongs to. Without this an enemy's ray hits itself immediately.
- **Enabled:** turn off to save work when not needed.

```gdscript
@onready var ray: RayCast3D = $InteractRay

func _physics_process(_delta: float) -> void:
	if ray.is_colliding():
		var hit: Object = ray.get_collider()
		var point: Vector3 = ray.get_collision_point()
		var normal: Vector3 = ray.get_collision_normal()
		print("Looking at ", hit.name, " at ", point)
```

**Why `_physics_process`:** the physics world only updates on physics ticks. The ray's result is refreshed then, so reading it in `_process` gives stale data and sometimes flicker.

If you change the ray's position or target in code and need the result *this frame*, call `ray.force_raycast_update()`.

Turn on **Debug -> Visible Collision Shapes** to see rays drawn in the running game.

---

## 4. Querying the physics space directly

For on-demand casts you talk to the physics server through the world's **direct space state**.

```gdscript
func shoot(from: Vector3, to: Vector3) -> Dictionary:
	var space := get_world_3d().direct_space_state
	var query := PhysicsRayQueryParameters3D.create(from, to)
	query.collision_mask = 0b0110          # layers 2 and 3
	query.exclude = [self]                 # ignore ourselves
	query.collide_with_areas = false
	return space.intersect_ray(query)
```

The result is a **Dictionary**, empty if nothing was hit. By default, a ray query uses collision mask `1` (layer 1), collides with bodies, does not collide with areas, and does not hit from inside a shape; set the query properties explicitly when your use case differs. Exact defaults are version-specific, so check `PhysicsRayQueryParameters3D` in your Godot version. If it hit something it contains:

| Key | Meaning |
|---|---|
| `position` | World-space hit point |
| `normal` | Direction the surface faces at that point |
| `collider` | The object that was hit |
| `collider_id` | Its instance ID |
| `rid` | The physics engine's internal handle for it |
| `shape` | Index of the shape hit within the collider |

```gdscript
@onready var muzzle: Node3D = $Muzzle

func fire() -> void:   # call from _physics_process when the fire input is pressed
	var hit := shoot(muzzle.global_position, muzzle.global_position - muzzle.global_basis.z * 50.0)
	if hit:                                  # empty Dictionary is falsy
		var target = hit.collider
		if target.has_method("take_damage"):
			target.take_damage(10)
```

**When to call it:** use `_physics_process` (or a function called from there) for physics queries. Physics state is updated on physics ticks and can be locked/out of date during render-frame callbacks; querying on physics ticks avoids inconsistent results. A `RayCast3D` node caches a result each physics frame, so reading it in `_process` may be one physics tick old. If you change its target and need an immediate refreshed result, call `force_raycast_update()`. For expensive repeated queries, stagger or throttle checks instead of casting every render frame.

**The 2D version** is the same idea with `PhysicsRayQueryParameters2D` and `get_world_2d().direct_space_state`.

---

## 5. Bit masks explained

Collision layers/masks are stored as a number whose binary digits are on/off switches. Layer 1 is bit 0, layer 2 is bit 1, and so on.

```gdscript
query.collision_mask = 1          # layer 1 only        (0b0001)
query.collision_mask = 1 << 2     # layer 3 only        (0b0100)
query.collision_mask = (1 << 0) | (1 << 3)   # layers 1 and 4
```

`1 << 2` means "shift the 1 two places left", producing binary `100` (= 4), which is layer 3. Naming your layers in **Project Settings -> Layer Names -> 3D Physics** makes the editor dropdowns readable. It does not change the numbers in code, so comment which layer you mean.

---

## 6. Mouse picking: ray from the camera

The classic top-down or RTS task: what is under the mouse?

```gdscript
func get_mouse_world_hit(camera: Camera3D, max_dist := 1000.0) -> Dictionary:
	var mouse := get_viewport().get_mouse_position()
	var from := camera.project_ray_origin(mouse)
	var to := from + camera.project_ray_normal(mouse) * max_dist
	var query := PhysicsRayQueryParameters3D.create(from, to)
	return camera.get_world_3d().direct_space_state.intersect_ray(query)
```

- `project_ray_origin` converts a screen pixel into a 3D start point on the camera.
- `project_ray_normal` gives the direction that pixel looks toward.

For your tilted top-down camera this is how you aim, click-to-move, or find the ground point under the cursor. If you only need the point on a flat plane, you can skip physics: intersect the camera ray with a `Plane` instead. The plane normal points up, and `d = 0.0` places it at world Y=0; `intersects_ray` returns no point when the ray is parallel to the plane or points away from it.
```gdscript
func mouse_ground_point(camera: Camera3D) -> Variant:
	var mouse := get_viewport().get_mouse_position()
	var from := camera.project_ray_origin(mouse)
	var direction := camera.project_ray_normal(mouse)
	return Plane(Vector3.UP, 0.0).intersects_ray(from, direction)

func handle_click(camera: Camera3D) -> void:
	var point: Variant = mouse_ground_point(camera)
	if point != null:
		print("Ground point: ", point)
```
This plane is at the world origin; use a different plane distance or normal for another surface. The return is nullable, so check for `null` before using it as a `Vector3`.

---

## 7. Common uses

**Ground check / stepping:** a short downward ray under the feet. (`CharacterBody3D.is_on_floor()` already covers the basic case; use rays for slope info or ledge detection.)

**Line of sight (see `godot-ai.md`):** cast from the enemy's eyes to the player. If the first hit is the player, they are visible; if it is a wall, they are hidden.

**Interaction prompt:** a forward `RayCast3D` on the player; each frame check `get_collider()`, and show "Press E" if it has an `interact` method.

**Hitscan weapon:** one query on fire; apply damage to `hit.collider`.

**Ledge/wall detection:** a ray forward at head height plus a ray down in front of the feet.

---

## 8. Beyond a thin ray

A ray has no thickness, so it slips through gaps a character could not. Alternatives:

| Tool | Shape | Use |
|---|---|---|
| `ShapeCast3D` node | A swept shape (sphere, box) | Thick feelers, character-sized checks, ledge grabs |
| `intersect_shape` query | A shape at one position | "Is anything inside this sphere?" (explosions, area damage) |
| `cast_motion` | A shape moved along a path | "How far can this box move before hitting something?" |

If your "ray" misses things you expected it to hit, try a thin `ShapeCast3D` instead.

---

## 9. Common mistakes

1. **Hitting yourself.** Use `exclude` in code or **Exclude Parent** on the node.
2. **Wrong mask.** The ray finds nothing because the target's layer is not in the mask. This is the most common cause of "it doesn't work".
3. **Rays starting inside a collider.** By default, rays starting inside a shape may not report it. Check **Hit From Inside** (node) or `hit_from_inside` (query) when needed.
4. **Querying in `_process`.** Use `_physics_process`.
5. **Wrong space.** The node's Target Position is *local*; query points are *world* space. Use `global_position` for query endpoints.
6. **Forward is -Z.** `Vector3.FORWARD` is `(0, 0, -1)`. `global_basis.z` points *backward*.
7. **Expecting areas to be hit.** `collide_with_areas` is off for queries by default (check your version) and areas need their own layer.
8. **Casting every frame for dozens of enemies.** Space out checks (every 0.1-0.2 s with a Timer).

---

## 10. Debugging rays

- **Debug -> Visible Collision Shapes** shows `RayCast` nodes in the running game.
- Print `hit` to see exactly what the Dictionary contains.
- Draw a debug line with a small `MeshInstance3D` or an `ImmediateMesh` while developing.
- Check layers on **both** sides: the ray's mask and the target's layer.
