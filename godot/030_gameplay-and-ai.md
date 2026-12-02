# Gameplay and AI

**Index:** [Table of Contents](000_table-of-contents.md) · [Foundations](010_foundations.md) · [Scripting and Architecture](020_scripting-and-architecture.md) · [Animation](040_animation.md) · [Rendering and World](050_rendering-and-world.md) · [UI and Audio](060_ui-and-audio.md) · [Data and Delivery](070_data-and-delivery.md)

<a id="10-ai"></a>
## 10. AI

Companion to the primer section, the state machines section and the scripting deep dive section. Assumes Godot 4.x.

### 10.1. What "AI" means in a game

Game AI is not machine learning. It is code that makes a character *appear* to decide things. It splits into three separate problems, and keeping them separate keeps your code simple:

1. **Perception:** what does the agent know? (sees the player, hears a noise, was hit)
2. **Decision:** what should it do about that? (chase, attack, flee, patrol)
3. **Action:** how does it do it? (path to a point, play an attack, move with `velocity`)

Unreal equivalent: Behavior Trees + Blackboard + AIPerception + NavMesh. Godot ships only the **navigation** part. Perception and decision-making are built from ordinary nodes, signals and scripts.

### 10.2. Structure of an enemy

Use composition: small child nodes each doing one job.

```
Enemy (CharacterBody3D)           <- enemy.gd
├── MeshInstance3D
├── CollisionShape3D
├── NavigationAgent3D             <- pathfinding (action)
├── DetectionArea (Area3D)        <- perception: vision radius
│   └── CollisionShape3D
├── StateMachine (Node)           <- decision (see state machines)
│   ├── Patrol
│   ├── Chase
│   └── Attack
└── HealthComponent (Node)
```

The state machine from the state machines section is the simplest and most common decision system. An enemy is the same pattern as the player, with AI input instead of keyboard input.

### 10.3. Navigation: how an agent finds a path

Obstacle avoidance by hand (steering away from walls) gets complicated quickly. Godot provides **navigation** tools:

- **NavigationRegion3D / 2D:** marks the walkable area. It holds a **NavigationMesh** resource: a set of connected polygons describing where agents may walk.
- **Baking:** you generate the mesh from your level geometry. Select the region and click **Bake NavigationMesh** in the toolbar. Re-bake after you change the level.
- **NavigationAgent3D / 2D:** a child of your enemy. You give it a target position, it asks the navigation server for a path, and it tells you the next point to walk toward.

Navigation only computes **where to go**. It does not move the character. You still set `velocity` and call `move_and_slide()` yourself.

#### Basic chase

```gdscript
extends CharacterBody3D

@export var speed := 3.5
@export var target: Node3D                 # drag the Player here

@onready var agent: NavigationAgent3D = $NavigationAgent3D

func _physics_process(delta: float) -> void:
    if target == null:
        return
    agent.target_position = target.global_position   # where we want to go

    var dir := Vector3.ZERO
    if not agent.is_navigation_finished():
        var next_point := agent.get_next_path_position()  # next corner on the path
        dir = next_point - global_position
        dir.y = 0.0                                     # stay on the ground plane
        dir = dir.normalized()

    velocity.x = dir.x * speed
    velocity.z = dir.z * speed
    velocity += get_gravity() * delta                  # gravity is acceleration; integrate by delta
    move_and_slide()
```

Points to understand:

- `target_position` is where you want to go; `get_next_path_position()` is the *next waypoint* on the path, not the final goal.
- Setting `target_position` every physics frame is wasteful for many agents. Update it on a timer (e.g. every 0.2-0.5 s) once you have more than a few enemies.
- `is_navigation_finished()` is true when the agent has arrived.
- **Navigation map sync:** the navigation map is not ready on the very first physics frame. If your agent returns an empty path at startup, `await get_tree().physics_frame` once in `_ready()` before setting a target.

#### Avoidance

Enable **Avoidance** on the agent so a crowd of enemies steers around each other. When avoidance is enabled, provide the desired movement with `agent.velocity`; connect `velocity_computed(safe_velocity)` and use that safe velocity for the body's movement. It is a steering adjustment, not a replacement for `move_and_slide()`. Add it only when you see enemies clumping.

#### Useful agent properties

- `path_desired_distance`: how close to a waypoint counts as reached.
- `target_desired_distance`: how close to the final target counts as arrived (use your attack range).
- `radius` / `height`: agent size, must match what you baked the mesh for.
- **Navigation Layers:** let different enemy types use different walkable areas (e.g. flying vs ground).

