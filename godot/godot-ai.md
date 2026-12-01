# Godot AI (enemies, pathfinding, decisions)

Last reviewed: 2026-12-01

Companion to `godot-primer.md`, `godot-state-machines.md` and `godot-scripting-deep-dive.md`. Assumes Godot 4.x.

## 1. What "AI" means in a game

Game AI is not machine learning. It is code that makes a character *appear* to decide things. It splits into three separate problems, and keeping them separate keeps your code simple:

1. **Perception:** what does the agent know? (sees the player, hears a noise, was hit)
2. **Decision:** what should it do about that? (chase, attack, flee, patrol)
3. **Action:** how does it do it? (path to a point, play an attack, move with `velocity`)

Unreal equivalent: Behavior Trees + Blackboard + AIPerception + NavMesh. Godot ships only the **navigation** part. Perception and decision-making are built from ordinary nodes, signals and scripts.

## 2. Structure of an enemy

Use composition: small child nodes each doing one job.

```
Enemy (CharacterBody3D)           <- enemy.gd
├── MeshInstance3D
├── CollisionShape3D
├── NavigationAgent3D             <- pathfinding (action)
├── DetectionArea (Area3D)        <- perception: vision radius
│   └── CollisionShape3D
├── StateMachine (Node)           <- decision (see godot-state-machines.md)
│   ├── Patrol
│   ├── Chase
│   └── Attack
└── HealthComponent (Node)
```

The state machine from `godot-state-machines.md` is the simplest and most common decision system. An enemy is the same pattern as the player, with AI input instead of keyboard input.

## 3. Navigation: how an agent finds a path

Obstacle avoidance by hand (steering away from walls) gets complicated quickly. Godot gives you **navigation**:

- **NavigationRegion3D / 2D:** marks the walkable area. It holds a **NavigationMesh** resource: a set of connected polygons describing where agents may walk.
- **Baking:** you generate the mesh from your level geometry. Select the region and click **Bake NavigationMesh** in the toolbar. Re-bake after you change the level.
- **NavigationAgent3D / 2D:** a child of your enemy. You give it a target position, it asks the navigation server for a path, and it tells you the next point to walk toward.

Navigation only computes **where to go**. It does not move the character. You still set `velocity` and call `move_and_slide()` yourself.

### Basic chase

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

### Avoidance

Enable **Avoidance** on the agent so a crowd of enemies steers around each other. When avoidance is enabled, provide the desired movement with `agent.velocity`; connect `velocity_computed(safe_velocity)` and use that safe velocity for the body's movement. It is a steering adjustment, not a replacement for `move_and_slide()`. Add it only when you see enemies clumping.

### Useful agent properties

- `path_desired_distance`: how close to a waypoint counts as reached.
- `target_desired_distance`: how close to the final target counts as arrived (use your attack range).
- `radius` / `height`: agent size, must match what you baked the mesh for.
- **Navigation Layers:** let different enemy types use different walkable areas (e.g. flying vs ground).

### Baking tips

- Set the **agent radius and height** in the NavigationMesh to match your enemy's collider, otherwise enemies clip walls or refuse to go through doorways.
- **Debug → Visible Navigation** shows the baked mesh at runtime. Check it first whenever an enemy will not move.
- **Dynamic obstacles** (doors, moving walls) need `NavigationObstacle3D` or a re-bake.
- In 2D the same idea applies with `NavigationRegion2D` and `NavigationPolygon`.

## 4. Perception

### Vision radius with an Area3D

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

### Line of sight with a raycast

A radius sees through walls. To require a clear view, cast a ray from the enemy to the player and check what it hits first.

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

### Field of view (a cone)

Combine the radius with an angle check so enemies do not see behind themselves:

```gdscript
var to_target := (target.global_position - global_position).normalized()
var forward := -global_transform.basis.z          # forward is -Z in Godot
var sees_in_cone := forward.dot(to_target) > cos(deg_to_rad(60.0))   # 120 degree cone
```

`dot` of two unit vectors is 1 when they point the same way, 0 when perpendicular, -1 when opposite. Comparing against `cos(half_angle)` tests whether the target is within that angle.

### Hearing and memory

- **Hearing:** emit a signal or call a method on enemies in a group when a noise happens (a gunshot), passing the position. Enemies within range go investigate.
- **Memory:** store `last_known_position` when the player is lost, and go there before giving up. This is what makes AI feel believable, and it costs a single `Vector3` variable.
- **Alert timers:** use a `Timer` node or `await get_tree().create_timer(3.0).timeout` for "lose interest after 3 seconds".

