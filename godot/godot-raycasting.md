# Godot Raycasting: 3D, 2D and common query patterns

Last reviewed: 2026-12-01 (Godot 4.x)

## Related notes

- [Godot primer](godot-primer.md) — node trees and physics basics.
- [Godot procedural animation](godot-procedural-animation.md) — foot placement.
- [Godot AI](godot-ai.md) — vision and line-of-sight.

## 1. Two ways to raycast

- **`RayCast3D` node:** stays in the scene, checks every physics frame, caches the result. Good for a weapon sight or interaction ray.
- **Direct-space query:** one-off ray in code through `PhysicsDirectSpaceState3D`. Good for bullets, clicks, line-of-sight, probes.

Use `RayCast2D` / `PhysicsDirectSpaceState2D` for 2D; the concepts are the same.

## 2. RayCast3D node

Add `RayCast3D` under the player or camera. Aim it along local **-Z** (Godot's forward). Set `Target Position` in the Inspector, e.g. `(0, 0, -3)`.

Properties to know:

- **Enabled**: must be on (default).
- **Target Position**: local endpoint, relative to the ray node.
- **Collision Mask**: which physics layers count.
- **Exclude Parent**: ignore the node's parent body (handy when the ray is a player child).
- **Collide With Areas** / **Bodies**: turn on whichever kinds of objects matter.

```gdscript
@onready var ray: RayCast3D = $InteractRay

func _physics_process(_delta: float) -> void:
	if ray.is_colliding():
		var hit: Object = ray.get_collider()
		var point: Vector3 = ray.get_collision_point()
		var normal: Vector3 = ray.get_collision_normal()
		