#### Baking tips

- Set the **agent radius and height** in the NavigationMesh to match your enemy's collider, otherwise enemies clip walls or refuse to go through doorways.
- **Debug → Visible Navigation** shows the baked mesh at runtime. Check it first whenever an enemy will not move.
- **Dynamic obstacles** (doors, moving walls) need `NavigationObstacle3D` or a re-bake.
- In 2D the same idea applies with `NavigationRegion2D` and `NavigationPolygon`.

### 10.4. Perception

#### Vision radius with an Area3D

The cheapest sense: an `Area3D` with a sphere shape that reports overlaps through signals.

```gdscript
@onready var detection: Area3D = $DetectionArea
var target: Node3D

func _ready() -> void:
    detection.body_entered.connect(_on_body_entered)
    detection.body_exited.connect(_on_body_exited)

func _on_body_entered(body: Node3D) -> void:
    if body.is_in_group("player"):
        target = body

func _on_body_exited(body: Node3D) -> void:
    if body == target:
        target = null          # or keep chasing to the last known position
```

Set the area's **collision mask** to only the player's layer so it ignores everything else (see Layers and masks in the primer).

#### Line of sight with a raycast

An Area3D radius alone does not account for walls. To require a clear view, cast a ray from the enemy to the player and check what it hits first.

```gdscript
func can_see(target: Node3D) -> bool:
    var space := get_world_3d().direct_space_state
    var query := PhysicsRayQueryParameters3D.create(
        global_position + Vector3.UP * 1.0,      # eye height
        target.global_position + Vector3.UP * 1.0
    )
    query.exclude = [get_rid()]                 # exclude this CollisionObject3D from the ray
    var hit := space.intersect_ray(query)
    return hit.is_empty() == false and hit.collider == target
```

`intersect_ray` returns a Dictionary: empty if nothing was hit, otherwise it has `collider`, `position` and `normal`. `exclude` expects physics-object RIDs, so `get_rid()` excludes this collision object.

#### Field of view (a cone)

Combine the radius with an angle check so enemies do not see behind themselves:

```gdscript
var to_target := (target.global_position - global_position).normalized()
var forward := -global_transform.basis.z          # forward is -Z in Godot
var sees_in_cone := forward.dot(to_target) > cos(deg_to_rad(60.0))   # 120 degree cone
```

`dot` of two unit vectors is 1 when they point the same way, 0 when perpendicular, -1 when opposite. Comparing against `cos(half_angle)` tests whether the target is within that angle.

#### Hearing and memory

- **Hearing:** emit a signal or call a method on enemies in a group when a noise happens (a gunshot), passing the position. Enemies within range go investigate.
- **Memory:** store `last_known_position` when the player is lost, and go there before giving up. This is what makes AI feel believable, and it costs a single `Vector3` variable.
- **Alert timers:** use a `Timer` node or `await get_tree().create_timer(3.0).timeout` for "lose interest after 3 seconds".

### 10.5. Decision-making patterns

#### Finite state machine (start here)

Patrol → Chase → Attack → (Return). Each state has `enter`, `exit` and `physics_update` as in the state machines section. Transitions come from perception:

| From | Condition | To |
|---|---|---|
| Patrol | player seen | Chase |
| Chase | within attack range | Attack |
| Chase | player lost for 3 s | Patrol |
| Attack | out of range | Chase |
| any | health <= 0 | Dead |

For most action games this is enough. Prefer it until it visibly hurts.

#### Behavior trees

A tree of tasks evaluated top to bottom: **Selector** (try children until one succeeds), **Sequence** (run children until one fails), plus condition and action leaves. They scale better than state machines when behavior gets complex, because you compose small tasks instead of drawing a web of transitions. Godot has no built-in behavior tree, but addons exist (search the Asset Library for "behavior tree", e.g. LimboAI or Beehave). Read an addon's code and check it supports your Godot version before depending on it.

#### Utility AI and GOAP

- **Utility AI:** score every possible action with a formula (hunger, distance, danger) and do the highest. Good for emergent, simulation-like behavior.
- **GOAP (Goal-Oriented Action Planning):** the agent is given goals and a set of actions with preconditions and effects, and plans a sequence. Powerful and heavier; rarely needed for a first game.