## 5. Decision-making patterns

### Finite state machine (start here)

Patrol → Chase → Attack → (Return). Each state has `enter`, `exit` and `physics_update` as in `godot-state-machines.md`. Transitions come from perception:

| From | Condition | To |
|---|---|---|
| Patrol | player seen | Chase |
| Chase | within attack range | Attack |
| Chase | player lost for 3 s | Patrol |
| Attack | out of range | Chase |
| any | health <= 0 | Dead |

For most action games this is enough. Prefer it until it visibly hurts.

### Behavior trees

A tree of tasks evaluated top to bottom: **Selector** (try children until one succeeds), **Sequence** (run children until one fails), plus condition and action leaves. They scale better than state machines when behavior gets complex, because you compose small tasks instead of drawing a web of transitions. Godot has no built-in behavior tree, but addons exist (search the Asset Library for "behavior tree", e.g. LimboAI or Beehave). Read an addon's code and check it supports your Godot version before depending on it.

### Utility AI and GOAP

- **Utility AI:** score every possible action with a formula (hunger, distance, danger) and do the highest. Good for emergent, simulation-like behavior.
- **GOAP (Goal-Oriented Action Planning):** the agent is given goals and a set of actions with preconditions and effects, and plans a sequence. Powerful and heavier; rarely needed for a first game.

Start with a state machine, move to a behavior tree if it gets tangled, and treat the rest as advanced.

## 6. Patrol and wandering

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

## 7. Combat behavior

- **Attack range vs chase range:** two different numbers. Stop moving and attack inside the first; start chasing inside the second.
- **Cooldowns:** a `Timer` node (`one_shot = true`) or a float counting down by `delta`. Without cooldowns, enemies attack every frame.
- **Telegraphing:** a short wind-up animation before the hit gives the player time to react. Drive it with an AnimationPlayer call-method track that enables a hitbox (see `godot-animation.md`).
- **Hitboxes and hurtboxes:** an `Area3D` that deals damage (hitbox) and an `Area3D` that receives it (hurtbox). On overlap, call `take_damage()` if the other object `has_method("take_damage")`.
- **Reaction delay:** wait 0.2-0.4 s after noticing the player before acting. Instant reactions feel robotic and unfair.
- **Don't let every enemy attack at once.** A simple "attack token" held by a manager autoload lets only 1-2 enemies attack at a time, which feels far better than a swarm.

## 8. Making AI feel good

- **Imperfection:** random small delays, occasional misses and slightly slower speed than the player.
- **Readable states:** a color change, an exclamation mark `Sprite3D`, or a sound when an enemy notices you. Players need to understand why the AI acts.
- **Fairness:** let the player see danger before it hits them.
- **Difficulty by tuning:** expose `speed`, `reaction_time`, `damage` and `sight_range` as `@export` variables or in an EnemyStats resource (see Resources in the primer). Different enemies become different `.tres` files, not different code.

## 9. Performance

- **Don't repath every frame.** Use a repath timer, ideally with a small random offset per enemy so they don't all repath on the same frame.
- **Stagger expensive checks** (line of sight) across frames.
- **Disable far-away enemies:** `VisibleOnScreenNotifier3D` or a distance check lets you call `set_physics_process(false)`.
- **Prefer `Area3D` overlaps over raycasting** every frame for simple detection; raycast only to confirm.
- Profile before optimizing; a few dozen navigation agents are fine.

## 10. Debugging AI

- **Debug → Visible Navigation** to see the mesh and agent paths. Debug → Visible Collision Shapes to see detection areas.
- **Print the current state** in a `Label3D` above the enemy while developing.
- Enable the navigation agent's **Debug Enabled** property to draw its path.
- **Common failure:** the enemy does not move. Check, in order: navigation mesh baked? agent radius fits the corridor? target on the navigation mesh? `move_and_slide()` actually called? navigation map ready (wait one physics frame)?

## 11. Common pitfalls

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

## Related notes

- [State machines](godot-state-machines.md) — implementing AI decisions as states.
- [Raycasting](godot-raycasting.md) — physics queries and line-of-sight details.
- [Animation](godot-animation.md) — telegraphs and hit timing.
- [Resources](godot-resources.md) — reusable enemy stats.