Start with a state machine, move to a behavior tree if it gets tangled, and treat the rest as advanced.

### 10.6. Patrol and wandering

- **Waypoints:** a parent `Node3D` with `Marker3D` children. The enemy walks to each in turn using the navigation agent.
- **Path3D / PathFollow3D:** move along an authored curve for fixed routes (no pathfinding needed).
- **Random wander:** pick a random point near the spawn and ask the navigation server for the closest reachable point with `NavigationServer3D.map_get_closest_point(map, point)`, so you never pick a point inside a wall.

```gdscript
@export var waypoints: Array[Marker3D] = []
var index := 0

func next_waypoint() -> void:
    index = (index + 1) % waypoints.size()
    agent.target_position = waypoints[index].global_position
```

The `%` (modulo) wraps the index back to 0 after the last waypoint.

### 10.7. Combat behavior

- **Attack range vs chase range:** two different numbers. Stop moving and attack inside the first; start chasing inside the second.
- **Cooldowns:** a `Timer` node (`one_shot = true`) or a float counting down by `delta`. Without cooldowns, enemies attack every frame.
- **Telegraphing:** a short wind-up animation before the hit gives the player time to react. Drive it with an AnimationPlayer call-method track that enables a hitbox (see the animation section).
- **Hitboxes and hurtboxes:** an `Area3D` that deals damage (hitbox) and an `Area3D` that receives it (hurtbox). On overlap, call `take_damage()` if the other object `has_method("take_damage")`.
- **Reaction delay:** wait 0.2-0.4 s after noticing the player before acting. Instant reactions feel robotic and unfair.
- **Don't let every enemy attack at once.** A simple "attack token" held by a manager autoload lets only 1-2 enemies attack at a time, which feels far better than a swarm.

### 10.8. Making AI feel good

- **Imperfection:** random small delays, occasional misses and slightly slower speed than the player.
- **Readable states:** a color change, an exclamation mark `Sprite3D`, or a sound when an enemy notices you. Players need to understand why the AI acts.
- **Fairness:** let the player see danger before it hits them.
- **Difficulty by tuning:** expose `speed`, `reaction_time`, `damage` and `sight_range` as `@export` variables or in an EnemyStats resource (see Resources in the primer). Different enemies become different `.tres` files, not different code.

### 10.9. Performance

- **Don't repath every frame.** Use a repath timer, ideally with a small random offset per enemy so they don't all repath on the same frame.
- **Stagger expensive checks** (line of sight) across frames.
- **Disable far-away enemies:** `VisibleOnScreenNotifier3D` or a distance check lets you call `set_physics_process(false)`.
- **Prefer `Area3D` overlaps over raycasting** every frame for simple detection; raycast only to confirm.
- Profile before optimizing; a few dozen navigation agents are fine.

### 10.10. Debugging AI

- **Debug → Visible Navigation** to see the mesh and agent paths. Debug → Visible Collision Shapes to see detection areas.
- **Print the current state** in a `Label3D` above the enemy while developing.
- Enable the navigation agent's **Debug Enabled** property to draw its path.
- **Common failure:** the enemy does not move. Check, in order: navigation mesh baked? agent radius fits the corridor? target on the navigation mesh? `move_and_slide()` actually called? navigation map ready (wait one physics frame)?

### 10.11. Common pitfalls

1. **Forgetting to bake** the navigation mesh, or not re-baking after editing the level.
2. **Treating NavigationAgent as a mover.** It only gives the next point; you move the body.
3. **Target not on the navmesh** (a player standing on a ledge), so no path is found. Snap with `map_get_closest_point`.
4. **Repathing every frame** for many agents.
5. **Perception through walls** because only a radius was used with no line-of-sight check.
6. **Enemies stacking on one spot.** Enable avoidance or use attack slots.
7. **State flicker** between Chase and Patrol at a boundary. Add hysteresis: use a larger radius to *lose* the target than to *gain* it.
8. **Y-axis drift:** not zeroing `dir.y` makes ground enemies tilt or climb.
9. **Using `_process` for movement** instead of `_physics_process`.
10. **Hard-coding stats** in scripts rather than exporting or using Resources.

### Related notes

- [State machines](020_scripting-and-architecture.md#9-state-machines) — implementing AI decisions as states.
- [Raycasting](#12-raycasting) — physics queries and line-of-sight details.
- [Animation](040_animation.md#13-animation) — telegraphs and hit timing.
- [Resources](020_scripting-and-architecture.md#7-resources) — reusable enemy stats.

---

<a id="11-camera"></a>
## 11. Camera

### Related notes

- [Godot primer](010_foundations.md#2-primer) — 2D vs. 3D and coordinate conventions.
- [Godot animation](040_animation.md#13-animation) — AnimationPlayer and Tween camera effects.
- [Godot procedural animation](040_animation.md#14-procedural-animation) — procedural motion and effects.

### 11.1. Camera basics

A camera is a node: `Camera2D` or `Camera3D`. The game renders what the **current** camera sees. Only one camera per viewport is current at a time; call `make_current()` to switch to another camera (or enable the desired `Camera2D`).

Since a camera is a node, **parenting decides how it follows**:

- Child of the player: moves and rotates rigidly with it.
- Sibling: independent, and you control it with code.

Unreal equivalent: CameraComponent plus a SpringArm, but with no PlayerCameraManager. You compose behavior yourself.

### 11.2. Camera3D properties

- **Projection:**
  - *Perspective:* things shrink with distance. Controlled by `fov` (field of view, vertical by default).
  - *Orthogonal:* no perspective; parallel lines stay parallel. Controlled by `size`. Common for isometric and strategy looks.
  - *Frustum:* off-center perspective, for special effects.
- **Near / Far:** clipping distances. Anything closer than near or farther than far is not drawn. Keep near as large as you can (e.g. 0.1 not 0.001) to avoid depth precision artifacts (z-fighting).
- **Cull Mask:** which visual layers this camera renders (useful for minimaps).
- **Environment / Attributes:** per-camera environment overrides and depth of field.

### 11.3. Building the tilted top-down camera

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

#### Follow script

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

#### Making movement camera-relative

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

### 11.4. Camera2D

In 2D, add a `Camera2D` as a child of the player and it follows automatically. Key properties:

- **Zoom:** `Vector2(2, 2)` is 2x magnification (larger = closer).
- **Position smoothing:** enable `position_smoothing_enabled` and tune `position_smoothing_speed` for built-in follow smoothing.
- **Drag margins:** a dead zone where the target can move without the camera moving.
- **Limits:** set `limit_left`, `limit_right`, `limit_top`, and `limit_bottom` to constrain the camera to level bounds; enable `limit_enabled`.
- **Pixel art tip:** set the project's stretch mode to `canvas_items` or `viewport` and use integer zoom to avoid shimmering pixels.

### 11.5. Effects

#### Screen shake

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

#### Other ideas

- **Look-ahead:** offset the target in the player's velocity direction.
- **Zoom on action:** tween `fov` or `size`.
- **Camera zones:** `Area3D` triggers that change the camera's target or offset per room.
- **Occlusion:** in a tilted 3D view, walls may hide the player. Options: fade walls near the camera with a shader, raycast from camera to player and hide what it hits, or design levels with low walls.

### 11.6. SpringArm3D

For a third-person camera that must not clip through walls, use `SpringArm3D`. It casts a shape along its local **-Z** direction and shortens the camera offset when it detects an obstruction. Put the `Camera3D` under the arm (commonly under a pivot); configure the collision mask and margin for your level. It is less useful for a fixed top-down tilt, but common for over-the-shoulder cameras.

### 11.7. Multiple cameras and viewports

- **Switch cameras:** call `make_current()` on the one you want.
- **Split screen / minimap:** use a `SubViewport` containing its own camera and display it through a `SubViewportContainer` or as a texture.
- **Cutscenes:** animate a dedicated camera with an AnimationPlayer, then switch to it.

### 11.8. Pitfalls

1. **No current camera**, which gives a gray screen. Check the `Current` property.
2. **Camera parented to the player with a rotating player**, so the view spins with every turn. Use a separate rig that copies only position.
3. **Framerate-dependent lerp** (`lerp(a, b, 0.1)`) feels different at different FPS.
4. **Near plane too small**, causing flickering surfaces in the distance.
5. **Shaking the rig**, which breaks the follow.
6. **Forgetting forward is -Z** when placing a camera "behind" something.

---

<a id="12-raycasting"></a>
## 12. Raycasting

Companion to the primer section. A raycast asks the physics world: "if I shoot an invisible line from A to B, what does it hit first?" It is the tool behind line of sight, ground detection, mouse picking, hitscan weapons, and interaction prompts. Shortcuts are macOS first, then Windows/Linux.

Related notes: [enemy line of sight](#10-ai) and [procedural foot placement](040_animation.md#14-procedural-animation).

---

### 12.1. The concept

A **ray** is a line with a start point and an end point (or a direction and length). The physics engine checks every collider along that line and tells you about the **first** one hit: where, which object, and which way its surface faces.

Unreal equivalent: **Line Trace by Channel**. Godot uses **collision layers and masks** instead: a collider belongs to one or more numbered layers, while a query mask selects the layers it can detect. For example, a mask containing only layer 3 ignores objects on all other layers. The bit-mask examples below show how to combine layer bits; readable layer names can be configured under Project Settings.

---

### 12.2. Two ways to raycast

| Approach | What it is | Use when |
|---|---|---|
| **RayCast3D / RayCast2D node** | A node that casts every physics frame automatically | A ray that is always there: ground check, forward feeler, interaction reach |
| **Direct space state query** | Code that casts once, on demand | One-off casts: shooting, mouse picking, line-of-sight checks |

Choose the node when you want to *look at a result every frame*, and the query when you want to *ask a question occasionally*.

---

### 12.3. The RayCast node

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

### 12.4. Querying the physics space directly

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

### 12.5. Bit masks explained

Collision layers/masks are stored as a number whose binary digits are on/off switches. Layer 1 is bit 0, layer 2 is bit 1, and so on.

```gdscript
query.collision_mask = 1          # layer 1 only        (0b0001)
query.collision_mask = 1 << 2     # layer 3 only        (0b0100)
query.collision_mask = (1 << 0) | (1 << 3)   # layers 1 and 4
```

`1 << 2` means "shift the 1 two places left", producing binary `100` (= 4), which is layer 3. Naming your layers in **Project Settings -> Layer Names -> 3D Physics** makes the editor dropdowns readable. It does not change the numbers in code, so comment which layer you mean.

---

### 12.6. Mouse picking: ray from the camera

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

### 12.7. Common uses

**Ground check / stepping:** a short downward ray under the feet. (`CharacterBody3D.is_on_floor()` already covers the basic case; use rays for slope info or ledge detection.)

**Line of sight (see the AI section):** cast from the enemy's eyes to the player. If the first hit is the player, they are visible; if it is a wall, they are hidden.

**Interaction prompt:** a forward `RayCast3D` on the player; each frame check `get_collider()`, and show "Press E" if it has an `interact` method.

**Hitscan weapon:** one query on fire; apply damage to `hit.collider`.

**Ledge/wall detection:** a ray forward at head height plus a ray down in front of the feet.

---

### 12.8. Beyond a thin ray

A ray has no thickness, so it slips through gaps a character could not. Alternatives:

| Tool | Shape | Use |
|---|---|---|
| `ShapeCast3D` node | A swept shape (sphere, box) | Thick feelers, character-sized checks, ledge grabs |
| `intersect_shape` query | A shape at one position | "Is anything inside this sphere?" (explosions, area damage) |
| `cast_motion` | A shape moved along a path | "How far can this box move before hitting something?" |

If your "ray" misses things you expected it to hit, try a thin `ShapeCast3D` instead.

---

### 12.9. Common mistakes

1. **Hitting yourself.** Use `exclude` in code or **Exclude Parent** on the node.
2. **Wrong mask.** The ray finds nothing because the target's layer is not in the mask. This is the most common cause of "it doesn't work".
3. **Rays starting inside a collider.** By default, rays starting inside a shape may not report it. Check **Hit From Inside** (node) or `hit_from_inside` (query) when needed.
4. **Querying in `_process`.** Use `_physics_process`.
5. **Wrong space.** The node's Target Position is *local*; query points are *world* space. Use `global_position` for query endpoints.
6. **Forward is -Z.** `Vector3.FORWARD` is `(0, 0, -1)`. `global_basis.z` points *backward*.
7. **Expecting areas to be hit.** `collide_with_areas` is off for queries by default (check your version) and areas need their own layer.
8. **Casting every frame for dozens of enemies.** Space out checks (every 0.1-0.2 s with a Timer).

---

### 12.10. Debugging rays

- **Debug -> Visible Collision Shapes** shows `RayCast` nodes in the running game.
- Print `hit` to see exactly what the Dictionary contains.
- Draw a debug line with a small `MeshInstance3D` or an `ImmediateMesh` while developing.
- Check layers on **both** sides: the ray's mask and the target's layer.

---

