# Godot Documentation — Merged Reference

## Table of Contents

1. [Overview and Source Index](#1-overview-and-source-index)
2. [Ai](#2-ai)
3. [Animation](#3-animation)
4. [Audio](#4-audio)
5. [Camera](#5-camera)
6. [Coroutines Tweening](#6-coroutines-tweening)
7. [Gameflow](#7-gameflow)
8. [Primer](#8-primer)
9. [Procedural Animation](#9-procedural-animation)
10. [Project Structure](#10-project-structure)
11. [Raycasting](#11-raycasting)
12. [Resources](#12-resources)
13. [Save Load Export](#13-save-load-export)
14. [Scripting Deep Dive](#14-scripting-deep-dive)
15. [State Machines](#15-state-machines)
16. [Terrain](#16-terrain)
17. [Tips](#17-tips)
18. [Ui](#18-ui)
19. [Vfx](#19-vfx)

---

<a id="1-overview-and-source-index"></a>
## 1. Overview and Source Index

*Source: `README.md`*

## Godot notes index

Written for Godot 4.x · Last reviewed: 2026-12-01

### Suggested reading order

Start with the primer, then learn GDScript and project organization. Add focused systems as needed; gameflow and save/export help turn systems into a shippable game.

1. [Primer](godot-primer.md)
2. [Scripting deep dive](godot-scripting-deep-dive.md)
3. [Project structure](godot-project-structure.md)
4. [Tips](godot-tips.md)
5. [State machines](godot-state-machines.md)
6. [Animation](godot-animation.md) and [coroutines/tweening](godot-coroutines-tweening.md)
7. [UI](godot-ui.md), [audio](godot-audio.md), and [camera](godot-camera.md)
8. [Raycasting](godot-raycasting.md), [AI](godot-ai.md), and [procedural animation](godot-procedural-animation.md)
9. [VFX](godot-vfx.md), [terrain](godot-terrain.md), and [resources](godot-resources.md)
10. [Gameflow](godot-gameflow.md) and [save/load/export](godot-save-load-export.md)

### Files

- [Primer](godot-primer.md) — editor, scenes, nodes, and Godot fundamentals.
- [Scripting deep dive](godot-scripting-deep-dive.md) — GDScript patterns and language features.
- [Tips](godot-tips.md) — practical workflow and debugging notes.
- [State machines](godot-state-machines.md) — organize gameplay behavior into explicit states.
- [Animation](godot-animation.md) — sprites, AnimationPlayer, AnimationTree, and authored motion.
- [Camera](godot-camera.md) — camera setup and follow behavior.
- [UI](godot-ui.md) — controls, layout, and interface patterns.
- [Save/load/export](godot-save-load-export.md) — persistence and platform exports.
- [AI](godot-ai.md) — perception, navigation, and enemy decisions.
- [Gameflow](godot-gameflow.md) — menus, levels, pause, loading, and transitions.
- [Coroutines/tweening](godot-coroutines-tweening.md) — awaits, timers, tweens, and frame-rate-independent smoothing.
- [Procedural animation](godot-procedural-animation.md) — code-driven skeletal and character motion.
- [Raycasting](godot-raycasting.md) — physics queries, picking, and shape casts.
- [Terrain](godot-terrain.md) — terrain workflows and compatibility notes.
- [Audio](godot-audio.md) — players, buses, spatial sound, and music.
- [VFX](godot-vfx.md) — visual effects, particles, and hit-stop.
- [Resources](godot-resources.md) — reusable data and asset references.
- [Project structure](godot-project-structure.md) — folders, scenes, raw assets, and version control.

---

<a id="2-ai"></a>
## 2. Ai

*Source: `godot-ai.md`*

## Godot AI (enemies, pathfinding, decisions)

Last reviewed: 2026-12-01

Companion to `godot-primer.md`, `godot-state-machines.md` and `godot-scripting-deep-dive.md`. Assumes Godot 4.x.

### 1. What "AI" means in a game

Game AI is not machine learning. It is code that makes a character *appear* to decide things. It splits into three separate problems, and keeping them separate keeps your code simple:

1. **Perception:** what does the agent know? (sees the player, hears a noise, was hit)
2. **Decision:** what should it do about that? (chase, attack, flee, patrol)
3. **Action:** how does it do it? (path to a point, play an attack, move with `velocity`)

Unreal equivalent: Behavior Trees + Blackboard + AIPerception + NavMesh. Godot ships only the **navigation** part. Perception and decision-making are built from ordinary nodes, signals and scripts.

### 2. Structure of an enemy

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

### 3. Navigation: how an agent finds a path

Obstacle avoidance by hand (steering away from walls) gets complicated quickly. Godot gives you **navigation**:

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

### 4. Perception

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

### 5. Decision-making patterns

#### Finite state machine (start here)

Patrol → Chase → Attack → (Return). Each state has `enter`, `exit` and `physics_update` as in `godot-state-machines.md`. Transitions come from perception:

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

### 6. Patrol and wandering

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

### 7. Combat behavior

- **Attack range vs chase range:** two different numbers. Stop moving and attack inside the first; start chasing inside the second.
- **Cooldowns:** a `Timer` node (`one_shot = true`) or a float counting down by `delta`. Without cooldowns, enemies attack every frame.
- **Telegraphing:** a short wind-up animation before the hit gives the player time to react. Drive it with an AnimationPlayer call-method track that enables a hitbox (see `godot-animation.md`).
- **Hitboxes and hurtboxes:** an `Area3D` that deals damage (hitbox) and an `Area3D` that receives it (hurtbox). On overlap, call `take_damage()` if the other object `has_method("take_damage")`.
- **Reaction delay:** wait 0.2-0.4 s after noticing the player before acting. Instant reactions feel robotic and unfair.
- **Don't let every enemy attack at once.** A simple "attack token" held by a manager autoload lets only 1-2 enemies attack at a time, which feels far better than a swarm.

### 8. Making AI feel good

- **Imperfection:** random small delays, occasional misses and slightly slower speed than the player.
- **Readable states:** a color change, an exclamation mark `Sprite3D`, or a sound when an enemy notices you. Players need to understand why the AI acts.
- **Fairness:** let the player see danger before it hits them.
- **Difficulty by tuning:** expose `speed`, `reaction_time`, `damage` and `sight_range` as `@export` variables or in an EnemyStats resource (see Resources in the primer). Different enemies become different `.tres` files, not different code.

### 9. Performance

- **Don't repath every frame.** Use a repath timer, ideally with a small random offset per enemy so they don't all repath on the same frame.
- **Stagger expensive checks** (line of sight) across frames.
- **Disable far-away enemies:** `VisibleOnScreenNotifier3D` or a distance check lets you call `set_physics_process(false)`.
- **Prefer `Area3D` overlaps over raycasting** every frame for simple detection; raycast only to confirm.
- Profile before optimizing; a few dozen navigation agents are fine.

### 10. Debugging AI

- **Debug → Visible Navigation** to see the mesh and agent paths. Debug → Visible Collision Shapes to see detection areas.
- **Print the current state** in a `Label3D` above the enemy while developing.
- Enable the navigation agent's **Debug Enabled** property to draw its path.
- **Common failure:** the enemy does not move. Check, in order: navigation mesh baked? agent radius fits the corridor? target on the navigation mesh? `move_and_slide()` actually called? navigation map ready (wait one physics frame)?

### 11. Common pitfalls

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

- [State machines](godot-state-machines.md) — implementing AI decisions as states.
- [Raycasting](godot-raycasting.md) — physics queries and line-of-sight details.
- [Animation](godot-animation.md) — telegraphs and hit timing.
- [Resources](godot-resources.md) — reusable enemy stats.

---

<a id="3-animation"></a>
## 3. Animation

*Source: `godot-animation.md`*

## Godot Animation

Last reviewed: 2026-12-01

### Related notes

- [Godot primer](godot-primer.md) — node and scene fundamentals.
- [Godot state machines](godot-state-machines.md) — gameplay state patterns.
- [GDScript deep dive](godot-scripting-deep-dive.md) — callbacks and `await`.

### 1. The four tools and when to use each

| Tool | What it is | Use for |
|---|---|---|
| `AnimatedSprite2D` | Plays a list of frames | Simple 2D flipbook animation |
| `AnimationPlayer` | Timeline that can animate **any property** of any node | Cutscenes, UI, doors, skeletal animation, anything |
| `AnimationTree` | Blends and switches between `AnimationPlayer` animations | Character locomotion |
| `Tween` | Code-driven, one-shot property animation | Juice: pop, fade, shake, slide |

Unreal equivalents: Flipbook, Sequencer/Animation assets, Animation Blueprint, and Timelines/Interp nodes.

### 2. AnimatedSprite2D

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

### 3. AnimationPlayer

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

- **`RESET` animation:** a special animation storing default values. Godot uses it to restore the node state in the editor so scrubbing doesn't leave things in a modified state.
- **Animation libraries:** group animations by name, useful when sharing sets across characters.
- **Easing and interpolation:** each track has an interpolation mode (nearest, linear, cubic) and per-key easing curves.
- **Root motion:** available for 3D in AnimationTree if your animations move the character.

### 4. AnimationTree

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

`travel()` requests a destination using the state machine graph and its transitions; conditions can be exposed as named booleans at `parameters/conditions/<name>`. For transition-condition behavior and state-graph design, see [Godot state machines](godot-state-machines.md).

#### State machines: code vs AnimationTree

Keep **gameplay logic** in code and use the AnimationTree for **presentation**. See [Godot state machines](godot-state-machines.md) for gameplay-state design.

### 5. Tweens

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

### 6. 2D skeletal and 3D notes

- **2D cutout animation:** `Skeleton2D` + `Bone2D` + `Polygon2D`, keyed in AnimationPlayer.
- **3D models:** import `.glb`/`.gltf`. Animations arrive inside the imported scene; use **Open as Editable Children** or **New Inherited Scene** to add your own nodes. Set loop mode on the clips in the Import dock (they often import non-looping).
- **Mixamo / retargeting:** Godot 4 supports bone retargeting through the import settings with a `SkeletonProfileHumanoid`.

### 7. Common pitfalls

1. **AnimationTree not active**, so nothing animates.
2. **Animation fights your code.** If an animation keys `position` and your script also sets it, the last writer wins each frame. Animate a child node (e.g. the mesh) instead of the physics body.
3. **Looping imported clips** not set to loop in the Import dock.
4. **Animating a property on a node that was renamed or moved.** Track paths are text; renaming breaks them silently.
5. **Calling `play()` with a missing name** gives an error only at runtime.
6. **Tweens stacking** because a new one is created every frame or input.
7. **Animating physics bodies directly** can bypass collision. Move bodies with `velocity` and `move_and_slide()`.

---

<a id="4-audio"></a>
## 4. Audio

*Source: `godot-audio.md`*

## Godot Audio

Companion to `godot-primer.md`. Covers playing sounds, music, the mixing system and common patterns. Unreal equivalents: Sound Cue/MetaSounds, Sound Class/Submix, Attenuation. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Godot 4.x; verify version-specific APIs against the docs)


**Default shortcuts:** macOS first: **Cmd+R** runs the current scene; Windows/Linux: **F6**. To run the project, use **Cmd+B** on macOS or **F5** on Windows/Linux. These are Godot 4.x editor defaults; check Editor > Editor Settings > Shortcuts if customized. See [Godot’s default key mapping](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [running the current scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html).

Related notes: [coroutines and tweening](godot-coroutines-tweening.md), [animation-synced sound](godot-animation.md), and [saving settings](godot-save-load-export.md).

---

### 1. The three layers

1. **Audio files** (`AudioStream` resources): the sound data.
2. **Players** (nodes): play a stream.
3. **Buses** (mixer): where sound is routed, with volume and effects.

---

### 2. Importing audio

| Format | Use |
|---|---|
| **WAV** | Short sound effects: uncompressed, instant playback, big files |
| **OGG Vorbis** | Music and long sounds: compressed, streamed |
| **MP3** | Supported, but OGG is preferred (looping is cleaner) |

Select a file in the FileSystem dock, open the **Import** tab to set **Loop** (for music/ambience) and press **Reimport**. Without Loop checked, `play()` plays once.

Keep SFX in `res://audio/sfx/` and music in `res://audio/music/` (see `godot-project-structure.md`).

---

### 3. The player nodes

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

### 4. Positional audio (2D/3D)

`AudioStreamPlayer3D` simulates distance:

- **Unit Size / Max Distance:** how quickly it fades and where it cuts off.
- **Attenuation Model:** how volume falls with distance (inverse, inverse-square, logarithmic, disabled).
- **Panning:** left/right placement is based on the position relative to the active **`AudioListener3D`**. By default the listener is the current `Camera3D`. For a tilted top-down game, the camera is far from the action, so sounds may feel faint or poorly panned. Add an `AudioListener3D` on or near the player and call `make_current()` so distance is measured from the character.

---

### 5. Buses: the mixer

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

### 6. A simple audio manager (autoload)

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
Register it in Project Settings -> Globals (Autoload) as `Audio`. (See `godot-gameflow.md`.)

---

### 7. Making repeated sounds less repetitive

The same sample over and over sounds fake. Use **`AudioStreamRandomizer`** (a resource): add several streams, set random pitch and volume ranges, assign it as a player's Stream. Each `play()` picks a variation. Or do it in code:

```gdscript
func randomize_pitch(player: AudioStreamPlayer) -> void:
	player.pitch_scale = randf_range(0.92, 1.08)
```

---

### 8. Music

- Use an `AudioStreamPlayer` on the **Music** bus with a looping OGG.
- **Crossfade** between tracks with a Tween (see `godot-coroutines-tweening.md`): fade the old player's `volume_db` to -80 while fading the new one up.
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

### 9. Syncing sound to animation

- Add an **audio track** or **Call Method track** in `AnimationPlayer` so footsteps trigger on the exact frame the foot lands (see `godot-animation.md`).
- Or emit a signal from an animation call and play the sound in a script.

---

### 10. Procedural and generated audio

`AudioStreamGenerator` + `AudioStreamGeneratorPlayback` let you push audio samples from code (synth tones, procedural effects). Advanced and rarely needed at first. `AudioEffectSpectrumAnalyzer` on a bus lets visuals react to music.

---

### 11. Platform notes

- **Web export:** browsers block audio until the user interacts (click/key). Show a "Click to start" screen.
- **macOS:** if no sound plays, check the system output device and that the project's audio driver isn't set to Dummy (Project Settings -> Audio -> Driver).
- **Latency:** the output latency setting trades crackling against delay; defaults are fine for most games.

---

### 12. Common mistakes

1. **Forgetting Loop in Import** and music stops.
2. **Sound cut off** when the emitter is freed. Use a spawned one-shot player or autoload.
3. **Linear volume math on dB.** Use `linear_to_db`.
4. **Everything on Master**, so settings sliders cannot separate music and SFX.
5. **Overlap not allowed** (Max Polyphony 1), so rapid sounds restart.
6. **3D audio inaudible** because the listener (camera) is far away. Use an `AudioListener3D` near the player.
7. **Using WAV for long music** (huge files) or OGG for tiny frequent SFX (slight decode cost). Follow the table in section 2.
8. **Clipping.** Add a Limiter on Master.
9. **Web audio silent** until a click.

---

### 13. Suggested setup

- Buses: Master -> Music, SFX, UI, Ambience.
- Limiter on Master, Reverb on SFX as needed.
- An `Audio` autoload with `play_sfx()` and a music crossfade.
- Volume sliders in the settings menu wired to bus volumes and saved (see `godot-save-load-export.md`).

---

<a id="5-camera"></a>
## 5. Camera

*Source: `godot-camera.md`*

## Godot Cameras (with a tilted top-down focus)

Last reviewed: 2026-12-01

### Related notes

- [Godot primer](godot-primer.md) — 2D vs. 3D and coordinate conventions.
- [Godot animation](godot-animation.md) — AnimationPlayer and Tween camera effects.
- [Godot procedural animation](godot-procedural-animation.md) — procedural motion and effects.

### 1. Camera basics

A camera is a node: `Camera2D` or `Camera3D`. The game renders what the **current** camera sees. Only one camera per viewport is current at a time; call `make_current()` to switch to another camera (or enable the desired `Camera2D`).

Since a camera is a node, **parenting decides how it follows**:

- Child of the player: moves and rotates rigidly with it.
- Sibling: independent, and you control it with code.

Unreal equivalent: CameraComponent plus a SpringArm, but with no PlayerCameraManager. You compose behavior yourself.

### 2. Camera3D properties

- **Projection:**
  - *Perspective:* things shrink with distance. Controlled by `fov` (field of view, vertical by default).
  - *Orthogonal:* no perspective; parallel lines stay parallel. Controlled by `size`. Common for isometric and strategy looks.
  - *Frustum:* off-center perspective, for special effects.
- **Near / Far:** clipping distances. Anything closer than near or farther than far is not drawn. Keep near as large as you can (e.g. 0.1 not 0.001) to avoid depth precision artifacts (z-fighting).
- **Cull Mask:** which visual layers this camera renders (useful for minimaps).
- **Environment / Attributes:** per-camera environment overrides and depth of field.

### 3. Building the tilted top-down camera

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

### 4. Camera2D

In 2D, add a `Camera2D` as a child of the player and it follows automatically. Key properties:

- **Zoom:** `Vector2(2, 2)` is 2x magnification (larger = closer).
- **Position smoothing:** enable `position_smoothing_enabled` and tune `position_smoothing_speed` for built-in follow smoothing.
- **Drag margins:** a dead zone where the target can move without the camera moving.
- **Limits:** set `limit_left`, `limit_right`, `limit_top`, and `limit_bottom` to constrain the camera to level bounds; enable `limit_enabled`.
- **Pixel art tip:** set the project's stretch mode to `canvas_items` or `viewport` and use integer zoom to avoid shimmering pixels.

### 5. Effects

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

### 6. SpringArm3D

For a third-person camera that must not clip through walls, use `SpringArm3D`. It casts a shape along its local **-Z** direction and shortens the camera offset when it detects an obstruction. Put the `Camera3D` under the arm (commonly under a pivot); configure the collision mask and margin for your level. It is less useful for a fixed top-down tilt, but common for over-the-shoulder cameras.

### 7. Multiple cameras and viewports

- **Switch cameras:** call `make_current()` on the one you want.
- **Split screen / minimap:** use a `SubViewport` containing its own camera and display it through a `SubViewportContainer` or as a texture.
- **Cutscenes:** animate a dedicated camera with an AnimationPlayer, then switch to it.

### 8. Pitfalls

1. **No current camera**, which gives a gray screen. Check the `Current` property.
2. **Camera parented to the player with a rotating player**, so the view spins with every turn. Use a separate rig that copies only position.
3. **Framerate-dependent lerp** (`lerp(a, b, 0.1)`) feels different at different FPS.
4. **Near plane too small**, causing flickering surfaces in the distance.
5. **Shaking the rig**, which breaks the follow.
6. **Forgetting forward is -Z** when placing a camera "behind" something.

---

<a id="6-coroutines-tweening"></a>
## 6. Coroutines Tweening

*Source: `godot-coroutines-tweening.md`*

## Godot Coroutines, Timeline Equivalents and Tweening

Companion to `godot-primer.md` and `godot-scripting-deep-dive.md`. This covers how to do things *over time*: waiting, sequencing, and animating values. If you come from Unreal this is the equivalent of the **Delay** node, **Timelines** and **Lerp/Curve** workflows. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Godot 4.x; verify version-specific APIs against the docs)


**Default shortcuts:** macOS first: **Cmd+R** runs the current scene; Windows/Linux: **F6**. To run the project, use **Cmd+B** on macOS or **F5** on Windows/Linux. These are Godot 4.x editor defaults; check Editor > Editor Settings > Shortcuts if customized. See [Godot’s default key mapping](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [running the current scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html).

Related notes: [authored animation timelines](godot-animation.md), [VFX recipes](godot-vfx.md), [audio crossfades](godot-audio.md), and [camera smoothing](godot-camera.md).

---

### 1. The problem

Game code runs once per frame. Anything that should take time ("flash red for 0.2 s, then fade out") has to be spread across frames. There are four main tools in Godot:

| Need | Tool |
|---|---|
| Wait, then continue a function | `await` (coroutine) |
| Run something repeatedly or after a delay, as a node | `Timer` node |
| Animate a value or property from A to B in code | `Tween` |
| Authored, editable, multi-track timeline | `AnimationPlayer` |

---

### 2. Coroutines with `await`

A **coroutine** is a function that can pause in the middle and resume later, without freezing the game. In GDScript, any function containing `await` becomes one.

```gdscript
func flash_and_hide() -> void:
	modulate = Color.RED
	await get_tree().create_timer(0.2).timeout
	modulate = Color.WHITE
	await get_tree().create_timer(1.0).timeout
	hide()
```

**What happens:** at `await`, the function stops and hands control back to the engine. The game keeps running. When the signal fires (the timer's `timeout`), the function resumes on the next line. Unreal equivalent: **Delay**, but you can wait on *anything*.

#### What can you await?

Anything that is a **signal** (or another coroutine). `await` is only valid inside a function, so each line below would sit in a function body; they are listed together for reference:
```gdscript
func await_examples() -> void:
	await get_tree().create_timer(0.5).timeout     # a one-shot timer
	await animation_player.animation_finished      # an animation ending
	await tween.finished                           # a tween ending
	await get_tree().process_frame                 # next frame
	await get_tree().physics_frame                 # next physics tick
	await button.pressed                           # a UI click
	await some_function()                          # another coroutine
```

`get_tree().create_timer(seconds, process_always, process_in_physics, ignore_time_scale)` makes a lightweight one-shot timer that cleans itself up. Defaults are `true, false, false`:
- `process_always = true`: keep counting while the SceneTree is paused. Set `false` to pause this timer with the tree.
- `process_in_physics = false`: update on process frames. Set `true` to emit at the end of a physics frame.
- `ignore_time_scale = false`: normal default means `Engine.time_scale` affects its countdown. Set `true` to count real elapsed time regardless of game speed.

For example, `create_timer(2.0, false, true, true)` waits two real seconds, pauses with the tree, and checks completion on physics frames. Usually you can use the shorter default call; use named comments or explicit arguments when a timing behavior matters.

#### Getting a value back

If the signal carries data, `await` returns it:
```gdscript
func ask_player() -> void:
	var result = await dialog.choice_made   # whatever the signal emitted
	print("Player chose ", result)
```

#### Calling a coroutine

```gdscript
func caller() -> void:
	flash_and_hide()          # starts it; does NOT wait, the caller continues immediately
	await flash_and_hide()    # waits until it fully finishes
```
This surprises people: **forgetting `await` on the call means the caller runs on while the coroutine is still in progress.** Use `await` when order matters.

#### Dangers of coroutines

1. **The node is freed while waiting.** If the node is deleted during the wait, the function resumes on a dead object or is simply dropped. Check `is_instance_valid(self)` after long awaits if the node might disappear. (Godot cancels the continuation if the *object* is freed, but any other references you hold may be stale.)
2. **Overlapping runs.** Calling `flash_and_hide()` twice quickly runs two copies interleaved. Guard with a flag, or use a Tween you can kill (see below).
3. **Pausing and time scale.** By default a SceneTree timer processes while the tree is paused and is affected by `Engine.time_scale`. Set the second argument (`process_always`) to `false` to pause with the tree; use the fourth (`ignore_time_scale`) to opt out of time scaling. These are different settings.
4. **Hard to cancel.** There is no built-in "stop this coroutine". If you need cancellation, use a Tween or a state variable.

---

### 3. The Timer node

A `Timer` is a node that counts down and emits `timeout`.

- **Wait Time:** seconds.
- **One Shot:** off = repeats forever; on = fires once.
- **Autostart:** starts when the scene loads.

```gdscript
@onready var cooldown: Timer = $AttackCooldown

func attack() -> void:
	if not cooldown.is_stopped():
		return
	do_attack()
	cooldown.start()
```

Use a Timer rather than `await create_timer` when you need to **inspect or cancel** it (`is_stopped()`, `stop()`, `time_left`), see it in the editor, or repeat it. Cooldowns, spawn intervals and AI think-ticks are typical.

---

### 4. Tweens: animating values in code

A **Tween** interpolates a property from its current value to a target over time. It is code-driven, needs no editor setup, and is ideal for UI motion, pickups, hit reactions and polish.

```gdscript
func pop_in() -> void:
	scale = Vector2.ZERO
	var tween := create_tween()
	tween.tween_property(self, "scale", Vector2.ONE, 0.3)
```

Reading it: "over 0.3 s, change this node's `scale` to `Vector2.ONE`." The property is named by a **string** (`"scale"`); use `"position:x"` to target one component.

#### Easing and transitions

By default movement is linear (robotic). Two settings shape the feel:

- **Transition (`TRANS_*`)**: the curve family: `SINE`, `QUAD`, `CUBIC`, `BACK` (overshoots), `ELASTIC` (springy), `BOUNCE`.
- **Ease (`EASE_*`)**: where the curve applies: `EASE_IN` (slow start), `EASE_OUT` (slow end), `EASE_IN_OUT`.

```gdscript
func pop_in_springy() -> void:
	var tween := create_tween()
	tween.set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)
	tween.tween_property(self, "scale", Vector2.ONE, 0.35)
```
`BACK` + `EASE_OUT` gives a satisfying overshoot-and-settle for popups. `EASE_OUT` is a good default for things that arrive; `EASE_IN` for things that leave.

#### Sequencing and parallel

Steps run **one after another** by default:
```gdscript
func float_up_and_vanish() -> void:
	var t := create_tween()
	t.tween_property(self, "position:y", -20.0, 0.2).as_relative()
	t.tween_property(self, "modulate:a", 0.0, 0.3)
	t.tween_callback(queue_free)
```

Run steps **together** with `set_parallel`:
```gdscript
func grow_and_fade() -> void:
	var t := create_tween().set_parallel(true)
	t.tween_property(self, "scale", Vector2(1.5, 1.5), 0.3)
	t.tween_property(self, "modulate:a", 0.0, 0.3)
```
Or mix: `.chain()` starts a new sequential step after a parallel group; `.parallel()` makes one single step run alongside the previous.

Other helpers:
- `tween_interval(sec)`: a pause in the sequence.
- `tween_callback(callable)`: call a function at that point.
- `tween_method(callable, from, to, sec)`: call a function with an interpolated value each frame. Use it for anything that is not a plain property (e.g. a shader parameter via a setter).
- `set_loops(n)`: repeat; `set_loops()` loops forever.
- `as_relative()`: treat the target as an offset from the current value.
- `from(value)`: start from a given value instead of the current one.

#### Killing and restarting

A tween keeps running until done. Starting a second tween on the same property causes a fight. The standard pattern:

```gdscript
var _tween: Tween

func show_panel() -> void:
	if _tween:
		_tween.kill()          # stop the old one
	_tween = create_tween()
	_tween.tween_property(self, "modulate:a", 1.0, 0.25)
```

**Tween lifetime and binding:** `create_tween()` called on a `Node` is bound to that node, so it is killed if the node is freed. By contrast, `get_tree().create_tween()` creates a tree-owned tween with no node binding; it can keep running after the initiating node disappears. Bind it explicitly with `tween.bind_node(node)` (or create it from that node) when cleanup should follow a particular node. Choose an unbound tween only when its lifetime should outlast its caller. Pause behavior is separate from binding: tree pause modes determine whether a bound tween continues while paused.

**Tweens are not reusable.** Once finished, create a new one. (This differs from Godot 3's `Tween` *node*, which older tutorials still show. If a tutorial adds a Tween node to the scene, it is for Godot 3.)

#### Pause behavior

By default tweens pause with the tree. `tween.set_pause_mode(Tween.TWEEN_PAUSE_PROCESS)` makes it ignore pause, useful for menu animations.

---

### 5. The Unreal Timeline equivalent

An Unreal **Timeline** is a node with curves that plays over a duration and outputs values you wire to things. Godot has no single identical node; you pick by how much authoring you need.

| Unreal Timeline use | Godot equivalent |
|---|---|
| Float track driving a lerp (door opening) | **Tween** with `tween_property`, or `AnimationPlayer` |
| Custom curve shape | **`Curve` resource** sampled by time, or a Tween with a transition |
| Multi-track sequence (move, light, sound, event) | **`AnimationPlayer`**, which can key any property, call methods and play audio |
| Play / Reverse / Stop controls | `AnimationPlayer.play()`, `play_backwards()`, `stop()`; a Tween can only play forward, so create a new one for reversing |
| Event track | **Call Method Track** in `AnimationPlayer` |

#### Using a `Curve` resource

When you want a hand-drawn shape:
```gdscript
@export var ease_curve: Curve            # edit visually in the Inspector
@export var duration := 1.0              # seconds for the whole move
@export var start := Vector3.ZERO
@export var end := Vector3(0, 2, 0)

var t := 0.0
func _process(delta: float) -> void:
	t = min(t + delta / duration, 1.0)
	var eased := ease_curve.sample(t)     # input 0..1, output is your curve
	position = start.lerp(end, eased)
```
Click the exported Curve in the Inspector and a curve editor opens: drag points, change tangents. `Curve.sample(x)` reads the value at `x`. There is also `Gradient` for color ramps and `Curve2D`/`Curve3D` for paths.

#### Using `AnimationPlayer` as a timeline

It is the closest to Unreal's Timeline: open the Animation panel at the bottom, add tracks for any property of any node, key values, add Call Method keys. It is covered in `godot-animation.md`. Prefer it when a designer-style, visual, repeatable sequence is wanted (cutscene beats, a door with sound and light).

---

### 6. Choosing between them

- **"Do X after N seconds"** -> `await get_tree().create_timer(n).timeout`
- **Cooldown / repeating tick** -> `Timer` node
- **Polish on a value (UI pop, fade, bob, shake)** -> `Tween`
- **Reusable authored sequence with several tracks** -> `AnimationPlayer`
- **Continuous smoothing toward a target** -> `lerp` / `move_toward` in `_process` with `delta`
- **Step-by-step gameplay sequence** (cutscene logic) -> a coroutine chaining `await`s on tweens, animations and signals

#### A combined example
```gdscript
func open_chest() -> void:
	animation_player.play("open")
	await animation_player.animation_finished
	var t := create_tween()
	t.tween_property($Loot, "position:y", 1.0, 0.4).as_relative()
	await t.finished
	Events.loot_revealed.emit(self)
```

---

### 7. Frame-rate independent smoothing

A common mistake is `position = position.lerp(target, 0.1)` every frame. It runs faster on a 144 Hz screen than a 60 Hz one. Use:

```gdscript
func _process(delta: float) -> void:
	position = position.lerp(target, 1.0 - exp(-speed * delta))
```
`speed` around 5-15 feels natural. The `exp` term makes the result the same regardless of frame rate. (See [camera smoothing](godot-camera.md) for its use in a camera.)

---

### 8. Common mistakes

1. **Forgetting `await`** when calling a coroutine whose result you need.
2. **Two tweens on the same property** fighting. Kill the old one first.
3. **Reusing a finished tween.** Create a fresh one.
4. **Unbound tree tweens outliving their owner.** Create a tween from the owning node or call `bind_node()` when freeing that node should stop it.
5. **Following Godot 3 tutorials** that add a Tween node.
6. **Delaying with a long chain of timers** for complex sequences. Use `AnimationPlayer` or a tween chain.
7. **Tween on a node that gets freed.** Fine for node-bound tweens, but callbacks referencing other freed objects will error.
8. **Animating in `_process` what a Tween would do** in two lines.
9. **Pause surprises.** Decide whether UI tweens should ignore pause.
10. **Using the wrong property string.** `"position:x"` works; `"position.x"` does not.

---

<a id="7-gameflow"></a>
## 7. Gameflow

*Source: `godot-gameflow.md`*

## Godot Gameflow and Suggested Gameplay Framework

Companion to [project structure](godot-project-structure.md), the source of truth for the project folder layout, and [state machines](godot-state-machines.md). Assumes Godot 4.x.

Last reviewed: 2026-12-01.

Related notes: [UI and pausing](godot-ui.md), [saving](godot-save-load-export.md), [AI](godot-ai.md), and [project structure](godot-project-structure.md).

### 1. The problem Godot leaves to you

Unreal gives you a ready-made framework: GameMode, GameState, PlayerController, Pawn, PlayerState, HUD, GameInstance. Godot gives you **none of that**. There is only the SceneTree and nodes. This is freeing, but a new project with no structure turns into spaghetti: the player reaches into the HUD, the HUD reaches into the level, everything reaches into everything.

**Gameflow** is the question "how does the game move between states and who owns what?": boot, main menu, loading, playing, paused, game over, next level. This file proposes a small, sturdy framework you can copy, with Unreal equivalents so you can map your existing mental model.

### 2. Unreal to Godot mapping

| Unreal | Godot equivalent |
|---|---|
| GameInstance | An **autoload** (e.g. `Game`) that lives for the whole run |
| GameMode | A script on the **level's root node** (rules for this level) |
| GameState | A node/autoload holding shared match data (score, wave) |
| PlayerController | A separate node/script that turns input into commands (optional) |
| Pawn / Character | The **Player scene** (`CharacterBody3D`) |
| PlayerState | Data on the player or a `Resource` |
| HUD / UMG | A `CanvasLayer` scene (see `godot-ui.md`) |
| Level / Map | A scene (`.tscn`) |
| Subsystems | Autoloads |
| Gameplay Tags | Groups, enums, `StringName` constants |
| Event Dispatchers | Signals |

You do not need all of these. Add a piece only when a real problem asks for it.

### 3. Scenes and the lifecycle of a run

The typical flow of a small game:

```
Boot  ->  Main Menu  ->  (Loading)  ->  Level  ->  Game Over / Victory  ->  Main Menu
                                           ^           |
                                           |-- Pause <-|
```

Each box is a **scene**. Moving between them is a **scene change**. Two ways to do it:

1. **Replace the whole scene:** `get_tree().change_scene_to_file("res://levels/level_01/level_01.tscn")`. Simple and fine for small games. The old scene is freed completely.
2. **A persistent Main scene that swaps children:** a `Main` scene is always loaded and you add or remove the current Level/Menu as its child. This keeps persistent things (HUD, music, transition effects) alive across levels and gives you full control. Recommended once you have more than a couple of screens.

#### Persistent Main scene

For a persistent Main scene, use a root with World, UI, and Transition children as shown in the small scene-tree sketch in section 6. **Put the scene and script in the folder structure from [godot-project-structure.md](godot-project-structure.md), which is the source of truth**; this note explains runtime ownership, not a second directory convention.

Autoloads (Project Settings → Globals):

| Autoload | Role |
|---|---|
| `Game` | Game state machine, scene switching, run data |
| `Events` | Event bus: signals only |
| `Audio` | Music and sound playback |
| `Save` | Save/load (see `godot-save-load-export.md`) |

Keep this list short. Four is plenty for most games.

### 4. The Game autoload: a top-level state machine

The game itself has states, and it is the same pattern as `godot-state-machines.md`, one level up.

```gdscript
# game.gd (autoload named "Game")
extends Node

enum State { BOOT, MENU, LOADING, PLAYING, PAUSED, GAME_OVER }

signal state_changed(old_state: State, new_state: State)

var state: State = State.BOOT

func change_state(new_state: State) -> void:
    if new_state == state:
        return
    var old := state
    state = new_state
    get_tree().paused = (new_state == State.PAUSED)
    state_changed.emit(old, new_state)
```

Other nodes react to `state_changed`. The HUD shows the pause menu when the state becomes `PAUSED`; the audio manager swaps music. Nobody needs a reference to anybody else. Setting `get_tree().paused` in one place avoids the classic bug of the game being paused with no way to unpause (see Pausing in `godot-ui.md`).

### 5. Loading and switching levels

```gdscript
# In Main (main.gd)
@onready var world: Node = $World
var current_level: Node

func load_level(path: String) -> void:
    if current_level:
        current_level.queue_free()          # remove the old level safely
        await current_level.tree_exited     # wait until it is really gone
    var packed: PackedScene = load(path)
    current_level = packed.instantiate()
    world.add_child(current_level)
```

- `PackedScene` is the resource type for a `.tscn` file; `instantiate()` makes a live copy.
- `await current_level.tree_exited` pauses this function until the old level is out of the tree, so two levels never coexist for a frame.
- **Fade transition:** tween an overlay's alpha to 1, switch the level, then tween it back to 0. Use `await` on the tween's `finished` signal.

#### Loading big scenes without freezing

`load()` blocks the game while it reads the file. For large levels use threaded loading: start the request once, then poll it every frame until it is done.

```gdscript
var loading_path := ""

func start_loading(path: String) -> void:
    loading_path = path
    ResourceLoader.load_threaded_request(path)   # starts loading on a background thread

func _process(_delta: float) -> void:
    if loading_path.is_empty():
        return
    var progress := []
    var status := ResourceLoader.load_threaded_get_status(loading_path, progress)
    if status == ResourceLoader.THREAD_LOAD_LOADED:
        var packed := ResourceLoader.load_threaded_get(loading_path) as PackedScene
        loading_path = ""
        # instantiate packed and add it to the tree, as in load_level()
```

`progress[0]` is a 0 to 1 value for a loading bar. You only need this for big levels; skip it in early development.

### 6. The level as GameMode

Each level has a root script that defines *this level's rules*: spawn the player, start waves, detect victory. That replaces Unreal's GameMode.

```
Level1 (Node3D)                  <- level.gd  (the "game mode")
├── Environment (WorldEnvironment, DirectionalLight3D)
├── Geometry (StaticBody3D ...)
├── SpawnPoints (Node3D)
│   └── PlayerStart (Marker3D)
├── Enemies (Node3D)
└── Camera rig
```

```gdscript
# level.gd
extends Node3D

const PLAYER := preload("res://characters/player/player.tscn")

@onready var start: Marker3D = %PlayerStart

func _ready() -> void:
    var player := PLAYER.instantiate()
    add_child(player)
    player.global_position = start.global_position
    player.died.connect(_on_player_died)
    Events.level_started.emit(self)

func _on_player_died() -> void:
    Game.change_state(Game.State.GAME_OVER)
```

This is also the benefit of the **macOS Cmd+R / Windows/Linux F6** run-current-scene workflow: because the level spawns its own player, you can press run on any level and it works in isolation, with no menu needed.

### 7. Communication rules (so it does not become spaghetti)

1. **Call down:** a parent calls functions on its children.
2. **Signal up:** a child announces events; it never references its parent.
3. **Events bus for distant nodes:** things in different scenes (player and HUD) talk through the `Events` autoload.
4. **Data in Resources:** shared, inspectable data (stats, settings) lives in `.tres` files.
5. **Autoloads for services, not for everything:** use them for things that are genuinely global and always present.

```gdscript
# events.gd (autoload named "Events")
extends Node

signal level_started(level: Node)
signal player_health_changed(current: int, maximum: int)
signal enemy_killed(enemy: Node)
signal score_changed(new_score: int)
```

```gdscript
# anywhere: announce
Events.enemy_killed.emit(self)

# anywhere else: listen
Events.enemy_killed.connect(_on_enemy_killed)
```

**Trade-off:** an event bus decouples nodes, but if overused it hides who depends on what. Prefer a direct signal when two nodes are in the same scene; use the bus across scene boundaries.

### 8. Player: input and character separation

For a single-player game, keep input handling inside the Player scene. If you later want AI control, replays or local multiplayer, split it:

- **Input source** (reads keyboard/gamepad, or an AI): produces `move_dir`, `jump_pressed`.
- **Character** (physics body): consumes those values and moves.

That is Unreal's PlayerController/Pawn split, and it is how an enemy can reuse the same movement code as the player (see `godot-ai.md`). Do not build it on day one; build it when you need a second kind of controller.

### 9. Game data and run state

Separate data by lifetime:

| Lifetime | Example | Where |
|---|---|---|
| Forever (across runs) | Settings, unlocks | `ConfigFile` / save file |
| One run | Score, lives, inventory | `Game` autoload or a `RunData` Resource |
| One level | Enemies alive, timer | The level script |
| One object | Health | The node itself |

A `RunData` resource keeps run state in one typed, saveable object:

```gdscript
class_name RunData
extends Resource

@export var score := 0
@export var lives := 3
@export var current_level := 1
```

Start a new run with `Game.run = RunData.new()`, and saving becomes saving one resource (mind the security caveat in `godot-save-load-export.md`).

### 10. Pause, game over, restart

- **Pause:** `get_tree().paused = true`, and set the pause menu's **Process Mode** to *When Paused* so it still runs.
- **Game over:** change `Game` state, show a screen, offer retry or menu.
- **Restart a level:** `get_tree().reload_current_scene()` re-instantiates the current scene from disk, resetting everything in it. If you use a persistent Main scene, call your own `load_level()` with the same path.
- **Quit:** `get_tree().quit()`. On the web this does nothing useful, so hide the button on web builds with `OS.has_feature("web")`.
- **Anything that must survive a reload** (score, progress) must live outside the level: in the `Game` autoload or a saved resource.

### 11. Suggested build order

A sequence that keeps you playable at every step. Do not build the framework before the game.

1. **Player scene** moving and jumping in an empty test level. Run with macOS Cmd+R / Windows/Linux F6.
2. **Camera rig** (`godot-camera.md`).
3. **A level scene** that spawns the player at a `Marker3D`.
4. **A simple HUD** listening to one signal (`godot-ui.md`).
5. **Main menu and a scene change** to the level.
6. **Pause menu** and **game over** with restart.
7. **`Game` autoload** with states, once you have 3+ screens.
8. **`Events` bus**, when a direct reference first feels awkward.
9. **First enemy** with a state machine (`godot-state-machines.md`, `godot-ai.md`).
10. **Save/load** and a test **export** (`godot-save-load-export.md`). Export early to catch problems when they are cheap.
11. **Polish:** animation, audio, screen shake, transitions.

### 12. Where the files go

Do not create a separate gameflow-specific folder scheme. Follow the feature-based layout and explanations in [Godot Project Structure](godot-project-structure.md): keep `main.tscn` in a main-scene feature folder alongside its script; keep level scenes under `levels/`, player and UI scenes in their corresponding feature folders, and globally registered scripts in `autoload/`. `godot-project-structure.md` owns the layout; this note owns the scene lifecycle and responsibilities. Godot does not require these names, so adapt the source-of-truth example consistently rather than maintaining two competing trees.

### 13. Common pitfalls

1. **Building the whole framework first.** Make the character feel good before architecting menus.
2. **Everything in autoloads.** They become a global junk drawer.
3. **Level referencing the HUD (or vice versa) by node path.** Use signals or the event bus.
4. **Run state stored inside the level**, then lost on restart.
5. **Forgetting to unpause** before changing scene, so the next scene starts frozen.
6. **Pause menu also paused** (Process Mode left on Inherit).
7. **Signals connected to autoloads and never disconnected** from freed nodes. Disconnect in `_exit_tree`, or connect with objects that live as long as the autoload.
8. **Relying on node order in the tree** for logic. Use explicit references or groups.
9. **Testing only from the main menu.** Make every level runnable alone with macOS Cmd+R / Windows/Linux F6 so iteration stays fast.
10. **Not exporting until the end.** Paths, case sensitivity and `user://` behave differently in an exported build.

---

<a id="8-primer"></a>
## 8. Primer

*Source: `godot-primer.md`*

## Godot Primer (for someone coming from Unreal)

Last reviewed: 2026-12-01

### Related notes

- [GDScript deep dive](godot-scripting-deep-dive.md) — language, callbacks, signals, and scene instancing.
- [Godot tips](godot-tips.md) — editor workflow and quick reminders.
- [Project structure](godot-project-structure.md) — organizing scenes and files.


I'm assuming Godot 4.x. Everything below is stable across the 4.x versions.

### 1. The core mental model: Nodes, Scenes, the SceneTree

Almost everything in Godot follows from three ideas.

- **Node:** the single building block. A node has a name, a type (e.g. `Sprite2D`, `Camera3D`, `Timer`), properties, and it can have children. There is no Actor/Component split as in Unreal: a "character" is just a node with child nodes (mesh, collider, camera) that each do one job.
- **Scene:** a tree of nodes saved to a file (`.tscn`). A scene can be *instanced* inside another scene, where it appears as a single node. A scene therefore plays the role of both Unreal's Blueprint class (a reusable player, enemy or bullet) and its Level (a world built from instances). Godot makes no distinction: a level is just a scene containing other scenes.
- **SceneTree:** the one live tree of nodes while the game runs. The engine loads your main scene, attaches it under a root node, and every frame walks the tree calling each node's callbacks. A node only "lives" (processes, draws, receives input) while it's inside this tree.

Children inherit their parent's transform (position, rotation and scale), so moving a parent moves everything under it. This is why a character's mesh and collider are children of its body.

Godot has no built-in gameplay framework: no GameMode, PlayerController or Pawn. You build that structure yourself from nodes.

### 2. The editor

- **Scene dock (top-left):** the node tree of the scene you're editing.
- **FileSystem dock (bottom-left):** your project folder. Paths start with `res://`, meaning the project root.
- **Inspector (right):** properties of the selected node.
- **Node dock (tab next to Inspector):** the selected node's signals and groups (both explained in section 5).
- **Center workspace:** switchable between 2D, 3D and Script views. The script editor is built in.
- **Bottom panel:** Output (your `print()` logs), Debugger (errors, profiler), Animation, and so on.

**F5** runs the project's main scene, which you set the first time you press it. **F6** runs the scene you currently have open. Being able to test any scene in isolation is a big part of the Godot workflow.

While the game runs, the Scene dock gains a **Remote** tab showing the live SceneTree. You can inspect and edit running nodes there.

### 3. What's on disk

- **`project.godot`:** project settings, in plain text.
- **`.tscn`:** scenes, in plain text.
- **`.gd`:** GDScript files.
- **`.tres`:** resources (see section 6), in plain text.
- **`.godot/`:** the engine's cache of imported assets. It is regenerated automatically, so it is the one folder to put in `.gitignore`.
- **`*.import`:** files that appear next to assets (a PNG, a GLB) and store their import settings. Commit these.

Since nearly everything is text, Git works well: diffs are readable, and you don't need the binary-asset locking you would in Unreal.

### 4. Scripting

GDScript is Godot's Python-like language. A script is a class that extends a node type, and you attach it to a node to give that node custom behavior. One node can hold one script.

```gdscript
extends CharacterBody3D   # this script IS a CharacterBody3D with extras

@export var speed: float = 6.0          # @export shows the variable in the Inspector
@onready var mesh: MeshInstance3D = $MeshInstance3D   # explained below

func _ready() -> void:
    print("I'm in the tree and my children are ready")

func _process(delta: float) -> void:
    pass  # every rendered frame

func _physics_process(delta: float) -> void:
    pass  # fixed rate, 60 times/second by default
```

**Lifecycle callbacks** are functions the engine calls for you (they start with `_`):

- **`_ready()`:** called once when the node and all its children have entered the tree. Children get `_ready` before parents, so a parent can safely use its children there. It is similar to BeginPlay.
- **`_process(delta)`:** called every rendered frame. `delta` is the number of seconds since the last frame. Use it for visuals and non-physics logic.
- **`_physics_process(delta)`:** called at a fixed tick, independent of framerate. All movement and collision code goes here so physics behaves the same at 30 or 144 FPS.
- **`_input(event)` and `_unhandled_input(event)`:** called when an input event occurs. The "unhandled" one only fires if the UI didn't consume the event, so it is the usual choice for gameplay.

**Getting other nodes:**

- **`$MeshInstance3D`:** shorthand for `get_node("MeshInstance3D")`, a path relative to this node.
- **`@onready`:** delays a variable's assignment until just before `_ready`. This is needed because children don't exist yet when the script is first constructed.
- **Cache node references:** use `@onready var` for nodes used repeatedly instead of calling `get_node()` or `$` inside `_process()`. Each lookup resolves a path through the scene tree; `@onready` resolves it once when the node is ready.

**Typing** is optional (`var x: float`, or `var x := 5.0` to infer it). Use it, because it gives you autocomplete, earlier errors and faster code.

### 5. How nodes talk to each other

The rule of thumb is "call down, signal up."

- **Calling down:** a parent knows its children, so it calls their functions directly (`$Gun.shoot()`).
- **Signals:** a node announces that something happened, without knowing who listens. Other nodes connect a function to the signal. They are the equivalent of Unreal's event dispatchers and delegates. For example, a `Button` emits `pressed` and an `Area3D` emits `body_entered`. You can define your own:

```gdscript
signal died
# ...
died.emit()                    # announce it
player.died.connect(_on_player_died)   # elsewhere: subscribe
```

  Signals keep a child scene reusable, because it never references its parent.
- **Groups:** tags on nodes (e.g. "enemies"). You can fetch or call everything in a group through the tree.
- **Autoloads:** scripts or scenes registered in Project Settings that the engine loads at startup and keeps alive across scene changes. They are accessible globally by name, which makes them Godot's singleton. Use them for things like game state or an audio manager.

### 6. Resources

A **Resource** is a data object, as opposed to a node, which is a behavior object. Meshes, textures, collision shapes, materials and audio are all resources, and nodes reference them. A `MeshInstance3D` node, for example, displays a `Mesh` resource.

Resources are shared by reference: if two nodes use the same material, editing it changes both. The Inspector's "Make Unique" option makes a separate copy when you don't want that.

You can define your own resource types (`extends Resource`) for things like item stats, similar to Unreal's Data Assets.

### 7. Input

In **Project Settings → Input Map** you define named **actions** ("jump", "move_left") and bind keys or gamepad buttons to them. Code only refers to action names:

```gdscript
Input.is_action_just_pressed("jump")   # true only on the frame it was pressed
Input.get_vector("move_left", "move_right", "move_up", "move_down")
# returns a Vector2 from 4 actions, already normalized, with stick deadzones handled
```

There are two styles. Polling (`Input.…` inside `_physics_process`) suits continuous input such as movement. Events (`_unhandled_input`) suit one-off presses.

### 8. Physics

Physics objects are nodes, with 2D and 3D versions of each:

- **StaticBody:** doesn't move (floors, walls).
- **RigidBody:** fully simulated by the physics engine (crates, debris).
- **CharacterBody:** moved by your code, but with collision help. You set its `velocity` and call `move_and_slide()`, which moves it, slides it along obstacles, and tells you things like `is_on_floor()`. This is the one you use for a player.
- **Area:** detects overlaps without blocking (triggers, pickups, hitboxes).

A body has no shape on its own. It needs a **CollisionShape** child node that holds a Shape resource (capsule, box, etc.). The editor shows a warning icon until you add one.

**Layers and masks:** each body has a *layer* (what I am) and a *mask* (what I want to detect). A can detect B when A's mask includes one of B's layers; configure reciprocal masks if both sides need to detect each other.

### 9. Coordinates

- **3D:** Y is up, units are meters, and "forward" is **-Z**. Unreal uses Z up and X forward, so this will trip you up at first.
- **2D:** units are pixels, the origin is top-left, and **Y points down**.

2D and 3D are separate engines with separate node families (`Node2D` and `Node3D` descendants). You pick one per game world.

### 10. A decision for your controller: 2D or 3D?

"Top-down inclined with jumping" can be built two ways:

- **3D with a tilted camera:** height is a real axis, so gravity, jumping and floor detection work out of the box. This is the fastest way to prototype.
- **2D (Zelda-style 3/4 view):** there's no height axis. You'd fake jumping by tracking a height variable yourself and visually offsetting the sprite above a shadow. It's more work, but right for pixel art.

Here is the 3D version as a preview, since it uses everything above:

```
Player (CharacterBody3D)        ← script attached here
├── MeshInstance3D              ← visual (give it a CapsuleMesh resource)
└── CollisionShape3D            ← collider (give it a CapsuleShape3D resource)
```

```gdscript
extends CharacterBody3D

@export var speed := 6.0
@export var jump_velocity := 5.0

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity += get_gravity() * delta      # gravity comes from project settings

    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity

    var dir := Input.get_vector("move_left", "move_right", "move_up", "move_down")
    velocity.x = dir.x * speed
    velocity.z = dir.y * speed                 # "up" input gives -Z, away from the camera

    move_and_slide()                           # uses velocity and handles collisions
```

You'd instance this Player scene in a Level scene, next to a `StaticBody3D` floor, a `Camera3D` angled downward, and a `DirectionalLight3D`.

Which direction do you want, 3D or faked-height 2D? Once you choose, we can build it step by step, including the camera setup and Input Map.

---

<a id="9-procedural-animation"></a>
## 9. Procedural Animation

*Source: `godot-procedural-animation.md`*

## Godot Procedural Animation

Companion to `godot-animation.md`. **Procedural animation** means motion computed by code at runtime instead of authored as keyframes. It reacts to the world: feet land on uneven ground, a head turns to look at something, a tail trails behind. Unreal equivalents: **Control Rig**, **IK Rig**, **Look At / Two Bone IK** nodes. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Godot 4.x; verify version-specific APIs against the docs)


**Default shortcuts:** macOS first: **Cmd+R** runs the current scene; Windows/Linux: **F6**. To run the project, use **Cmd+B** on macOS or **F5** on Windows/Linux. These are Godot 4.x editor defaults; check Editor > Editor Settings > Shortcuts if customized. See [Godot’s default key mapping](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [running the current scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html).

Related notes: [authored animation](godot-animation.md), [raycasting](godot-raycasting.md), and [coroutines and tweening](godot-coroutines-tweening.md).

---

### 1. When to use it

| Authored (AnimationPlayer) | Procedural (code) |
|---|---|
| Attacks, emotes, cutscenes | Foot placement on slopes |
| Fixed, art-directed motion | Look-at, aiming |
| Predictable | Secondary motion (tails, cloth-like, antennae) |
| | Anything that must adapt to the world |

Most games **mix both**: authored base animation plus a procedural layer on top.

---

### 2. Simple procedural motion with math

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

### 3. Spring and damper motion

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

### 4. Skeleton basics (3D)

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

### 5. SkeletonModifier3D and built-in IK (Godot 4.3+)

**Inverse Kinematics (IK)** solves "given where the hand/foot should be, what angles do the joints need?", the opposite of normal animation (angles -> position).

Godot 4.3 introduced **`SkeletonModifier3D`**, a node type placed as a child of `Skeleton3D` that adjusts the pose after animation runs. Built-in modifiers include:

- **`LookAtModifier3D`**: make a bone (head, eyes) aim at a target.
- **`SkeletonIK3D`** (older, still present): simple IK chain.
- Newer IK modifiers (two-bone, chain, etc.) have been added in later releases: **check your version's class reference** (Help -> Search Help: `Cmd+Shift+F1`? the shortcut varies; use the Help menu to be safe).

Basic workflow: add the modifier as a child of the `Skeleton3D`, set the bone name(s), assign a target `Node3D`, adjust influence. Move the target in code and the limb follows. Verify exact property names in your editor version, as this area evolves quickly.

---

### 6. Foot placement (classic procedural technique)

Goal: feet plant correctly on slopes and stairs.

1. Cast a ray down from each foot (see [raycasting](godot-raycasting.md)) to find the ground point and normal.
2. Move an **IK target** node to that point (plus a small foot-height offset).
3. Let IK bend the leg to reach it.
4. Lower the hips toward the lower foot so the leg doesn't overextend.
5. Rotate the foot to match the ground normal (`Basis` from the normal).
6. **Smooth** the targets with the exp-lerp from section 2 to avoid popping.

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

### 7. Procedural walking for creatures (spiders, robots)

Instead of an animation, decide *where each foot should be* and step when too far:

1. Each leg has a **rest point** relative to the body.
2. If the foot is farther than a threshold from its rest point, **step**: tween the foot to the new rest point along an arc (lift mid-step; see [coroutines and tweening](godot-coroutines-tweening.md)).
3. Only let a leg step if its **neighbors are grounded**, so legs alternate.
4. IK bends each leg to its foot target.

The leg motion looks alive and adapts to any terrain with no authored walk cycle.

---

### 8. Look-at and aiming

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

### 9. Ragdolls and physical animation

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

### 10. Procedural animation in 2D

- Bob, squash, and spring techniques above work on `Node2D` too.
- **`Skeleton2D` + `Bone2D`** support cutout animation and 2D IK (`SkeletonModification2D` stack).
- Trail effects with `Line2D`: add the node's position to its points each frame and drop old points.

---

### 11. Layering with authored animation

Order of evaluation matters:

1. `AnimationTree` plays authored clips.
2. `SkeletonModifier3D` nodes adjust the pose on top.
3. Your code only moves **targets**, not bones directly.

Moving bones directly in `_process` can be overwritten by the animation system on the same frame. Use modifiers and targets, or apply changes in the signal emitted after animation processing.

---

### 12. Common mistakes

1. **Fighting the AnimationPlayer** by setting bone poses it overwrites.
2. **Plain `lerp` on angles** causing spins; use `lerp_angle` / `slerp`.
3. **Frame-rate-dependent smoothing.** Use `1.0 - exp(-k * delta)`.
4. **No smoothing on IK targets**, so feet pop.
5. **Following old tutorials.** Skeleton and IK APIs changed a lot in 4.x; match the tutorial's version to yours.
6. **Concave or too many physical bones** hurting ragdoll performance.
7. **Forgetting the ray exclusion**, so foot rays hit the character's own collider.

---

### 13. Suggested learning path

1. Sine bob and spring on a sprite or mesh.
2. `look_at` + smooth slerp head turn.
3. A `LookAtModifier3D` on a rigged character.
4. Foot IK with raycasts.
5. Creature procedural stepping.

---

<a id="10-project-structure"></a>
## 10. Project Structure

*Source: `godot-project-structure.md`*

## Godot Project Structure

Companion to [gameflow](godot-gameflow.md) and [resources/plugins](godot-resources.md). This explains how to organize a Godot project so it stays manageable as it grows; this note is the source of truth for the recommended folder layout.

Last reviewed: 2026-12-01 (Godot 4.4 UID behavior and Blender importer guidance checked against official documentation).

---

### 1. Why structure matters

Godot does not force a folder layout. Unreal gives you a `Content` folder with conventions; Godot gives you an empty `res://` and lets you do anything. That freedom is why projects turn messy by month three. A layout decided early costs nothing; reorganizing 400 files later costs a weekend.

**`res://`** is the project root as seen by Godot. Every resource path starts with it (e.g. `res://player/player.tscn`). It maps to the folder containing `project.godot`. Anything *outside* that folder does not exist for Godot (this matters for section 4, raw assets).

---

### 2. The big decision: organize by type or by feature

**By type** (all scripts together, all scenes together):
```
res://
  scripts/
  scenes/
  textures/
  sounds/
```
Simple at first, painful later: to change the player you open four folders.

**By feature** (everything about the player lives together):
```
res://
  player/
    player.tscn
    player.gd
    player_idle.png
    jump.wav
  enemies/
    slime/
      slime.tscn
      slime.gd
      slime.png
```
This follows the official guidance to group assets close to scenes so they are easier to maintain as the project grows. A scene and its script belong together because they are edited together. It also makes deleting or reusing a feature trivial: copy one folder.

**Recommended: by feature, with a few shared folders by type.**

Source: [Godot 4.4 docs, Project organization](https://docs.godotengine.org/en/4.4/tutorials/best_practices/project_organization.html).

---

### 3. A suggested layout (every line explained)

Read the comments top to bottom. Each one says **what goes there**, **why it has its own folder**, and sometimes **what does NOT go there**.

```
res://                       # Project root. Maps to the folder that holds project.godot.
                             # Everything Godot can load lives below this point.

  project.godot              # The project's settings file (plain text): input map, autoloads,
                             # window size, rendering options. Created by Godot; edit it through
                             # Project > Project Settings rather than by hand.

  icon.svg                   # The default project icon Godot generates. Used by the project
                             # manager and as the app icon on export. Replace it with your own.

  autoload/                  # Scripts/scenes registered as Autoloads (singletons that load at
                             # startup and live for the whole game). Keeping them together lets
                             # you see at a glance everything that is global.
                             # e.g. game.gd (state), events.gd (signal bus),
                             # audio.gd (music/sfx), save.gd (persistence)

  characters/                # Everything that has a body and acts in the world.
                             # Grouped by feature, so scene + script + art sit together.
    player/                  # player.tscn, player.gd, player sprites/model, player sounds.
                             # The player gets its own folder because it is usually the most
                             # complex scene in the project.
    enemies/                 # One subfolder per enemy type (slime/, skeleton/, boss_golem/).
                             # Each subfolder is self-contained: copy it to reuse the enemy.

  levels/                    # Playable maps. Separate from characters because a level
                             # *uses* characters but is not one.
    level_01/                # level_01.tscn plus art/props only this level uses.
    level_02/                # Art used by several levels does NOT go here, it goes in shared/.

  ui/                        # Everything drawn on screen as interface (Control nodes).
    hud/                     # In-game overlay: health bar, ammo, minimap, prompts.
    menus/                   # Standalone screens: main menu, pause, settings, game over.

  items/                     # Pickups, weapons, consumables, keys: things the player can
                             # collect or use. One scene per item, plus its icon.

  components/                # Small reusable nodes you attach to many things: HealthComponent,
                             # Hitbox, Hurtbox, Interactable. This is composition (building
                             # behavior by adding child nodes) instead of deep inheritance.
                             # See the [composition section of the scripting deep dive](godot-scripting-deep-dive.md).

  resources/                 # Custom Resource scripts (extends Resource) and the .tres data
                             # files made from them: item stats, enemy definitions, dialogue.
                             # Separate from scenes because they are data, not behavior.

  shared/                    # Things used by MANY features. The rule: if two or more
                             # unrelated folders need it, it moves here.
    shaders/                 # .gdshader files (code that runs on the GPU to draw surfaces).
    materials/               # .tres materials reused across models and sprites.
    fonts/                   # .ttf/.otf font files.
    themes/                  # Theme resources: one place that styles every button/label.

  audio/                     # Sound that isn't tied to a single feature.
    music/                   # Long looping tracks (usually .ogg, streamed from disk).
    sfx/                     # Short effects (usually .wav, kept in memory for instant play).
                             # Sounds belonging to one character stay in that character's folder.

  vfx/                       # Particle scenes, hit flashes, screen effects, trail setups.

  addons/                    # Third-party plugins and third-party asset packs. Godot scans
                             # this folder for plugins (plugin.cfg). Never put YOUR game code
                             # here: it must stay safe to delete and reinstall.

  tests/                     # Test scenes/scripts (e.g. GUT or GdUnit4 tests). Kept apart so
                             # you can exclude it from exports.

  _source/                   # OPTIONAL, see section 4: raw authoring files (.psd, .blend, .kra)
    .gdignore                # inside the project but hidden from Godot. Empty file; tells Godot
                             # to skip this folder entirely.
```

Notes:
- **Start small.** Create only the folders you need today. An empty `vfx/` folder is clutter, not planning.
- **`addons/`** is special: Godot looks there for plugins. The official guidance is to keep third-party resources there *even if they are not editor plugins*, so you always know what you did not write. One exception: third-party art made for one character can sit in that character's folder.
- **`components/`** holds small reusable scenes/scripts you attach to many things.
- Level-specific art stays in the level folder; art used by many things goes in `shared/`.
- **Not everything has to be a top-level folder.** If `items/` only has three files, put them in `shared/` or next to their user.

---

### 4. Where do raw (source) asset files go?

**Raw asset** (also called *source* or *authoring* file) = the file you edit in an art tool: `.psd` (Photoshop), `.kra` (Krita), `.aseprite` (Aseprite), `.blend` (Blender), `.fbx` as exported from a DCC tool, `.wav` project sessions, `.xcf` (GIMP). **Game-ready asset** = the exported file Godot actually uses: `.png`, `.glb`, `.ogg`.

The distinction matters because Godot tries to **import** every file it recognizes inside `res://`. Importing converts the file into an optimized internal format stored in `.godot/imported/`. Source files you never use in-game waste import time, bloat the exported game, and clutter the FileSystem dock.

#### What Godot does with each format

| File | Does Godot import it? | Notes |
|---|---|---|
| `.png`, `.jpg`, `.svg`, `.webp` | Yes (as textures) | Game-ready 2D art. |
| `.glb` / `.gltf` | Yes | **glTF 2.0 is the format Godot recommends** for 3D. `.glb` = one binary file; `.gltf` = JSON plus separate texture/buffer files. |
| `.fbx` | Yes (Godot 4.3+ uses the built-in `ufbx` importer by default) | Common from asset stores and Maya/3ds Max/Mixamo. Works, but glTF is preferred when you have the choice. |
| `.blend` | Yes, **if Blender is installed** | Godot calls Blender in the background to convert to glTF. See below. |
| `.dae`, `.obj` | Yes | Older formats; still supported. |
| `.psd`, `.kra`, `.aseprite`, `.xcf` | **No** (not natively) | Godot has no importer for these. Export a `.png` and use that. |
| `.wav`, `.ogg`, `.mp3` | Yes | Game-ready audio. |

Sources: [Godot 4.4: importing 3D scenes](https://docs.godotengine.org/en/4.4/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html) and [import process](https://docs.godotengine.org/en/4.4/tutorials/assets_pipeline/import_process.html). The listed image-authoring formats are not included in the native importer formats; third-party add-ons may add support, so check the add-on if you rely on one.

#### Option A (recommended for most): keep sources OUTSIDE the Godot project

Put authoring files in a sibling folder next to the project, in the same Git repo:

```
my_game/                     # The Git repository root
  game/                      # The Godot project: THIS is the folder with project.godot
    project.godot
    characters/...
  art_source/                # Raw files. Godot never sees this folder.
    characters/
      player/
        player.blend
        player_sheet.psd
    ui/
      icons.kra
    audio/
      jump_session.aup3
  docs/                      # Design notes, pitch, README images
  README.md
```

**Why this is the safest option:**
- Godot cannot import, index, or accidentally export what it cannot see.
- No `.gdignore` to remember.
- Artists can have their own folder rules.
- Matches the guidance from a Godot best-practice reference: *"keep editable sources in an authoring directory outside the Godot project"* ([Blender pipeline notes](https://github.com/gigio1023/godot-best-practice/blob/main/skills/godot-best-practice/references/blender-pipeline.md), a community document, not official).

**Cost:** the workflow is two steps (export from the art tool into `game/`, then Godot imports). That is normal and keeps the pipeline explicit. In Blender/Krita, set the export path once and re-export with one click.

#### Option B: keep sources INSIDE the project, hidden with `.gdignore`

Useful if you want the project to be a single folder (small teams, solo work):

```
res://
  _source/
    .gdignore                # EMPTY file. The leading dot is required.
    player.psd
    player.blend
```

**How `.gdignore` works:** an empty file named `.gdignore` in a folder tells Godot to ignore that folder completely. Per the docs:
- Godot does **not import** anything inside it (faster project opening).
- The folder is **hidden from the FileSystem dock**.
- Its contents are **not exported** with the game (smaller `.pck`).
- You **cannot `load()` or `preload()`** anything from it (it is invisible to the engine).
- The file's *contents* are ignored; it does not support patterns like `.gitignore`.

Creating it: on macOS/Linux terminal `touch .gdignore`; on Windows Command Prompt `type nul > .gdignore`. Note that Finder and Explorer can be awkward with dot-files, so the terminal is easier. Because the folder is hidden *in Godot*, create it in Finder/Explorer or your terminal, not in the editor.

Source: [Project organization, Ignoring specific folders](https://docs.godotengine.org/en/4.4/tutorials/best_practices/project_organization.html).

#### Option C: `.blend` files directly in the project (the Blender shortcut; official guidance checked 2026-12-01)

Godot 4 can import `.blend` files directly: save in Blender, switch to Godot, and the change appears. Behind the scenes it calls Blender's glTF exporter. The official 4.4 docs recommend Blender 3.5 or later and an official build; every machine that imports the project, including CI, needs a compatible Blender installation. Trade-offs:
- If Godot cannot find Blender, set the path in **Editor Settings > Filesystem > Import > Blender**.
- To keep `.blend` files in the project **without** importing them, disable **Filesystem > Import > Blender > Enabled** in the advanced Project Settings.
- The exported game does not need Blender; only the editor does.

If teammates or build machines may lack Blender, export `.glb` from Blender and commit that instead.

#### Which one should I pick?

| Situation | Choice |
|---|---|
| Solo, simple, want fastest Blender iteration | Option C (`.blend` in project) |
| Team, CI builds, or non-Blender artists | Option A (sources outside, commit `.glb`) |
| Want one folder but clean exports | Option B (`_source/` + `.gdignore`) |
| Not sure | **Option A.** It is the easiest to migrate away from. |

#### Rules that apply to all options

1. **Commit the game-ready export too** (`.glb`, `.png`), not only the source. A fresh checkout should open and run without anyone re-exporting.
2. **Large binary files and Git:** `.psd`, `.blend`, and `.wav` sessions are big and cannot be merged. Use **Git LFS** (Large File Storage: Git stores a small pointer and the real file lives on a separate server) for them, and set it up *before* the first commit of those files. Check your hosting plan's LFS quota first.
3. **Name sources to match the export:** `player.blend` exports to `player.glb`. You will thank yourself in a year.
4. **Use `snake_case` and lowercase for source files too** (see section 5).
5. **Third-party packs you downloaded** (Kenney, itch.io, asset store) go in `addons/` or the consuming feature's folder as game-ready files. Keep the original zip outside the project, with its license text. Record the license in your vault.

---

### 5. Naming conventions

Godot's official style guide:

| Thing | Convention | Example |
|---|---|---|
| Files and folders | `snake_case` | `player_controller.gd` |
| Scenes | `snake_case.tscn` (node root is PascalCase) | `main_menu.tscn` |
| Node names | `PascalCase` | `PlayerSprite` |
| Classes (`class_name`) | `PascalCase` | `HealthComponent` |
| Variables, functions | `snake_case` | `max_health` |
| Constants | `CONSTANT_CASE` | `MAX_SPEED` |
| Signals | `snake_case`, past tense | `health_changed` |

The one exception from the docs: C# scripts are named after their class in PascalCase (`PlayerController.cs`).

**Why lowercase filenames:** macOS and Windows file systems are case-insensitive by default; Linux and web exports are case-sensitive. `Player.tscn` loaded as `player.tscn` works on your Mac and can break in an export. Always-lowercase removes the whole class of bug.

**Script next to scene, same name:** `player.tscn` + `player.gd`. You find them instantly.

**Prefix with an underscore to sort to the top:** `_source/` and `_archive/` stay visible at the top of the list and signal "not part of the game".

---

### 6. Scenes as the unit of organization

In Godot, a **scene** is a reusable tree of nodes saved to a file. Think of it as Unreal's Blueprint class, but lighter. Rules of thumb:

- **One scene = one concept** (a player, a door, a health bar).
- **Scenes should work alone.** You should be able to press `Cmd+R` (macOS) / `F6` (Windows/Linux) to run just that scene and see it behave. If it crashes because it expects a parent that isn't there, it is too coupled.
- **Call down, signal up:** a parent may call methods on its children; children should emit signals and let the parent react. This keeps children reusable. (Detailed in `godot-scripting-deep-dive.md`.)
- **Don't reach across the tree** with long paths like `get_node("../../UI/Health")`. If you need to, a signal or an autoload event bus is better.

---

### 7. Autoloads: global scripts

Project Settings -> Globals (Autoload) registers a script or scene that loads at startup and lives forever, accessible by name from anywhere. Good for: game state, event bus, audio manager, save system. Bad for: anything that belongs to one level or one character. See [gameflow](godot-gameflow.md) for a recommended set.

Keep autoloads in `res://autoload/` so you can see at a glance what is global.

---

### 8. Resources and data

A **Resource** is a data object that can be saved to a file (`.tres` text format or `.res` binary). Examples: weapon stats, enemy configuration, dialogue, a material. Multiple scenes can share one Resource. This is different from a **Node**, which lives in the SceneTree and can process per frame. Put custom Resource scripts and their data in `resources/`.

---

### 9. Things Godot creates that you should know about

| Item | What it is | Commit to Git? |
|---|---|---|
| `.godot/` | Import cache and editor state | **No** (regenerated) |
| `*.tscn`, `*.tres`, `*.gd` | Your content | Yes |
| `*.uid` | Sidecar resource identifiers (Godot 4.4+ for scripts/shaders) | Yes; keep with its source file |
| `*.import` | Import settings for each asset | Yes |
| `export_presets.cfg` | Normally commit export target settings, but never include secrets such as passwords or signing keys; supply secrets through environment variables or CI secrets. | Yes, only when secret-free |
| `.DS_Store` | macOS folder metadata | **No** |

A starter `.gitignore`:
```
.godot/
.DS_Store        # macOS Finder metadata
*.tmp
export/          # your exported builds
```

For large editable source files, use Git LFS:
```
*.psd filter=lfs diff=lfs merge=lfs -text
*.blend filter=lfs diff=lfs merge=lfs -text
```

**UID note (Godot 4.4):** resource UIDs let references survive resource moves/renames when the UID is valid and tracked. Godot 4.4 adds sidecar `.uid` files for scripts and shaders; commit these files and move them with their source files. Do not ignore `*.uid`. UID references complement rather than replace readable paths. See [ResourceUID in the Godot 4.4 class reference](https://docs.godotengine.org/en/4.4/classes/class_resourceuid.html) and the [Godot 4.4 release notes](https://godotengine.org/releases/4.4/index.html).

---

### 10. Moving and renaming files safely

- **Inside the Godot editor:** use the FileSystem dock to move/rename. Godot updates references.
- **Outside the editor:** if you do it in Finder, Explorer or GitHub, reopen the project and let the editor scan. Check the Output panel for broken resource paths. For scripts and shaders on Godot 4.4+, move the `.uid` sidecar file together with its `.gd` or `.gdshader` file. Moving the source without its sidecar outside the editor can break UID references. After moving files outside the editor, reopen the project and let Godot scan; check the Output panel for broken resource paths and repair any references that did not update. On macOS, move files in Finder only when necessary; on Windows, use Explorer only when necessary. Prefer Godot's FileSystem dock on either platform.

---

### 11. Common mistakes

1. **Organizing by type and never revisiting.** Switch to feature folders early.
2. **Mixed-case filenames** causing export-only bugs (see section 5).
3. **Moving files in Finder (macOS) or Explorer (Windows)** without reopening the project and checking references.
4. **One giant scene** with everything in it. Split into scenes you can run alone.
5. **Putting game code in `addons/`.**
6. **Committing `.godot/`**, which bloats the repo and creates merge conflicts.
7. **Too many autoloads.** Each one is a hidden dependency for everything.
8. **Deep nesting.** More than 3-4 folder levels usually means over-organizing.
9. **Dumping `.psd`/`.blend` files into `res://` unprotected.** They slow imports, inflate exports, and clutter the dock. Use section 4.
10. **Committing big binaries without Git LFS**, which permanently bloats the repository history.
11. **Creating folders "just in case".** Empty structure is noise.

---

### 12. Checklist for a new project

- [ ] Decide where raw sources live (section 4) **before** the first art file is added.
- [ ] Create the folder skeleton from section 3 (only the folders you need now).
- [ ] Add the `.gitignore` from section 9 before the first commit.
- [ ] Set up Git LFS for `.psd`/`.blend`/audio sessions if you will commit them.
- [ ] Decide naming conventions (section 5) and stick to them.
- [ ] Put reusable pieces in `components/`.
- [ ] Register only essential autoloads.
- [ ] Write the folder layout in your README so future-you remembers.

---

<a id="11-raycasting"></a>
## 11. Raycasting

*Source: `godot-raycasting.md`*

## Godot Raycasting

Companion to `godot-primer.md`. A raycast asks the physics world: "if I shoot an invisible line from A to B, what does it hit first?" It is the tool behind line of sight, ground detection, mouse picking, hitscan weapons, and interaction prompts. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Godot 4.x; verify version-specific APIs against the docs)


**Default shortcuts:** macOS first: **Cmd+R** runs the current scene; Windows/Linux: **F6**. To run the project, use **Cmd+B** on macOS or **F5** on Windows/Linux. These are Godot 4.x editor defaults; check Editor > Editor Settings > Shortcuts if customized. See [Godot’s default key mapping](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [running the current scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html).

Related notes: [enemy line of sight](godot-ai.md) and [procedural foot placement](godot-procedural-animation.md).

---

### 1. The concept

A **ray** is a line with a start point and an end point (or a direction and length). The physics engine checks every collider along that line and tells you about the **first** one hit: where, which object, and which way its surface faces.

Unreal equivalent: **Line Trace by Channel**. Godot uses **collision layers and masks** instead: a collider belongs to one or more numbered layers, while a query mask selects the layers it can detect. For example, a mask containing only layer 3 ignores objects on all other layers. The bit-mask examples below show how to combine layer bits; readable layer names can be configured under Project Settings.

---

### 2. Two ways to raycast

| Approach | What it is | Use when |
|---|---|---|
| **RayCast3D / RayCast2D node** | A node that casts every physics frame automatically | A ray that is always there: ground check, forward feeler, interaction reach |
| **Direct space state query** | Code that casts once, on demand | One-off casts: shooting, mouse picking, line-of-sight checks |

Choose the node when you want to *look at a result every frame*, and the query when you want to *ask a question occasionally*.

---

### 3. The RayCast node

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

### 4. Querying the physics space directly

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

### 5. Bit masks explained

Collision layers/masks are stored as a number whose binary digits are on/off switches. Layer 1 is bit 0, layer 2 is bit 1, and so on.

```gdscript
query.collision_mask = 1          # layer 1 only        (0b0001)
query.collision_mask = 1 << 2     # layer 3 only        (0b0100)
query.collision_mask = (1 << 0) | (1 << 3)   # layers 1 and 4
```

`1 << 2` means "shift the 1 two places left", producing binary `100` (= 4), which is layer 3. Naming your layers in **Project Settings -> Layer Names -> 3D Physics** makes the editor dropdowns readable. It does not change the numbers in code, so comment which layer you mean.

---

### 6. Mouse picking: ray from the camera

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

### 7. Common uses

**Ground check / stepping:** a short downward ray under the feet. (`CharacterBody3D.is_on_floor()` already covers the basic case; use rays for slope info or ledge detection.)

**Line of sight (see `godot-ai.md`):** cast from the enemy's eyes to the player. If the first hit is the player, they are visible; if it is a wall, they are hidden.

**Interaction prompt:** a forward `RayCast3D` on the player; each frame check `get_collider()`, and show "Press E" if it has an `interact` method.

**Hitscan weapon:** one query on fire; apply damage to `hit.collider`.

**Ledge/wall detection:** a ray forward at head height plus a ray down in front of the feet.

---

### 8. Beyond a thin ray

A ray has no thickness, so it slips through gaps a character could not. Alternatives:

| Tool | Shape | Use |
|---|---|---|
| `ShapeCast3D` node | A swept shape (sphere, box) | Thick feelers, character-sized checks, ledge grabs |
| `intersect_shape` query | A shape at one position | "Is anything inside this sphere?" (explosions, area damage) |
| `cast_motion` | A shape moved along a path | "How far can this box move before hitting something?" |

If your "ray" misses things you expected it to hit, try a thin `ShapeCast3D` instead.

---

### 9. Common mistakes

1. **Hitting yourself.** Use `exclude` in code or **Exclude Parent** on the node.
2. **Wrong mask.** The ray finds nothing because the target's layer is not in the mask. This is the most common cause of "it doesn't work".
3. **Rays starting inside a collider.** By default, rays starting inside a shape may not report it. Check **Hit From Inside** (node) or `hit_from_inside` (query) when needed.
4. **Querying in `_process`.** Use `_physics_process`.
5. **Wrong space.** The node's Target Position is *local*; query points are *world* space. Use `global_position` for query endpoints.
6. **Forward is -Z.** `Vector3.FORWARD` is `(0, 0, -1)`. `global_basis.z` points *backward*.
7. **Expecting areas to be hit.** `collide_with_areas` is off for queries by default (check your version) and areas need their own layer.
8. **Casting every frame for dozens of enemies.** Space out checks (every 0.1-0.2 s with a Timer).

---

### 10. Debugging rays

- **Debug -> Visible Collision Shapes** shows `RayCast` nodes in the running game.
- Print `hit` to see exactly what the Dictionary contains.
- Draw a debug line with a small `MeshInstance3D` or an `ImmediateMesh` while developing.
- Check layers on **both** sides: the ray's mask and the target's layer.

---

<a id="12-resources"></a>
## 12. Resources

*Source: `godot-resources.md`*

## Godot Resources and Essential Plugins

A curated list of documentation, communities, plugins, templates, and prototype assets. Companion to [project structure](godot-project-structure.md), [terrain](godot-terrain.md), and [gameflow](godot-gameflow.md).

Last reviewed: 2026-12-01. Link destinations and compatibility claims are time-sensitive; check upstream before adopting. The Godot Git Plugin's release binaries/build instructions and Terrain3D's current Asset Library listing were checked for this update.

> **Verification scope:** links and compatibility claims can change. Older link checks and approximate star counts in this curated list are not live guarantees; follow the project links and confirm current release, license, and engine support before adoption.

### Official documentation (start here)
- **Godot Docs (stable)**: https://docs.godotengine.org/en/stable/ - the reference. Use the search bar and the "Tutorials" section.
- **Godot Class Reference**: part of the docs. Open any class (e.g. `CharacterBody3D`) to see its properties, methods and signals.
- **Godot Demo Projects**: https://github.com/godotengine/godot-demo-projects - working examples of most features, organized by topic. Reading them is one of the fastest ways to learn idiomatic patterns.
- **GDScript Style Guide**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html - official naming and formatting conventions. Following it makes your code readable to other Godot devs.
- **GDScript Reference**: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/index.html - language rules, static typing, exported properties, signals, annotations and documentation comments.

### Blog posts and articles
- **Godot Engine blog**: https://godotengine.org/blog/ (the older `/news/` address still works) - release notes and feature explanations. Read the notes of each release you upgrade to, because APIs change between versions.
- **GDQuest**: https://www.gdquest.com/ - free and paid tutorials on GDScript, shaders and game design. Includes the free in-browser course "Learn GDScript From Zero" and a GDScript formatter (a tool that rewrites code to a consistent style automatically).
- **KidsCanCode Godot Recipes (4.x)**: https://kidscancode.org/godot_recipes/4.x/ - recipe-style practical articles organized by topic. Use the `/4.x/` URL; the root page is just a redirect notice.

### Videos and courses
- **Brackeys**: many older tutorials are still useful for fundamentals, but they target outdated versions, so verify APIs. (Channel status not re-checked.)
- **GDQuest YouTube channel**: short, focused videos on specific techniques.

### Community
- **Godot Forum**: https://forum.godotengine.org/ - official Q&A, active.
- **Godot Discord**: https://discord.gg/godotengine - official server, fast help.
- **Reddit**: https://www.reddit.com/r/godot/ - official subreddit. Search before asking.

### Essential plugins and addons
Addons go in `res://addons/`, installed through `AssetLib` in the editor or copied manually. Two kinds exist, and the difference matters:
- **GDScript addons** are plain scripts: copy them in and they run on any platform, but can break if the engine API changes.
- **C++ / GDExtension addons** are compiled binaries: they must be built for your Godot version and your OS/CPU (e.g. Apple Silicon on macOS, x86_64 on Windows). On an unsupported version they will not load at all.

| Addon | Repo | Type | License | Compatibility (checked 2026-12-01) |
|---|---|---|---|---|
| Godot Git Plugin | https://github.com/godotengine/godot-git-plugin | C++ GDExtension | MIT | Godot Foundation plugin. Install a prebuilt release matching Godot/platform where available. Building from source is optional and requires recursive submodules, SCons, CMake, Perl, and C++17/C90 compilers; follow the repo build instructions. Version control inside the editor. |
| GUT (Godot Unit Test) | https://github.com/bitwes/Gut | GDScript | MIT | GUT 9.x for Godot 4. Match the GUT version to your Godot minor version (e.g. 9.7.1 for 4.7). |
| Terrain3D | https://github.com/TokisanGames/Terrain3D | C++ GDExtension | MIT | Asset Library v1.1.0 listing: Godot 4.5–4.8+, Windows/Linux/macOS/mobile; verify platform/rendering notes (see [terrain guide](godot-terrain.md)). |
| Dialogic | https://github.com/dialogic-godot/dialogic | GDScript | MIT | Godot 4. Dialogue and visual novel system. |
| Beehave | https://github.com/bitbrain/beehave | GDScript | MIT | Use 2.10+ for Godot 4.5+. Behavior trees for AI (see the AI guide). |
| LimboAI | https://github.com/limbonaut/limboai | C++ (module or GDExtension) | MIT | Listed support up to Godot 4.6 - check before upgrading. Behavior trees + hierarchical state machines. |
| Phantom Camera | https://github.com/ramokz/phantom-camera | GDScript | MIT | Godot 4.4+, 2D and 3D. Follow/blend/framing presets, inspired by Unity's Cinemachine (see the camera guide). |

Note: this list is a starting point, not a ranking. Before adopting an addon, check its last update date, its issue tracker and whether it targets your Godot version.

### Template libraries and starter projects

A template is a ready-made project skeleton (menus, scene loading, settings) so you do not rebuild the same plumbing for every game. The trade-off: a template hides decisions. Read its code before adopting it, and delete what you do not need, otherwise you inherit complexity you do not understand.

#### Built into the engine
- **Script templates**: in the Script Editor, creating a new script offers a template choice (for example a basic movement script for `CharacterBody2D` / `CharacterBody3D`). You can add your own templates in the editor's script templates folder, so your team's patterns appear in the "new script" dialog. This is the best place for small reusable patterns.
- **Godot Demo Projects** (see Official documentation): working examples rather than templates, ideal to read and adapt.

#### Community starter projects (confirm upstream before adopting; link/claim checks are not a maintenance guarantee)

| Project | Language | Approx. stars | What it is for |
|---|---|---|---|
| https://github.com/bitbrain/godot-gamejam | GDScript | ~815 | Godot 4 starter for 2D or 3D games, aimed at game jams. Gives menus and scaffolding so you start from a working skeleton. |
| https://github.com/TinyTakinTeller/TakinGodotTemplate | GDScript | ~502 | General Godot 4 project template, inspired by Maaack's template. Contents not inspected, so review before adopting. |
| https://github.com/chickensoft-games/GodotGame | C# | ~431 | For C# users. Sets up debug launch configs, testing locally and in CI, code coverage and dependency update checks. |
| https://github.com/catprisbrey/Cats-Godot4-Modular-Souls-like-Template | GDScript | ~435 | Genre-specific souls-like template. Good to study how a combat and character system is split into loosely coupled parts. |

Maaack's game template (menus, options, scene loading) is commonly recommended and is the inspiration for the Takin template above. It was not verified in this session, so check it yourself before relying on it.

#### Related reference repositories
- **derkork/godot-statecharts**: https://github.com/derkork/godot-statecharts (~1,634 stars) - state charts for Godot 4, a more structured state machine supporting hierarchy (see the state machine guide).
- **gdquest-demos/godot-4-procedural-generation**: https://github.com/gdquest-demos/godot-4-procedural-generation - procedural generation algorithms explained in code.
- **gaea-godot/gaea**: https://github.com/gaea-godot/gaea - procedural generation addon.

#### Cautions
- **Godot version**: many older templates and character controllers target Godot 3 (`KinematicBody`), which Godot 4 replaced with `CharacterBody`. Do not pull those into a Godot 4 project.
- **Licenses**: record the license of every template you adopt in your project notes.
- **Maintenance**: check the last commit date and open issues before building on a template.

### Prototype textures and asset packs

Prototype assets let you block out levels and test gameplay before real art exists. Grid textures matter because you can judge scale, distance and proportion at a glance.

#### Kenney Prototype Textures (a useful starting pack)
- **Pack**: https://kenney.nl/assets/prototype-textures - 75 files in the full pack. License is **CC0** (public domain: free for commercial use, no credit required; optional donations).
- The Godot-packaged version has 13 grid textures in 6 colors, each 1024x1024.
- **Asset Library, textures only**: https://godotengine.org/asset-library/asset/781 - for Godot 4.1+, packaged by Calinou. Source: https://github.com/Calinou/kenney-prototype-textures. Installs to `addons/kenney_prototype_textures/`.
- **Kenney Prototype Tools**: https://godotengine.org/asset-library/asset/1630 - the same textures already applied to cube scenes, for blocking out levels. Source: https://github.com/GeroVeni/kenney_prototype_tools.
- **Dev Blocks**: https://godotengine.org/asset-library/asset/1420 - blocks using Kenney's textures, aligned and scaled properly.

#### Other free texture sources
CC0 or public domain unless noted. Licenses were taken from the Qodot documentation, not checked on each site.
- **AmbientCG**: https://ambientcg.com/
- **Poly Haven**: https://polyhaven.com/textures
- **FreePBR**: https://freepbr.com/
- **OpenGameArt**: https://opengameart.org/textures/all - licenses vary per asset, check each one.

#### Beyond textures
Kenney's site (https://kenney.nl/assets) offers many free CC0 packs: 2D art, 3D models, UI and audio. Browse it to see what is current.

#### Cautions
- **Replace before release**: grid textures are for prototyping only, and leaving them in makes a game look unfinished.
- **License tracking**: CC0 needs no credit, but other licenses (CC-BY for example) do. Record each asset's license in your vault.

---

<a id="13-save-load-export"></a>
## 13. Save Load Export

*Source: `godot-save-load-export.md`*

## Godot Save/Load and Exporting

Last reviewed: 2026-12-01

Companion to `godot-primer.md`. Covers persisting game data, settings, and building your game for players.

## Part 1: Saving and loading

### 1. Where files go: `res://` vs `user://`

- **`res://`** is your project folder. In an **exported** game it is **read-only** (packed inside the executable/PCK). Never save there.
- **`user://`** is a per-user, writable folder that Godot maps to the right place on each OS (e.g. `%APPDATA%\Godot\app_userdata\<project>` on Windows). **All save data goes here.**

You can open the folder from the editor: **Project → Open User Data Folder**. The project name (or `config/name`) decides the subfolder, so set a stable name early.

### 2. Choosing a format

| Method | Good for | Notes |
|---|---|---|
| `ConfigFile` | Settings (volume, keybinds, resolution) | INI-style, human-readable, easy |
| JSON | Save games, interoperability | Text, but only basic types (no Vector3, no Resources) |
| `var_to_str` / `FileAccess.store_var` | Save games using Godot types | Handles Vector2/3, Color, arrays natively |
| Custom `Resource` + `ResourceSaver` | Structured save data | Typed, editor-inspectable; **security caveat below** |

### 3. Settings with ConfigFile

```gdscript
const PATH := "user://settings.cfg"

func save_settings(volume: float, fullscreen: bool) -> void:
    var cfg := ConfigFile.new()
    cfg.set_value("audio", "master_volume", volume)   # section, key, value
    cfg.set_value("video", "fullscreen", fullscreen)
    cfg.save(PATH)

func load_settings() -> void:
    var cfg := ConfigFile.new()
    if cfg.load(PATH) != OK:
        return                                         # no file yet: keep defaults
    var volume: float = cfg.get_value("audio", "master_volume", 1.0)   # last arg = default
```

`load()` returns an error code (`OK` is 0). Always check it, since the first launch has no file.

### 4. Save games with JSON

Build a plain `Dictionary` of what matters, then serialize it.

```gdscript
const SAVE_PATH := "user://save.json"

func save_game() -> void:
    var data := {
        "version": 1,
        "player": {
            "position": [global_position.x, global_position.y, global_position.z],
            "health": health,
        },
        "level": "res://scenes/level_2.tscn",
    }
    var file := FileAccess.open(SAVE_PATH, FileAccess.WRITE)
    if file == null:
        push_error("Save failed: %s" % error_string(FileAccess.get_open_error()))
        return
    file.store_string(JSON.stringify(data, "\t"))   # "\t" = pretty-print with tabs

func load_game() -> void:
    if not FileAccess.file_exists(SAVE_PATH):
        return
    var file := FileAccess.open(SAVE_PATH, FileAccess.READ)
    var data = JSON.parse_string(file.get_as_text())   # returns null on bad JSON
    if data == null:
        push_error("Corrupt save file")
        return
    var p: Array = data["player"]["position"]
    global_position = Vector3(p[0], p[1], p[2])
    health = data["player"]["health"]
```

Points worth understanding:

- JSON has no Vector3, so store position as an array and rebuild it.
- **JSON numeric values may be parsed as integers or floats**, depending on their written form. Convert explicitly (for example, `int(value)`) when your game requires an integer.
- The `"version"` field lets future versions of the game migrate old saves instead of breaking them. Add it from day one.
- `FileAccess.open()` returns `null` on failure; `FileAccess.get_open_error()` tells you why.
- The file is closed automatically when the `FileAccess` variable goes out of scope.

### 5. The "persist" group pattern

Hard-coding one big save function doesn't scale. A common pattern: any node that has state to save joins a **group** (e.g. `"persist"`) and implements `save()` and `load_data()`. The save system just loops over the group.

```gdscript
# In any saveable node:
func _ready() -> void:
    add_to_group("persist")

func save() -> Dictionary:
    return { "path": get_path(), "health": health }

func load_data(d: Dictionary) -> void:
    health = d["health"]
```

```gdscript
# In the save manager:
func collect_save_data() -> Array:
    var all := []
    for node in get_tree().get_nodes_in_group("persist"):
        all.append(node.save())
    return all
```

This keeps each object responsible for its own data, which is the same "composition" thinking as the rest of Godot.

### 6. Custom Resources as save data

```gdscript
# save_data.gd
class_name SaveData
extends Resource

@export var health := 10
@export var position := Vector3.ZERO
@export var inventory: Array[String] = []
```

```gdscript
func save_and_reload() -> SaveData:
    var data := SaveData.new()
    data.health = 7
    ResourceSaver.save(data, "user://save.tres")        # .tres = text, .res = binary
    return ResourceLoader.load("user://save.tres") as SaveData
```

Pros: typed fields, no manual dictionary keys. **Security caveat:** resource files can refer to custom/script-backed resources, and loading serialized resources is not a safe way to accept untrusted input. Only load resource files you trust; for downloaded or shared saves, prefer a validated data format such as JSON.

### 7. Save design advice

- **Separate data from nodes.** Save plain values (numbers, strings, arrays), not references to nodes. Rebuild the nodes on load.
- **Write safely:** save to a temp file, then rename, so a crash mid-write can't destroy the only copy.
- **Multiple slots:** `user://save_1.json`, `save_2.json`. List them with `DirAccess.open("user://").get_files()`.
- **Don't save every frame.** Save on events: checkpoint, scene change, quit.
- **Autosave on quit** by handling `NOTIFICATION_WM_CLOSE_REQUEST` in `_notification`.
- **Web exports:** `user://` maps to the browser's IndexedDB, which can be cleared by the user.

## Part 2: Exporting your game

### 8. Concepts

- An **export preset** is a saved configuration for one platform (Windows, Linux, macOS, Android, iOS, Web).
- **Export templates** are prebuilt engine binaries for each platform. The editor does not contain them; you download them once through **Editor → Manage Export Templates**, and the version must **match your editor version exactly**.
- The export produces your executable plus a **`.pck`** file (your packed project data), or embeds the PCK inside the executable.

### 9. Steps for a first export

1. **Editor → Manage Export Templates → Download and Install.**
2. **Project → Export → Add…** and pick a platform (e.g. Windows Desktop).
3. Fix any red errors shown in the dialog (missing templates, missing icon, etc.).
4. Check the **Resources** tab: by default everything is exported. Use filters to exclude files such as dev notes (`*.md`) or source art.
5. Optionally enable **Embed PCK** for a single file.
6. Click **Export Project**, choose a folder **outside** `res://`, and run the result.

Tip: **Export Project** vs **Export PCK/ZIP**: the former builds the full game, the latter only the data pack.

### 10. Platform notes

- **Windows:** straightforward. To set the exe icon and metadata you need `rcedit` configured; otherwise the default Godot icon appears. Unsigned executables may trigger SmartScreen warnings.
- **Linux:** export the binary and make sure it is marked executable.
- **macOS:** requires notarization/signing for distribution outside your own machine; this is the most involved platform.
- **Web (HTML5):** needs the files served over **HTTP(S)** (you can't just open the HTML file). Threading features need specific `Cross-Origin` headers; Godot 4.3+ offers a single-threaded mode to avoid that. itch.io handles hosting well.
- **Android:** needs the Android SDK, a JDK, and a keystore for signing. Set these in **Editor Settings → Export → Android**.

### 11. Debug vs release

- **Debug exports** include debugging support and are bigger and slower. Use them while testing.
- **Release exports** are optimized. Untick *Export With Debug* in the dialog.
- Detect the mode in code: `OS.is_debug_build()`, or `OS.has_feature("editor")` to know if you're running inside the editor.
- **Feature tags** (`OS.has_feature("windows")`, `"web"`, `"mobile"`) let you branch behavior per platform.

### 12. Project settings worth checking before exporting

- **Application → Config → Name and Icon.**
- **Application → Run → Main Scene** (an unset main scene means the exported game does nothing).
- **Display → Window:** base size, stretch mode, fullscreen defaults.
- **Rendering:** the renderer choice (Forward+, Mobile, Compatibility). Compatibility is the safest for web and old hardware.
- Version number: store it in a project setting such as `application/config/version` and show it in your UI.

### 13. Automating and distributing

- **Command line:** `godot --headless --export-release "Windows Desktop" build/game.exe` exports without opening the editor, which suits **CI** (e.g. GitHub Actions with a Godot Docker image).
- Commit `export_presets.cfg` (it's text). **Do not commit** keystores, passwords or signing credentials; `export_credentials.cfg` is kept separate for that reason, and should be git-ignored.
- **Distribution:** itch.io (simplest, supports a `butler` CLI uploader), Steam (needs the GodotSteam plugin and Steamworks), Google Play and App Store.

### 14. Pitfalls

1. **Saving to `res://`**, which works in the editor and fails in the exported game.
2. **Template version mismatch** with the editor version.
3. **Missing files in the export** because a resource is only loaded by a string path built at runtime. Godot can't detect those, so add them under the *Resources* filters (non-resource files need an include filter).
4. **Case-sensitive paths:** `Player.png` works on Windows and fails on Linux/Web if the code says `player.png`. Match the exact case.
5. **Opening the Web build via `file://`**, which won't work.
6. **No save version number**, which makes future migration painful.
7. **Trusting loaded `.tres` files** from outside sources.
8. **Forgetting to test an exported build**; things like paths and `user://` behave differently than in the editor.

### Related notes

- [Godot primer](godot-primer.md) — resources, nodes, and project basics.
- [Resources](godot-resources.md) — custom Resource authoring and reuse.
- [Project structure](godot-project-structure.md) — project files and paths.
- [Tips](godot-tips.md) — debugging and release workflow.

---

<a id="14-scripting-deep-dive"></a>
## 14. Scripting Deep Dive

*Source: `godot-scripting-deep-dive.md`*

## Godot Scripting Deep Dive

Last reviewed: 2026-12-01

### Related notes

- [Godot primer](godot-primer.md) — the node/scene model and essential GDScript overview.
- [Godot tips](godot-tips.md) — editor workflow and practical reminders.
- [State machines](godot-state-machines.md) — organizing behavior into explicit states.


Companion to [Godot Primer](godot-primer.md) (section 4). Assumes Godot 4.x. Each concept is briefly explained when introduced.

### 1. GDScript fundamentals

#### Variables, constants, and types

```gdscript
var health: Variant = 100   # dynamic type: can hold values of different types later
var speed: float = 6.0      # static type: assignments must be compatible with float
var jump := 5.0             # ":=" infers the type from the value (float here), then locks it
const MAX_HEALTH = 100      # constant: cannot change, evaluated at load time
```

**Why type things?** Types give the editor better autocomplete and let the parser catch many incompatible assignments before you run the game. Typed code can also be faster in some cases, but do not assume a measurable speedup without profiling.

Common built-in types: `int`, `float`, `bool`, `String`, `Vector2`, `Vector3` (a group of 2 or 3 floats, used for positions, directions, velocities), `Array`, `Dictionary`, `Color`, `NodePath`, and `Variant` (a value that can hold different types).

#### Typed collections

```gdscript
var enemies: Array[Enemy] = []                 # array that only accepts Enemy
var scores: Dictionary = {"alice": 10}         # key -> value lookup
```

An `Array` is an ordered list; a `Dictionary` is a lookup table. Typed arrays give you autocomplete on elements.

#### Control flow

```gdscript
if health <= 0:
    die()
elif health < 20:
    show_warning()

for i in 5:                 # 0,1,2,3,4
    print(i)
for enemy in enemies:       # iterate a collection
    enemy.alert()
while cooldown > 0.0:
    cooldown -= 0.1

match state:                # like switch, but with pattern matching; no fall-through
    "idle": play_idle()
    "run": play_run()
    _: pass                 # "_" is the default case
```

Indentation (tabs by default) defines blocks, as in Python.

#### Functions

```gdscript
func take_damage(amount: int, source: Node = null) -> void:
    health -= amount
    # `source` may be null when damage has no specific origin.
```

`-> void` means "returns nothing". `source: Node = null` is a parameter with a default value, so callers may omit it.

#### Enums

```gdscript
enum State { IDLE, RUN, JUMP }
var state: State = State.IDLE
```

An enum gives readable names to integer values, which is safer than raw strings or numbers for state tracking.

#### Inner classes and `class_name`

```gdscript
class_name Player           # registers this script as a global type named Player
extends CharacterBody3D
```

With `class_name`, other scripts can write `var p: Player`, and the type appears in the editor's "Create Node" dialog. Without it, you would have to `preload` the script file to reference it.

### 2. Annotations (the `@` keywords)

Annotations are instructions to the engine/editor attached to the line below them.

- `@export`: shows the variable in the Inspector so you can tune it without editing code. It also saves the value in the scene file.
- `@export_range(0, 100, 1)`: same, but with a slider and limits.
- `@export_enum("Easy", "Normal", "Hard")`: dropdown.
- `@export_group("Movement")`: groups the following exports under a collapsible heading.
- `@export var stats: ItemStats`: exports a custom Resource slot (drag a `.tres` into it).
- `@onready`: delays initialization until just before `_ready()`, once children exist.
- `@tool`: makes the script run **inside the editor**, not only in-game (useful for custom gizmos and editor tools; be careful, bugs can affect the editor itself).

```gdscript
@export_group("Movement")
@export_range(1.0, 20.0, 0.5) var speed := 6.0
@export var jump_velocity := 5.0
```

### 3. The full callback set

Beyond the ones in the primer:

- **`_init()`:** runs when the object is *constructed*, before it is in the tree. Children and the scene tree are not available. Use `_ready()` for almost everything.
- **`_enter_tree()` / `_exit_tree()`:** fire when the node joins or leaves the tree. `_enter_tree` runs parent-first (opposite of `_ready`), `_exit_tree` is where you clean up connections to things outside your scene.
- **`_ready()`:** called after this node and its children enter the tree. By default it runs only once for that node; removing and re-adding it does not run `_ready()` again unless you call `request_ready()` first.
- **`_process(delta)` vs `_physics_process(delta)`:** see primer. Rule of thumb: movement and collision in physics, camera smoothing/animation/UI in process.
- **`_input(event)` / `_unhandled_input(event)` / `_unhandled_key_input(event)`:** input flows through these in order; the first to mark the event handled stops it.
- **`_notification(what)`:** low-level hook for engine events (e.g. `NOTIFICATION_WM_CLOSE_REQUEST`, `NOTIFICATION_PAUSED`).

Callbacks can be turned on/off: `set_process(false)` stops `_process` for that node, which is a cheap optimization for idle nodes.

### 4. Finding and referencing nodes safely

```gdscript
$Mesh                          # relative path shortcut
$"Path/With Spaces/Node"       # quote if the name has spaces/special chars
%Player                        # Unique Name: right-click a node > "Access as Unique Name"
get_node("../Sibling")         # ".." = parent
get_parent()
get_tree().get_first_node_in_group("player")
```

**Why `%UniqueName` matters:** `$A/B/C` breaks the moment you reorganize the tree. A unique name is found anywhere inside the same scene regardless of position, so it survives refactoring.

**Exported node references** are the most robust option:

```gdscript
@export var target: Node3D     # assign by dragging in the Inspector
```

This makes the dependency explicit and visible instead of hidden in a string path.

### 5. Signals in depth

A signal is a named event a node can emit. Listeners subscribe by connecting a function (a **callable**) to it.

```gdscript
signal health_changed(new_value: int, max_value: int)   # signals can carry arguments

func take_damage(n: int) -> void:
    health -= n
    health_changed.emit(health, MAX_HEALTH)
```

Connecting in code:

```gdscript
player.health_changed.connect(_on_health_changed)
player.health_changed.connect(_on_health_changed, CONNECT_ONE_SHOT)  # auto-disconnect after first call
player.health_changed.disconnect(_on_health_changed)

func _on_health_changed(new_value: int, max_value: int) -> void:
    bar.value = float(new_value) / max_value
```

Connecting in the editor: select the node, open the **Node dock > Signals** tab, double-click a signal. This writes the connection into the `.tscn`. Prefer this for static connections between nodes in the same scene; prefer code for dynamically spawned nodes.

**Lambdas** (anonymous inline functions) work as listeners:

```gdscript
button.pressed.connect(func(): print("clicked"))
```

**Naming convention:** handlers are `_on_<NodeName>_<signal_name>` (e.g. `_on_timer_timeout`).

**Awaiting signals:** `await` pauses the function until a signal fires, without blocking the game:

```gdscript
func flash() -> void:
    modulate = Color.RED
    await get_tree().create_timer(0.1).timeout   # wait 0.1 s
    modulate = Color.WHITE

await animation_player.animation_finished
```

This is Godot's equivalent of Unreal's Delay node or latent actions, and it replaces most hand-written timers.

**Common pitfall:** connecting the same function twice raises an error; check `is_connected()` or connect once in `_ready()`.

### 6. Instancing scenes from code

```gdscript
const BULLET := preload("res://bullet/bullet.tscn")   # loaded at script-compile time

func shoot() -> void:
    var b := BULLET.instantiate()      # create a copy of the scene's node tree
    b.global_position = $Muzzle.global_position
    get_tree().current_scene.add_child(b)   # it is NOT alive until added to the tree
```

- **`preload(path)`:** loads at compile time; path must be a constant string. Fast, best for known assets.
- **`load(path)`:** loads at runtime; path can be a variable. Use for dynamic choices.
- **`instantiate()`:** makes a new live copy (like Unreal's SpawnActor).
- **`queue_free()`:** removes a node safely at the end of the current frame. Never call `free()` on a node in the tree unless you know why: other code may still be touching it this frame.
- **`global_position` vs `position`:** `position` is relative to the parent, `global_position` is in world space. Mixing them up is a very common bug when spawning things.

### 7. Math you will use constantly

- **`delta`:** seconds since last frame. Multiply any per-second quantity by it (`position.x += speed * delta`) so behavior doesn't depend on framerate.
- **`lerp(a, b, t)`:** linear interpolation, blends from a to b by t (0..1). `lerp(current, target, 5.0 * delta)` is a quick smoothing idiom.
- **`move_toward(from, to, step)`:** moves a value toward a target by at most `step`; ideal for acceleration/friction.
- **`clamp(x, min, max)`:** limits a value to a range.
- **`Vector3.normalized()`:** same direction, length 1. Needed so diagonal movement isn't faster.
- **`direction_to()`, `distance_to()`:** between two vectors/positions.
- **`look_at(target)`:** rotates a node to face a point.
- **Basis / Transform3D:** a node's `transform` holds its position + rotation + scale. `transform.basis.z` is the node's local Z axis in world space (remember forward is -Z).

### 8. Resources as data (custom resource scripts)

```gdscript
class_name ItemStats
extends Resource

@export var display_name: String
@export var damage: int = 1
@export var icon: Texture2D
```

Right-click in FileSystem > New Resource > ItemStats creates a `.tres` file you edit in the Inspector. Any script can then `@export var stats: ItemStats`. This separates **data** (resource) from **behavior** (node/script) and is the idiomatic way to define weapons, enemies, dialogue, etc.

### 9. Autoloads (global singletons) in practice

Project Settings > Globals (Autoload) > add a script/scene and give it a name, e.g. `Game`. It is then reachable everywhere as `Game.score`.

Good uses: game state, save/load, audio manager, scene transitions, a global **event bus** (a script holding only signals that unrelated nodes emit and listen to):

```gdscript
# events.gd (autoload named "Events")
extends Node
signal enemy_killed(enemy)
```

Bad uses: dumping everything global. Overuse makes code tangled and hard to test, because anything can touch anything.

### 10. Inheritance and composition

```gdscript
class_name Enemy
extends CharacterBody3D

var health := 10

func take_damage(n: int) -> void:
    health -= n
```

```gdscript
extends Enemy               # Goblin inherits everything from Enemy

func take_damage(n: int) -> void:
    super(n)                # call Enemy.take_damage(n) before adding behavior
    play_hurt_sound()
```

Scenes can also inherit (New Inherited Scene). **Composition** (small child nodes each doing one job, e.g. a `HealthComponent` node) is usually preferred over deep inheritance chains, and fits Godot's node model naturally.

### 11. Duck typing and safe calls

```gdscript
if body.has_method("take_damage"):
    body.take_damage(10)
if body is Enemy:           # type check
    body.alert()            # body is narrowed to Enemy inside this branch
if body.is_in_group("enemies"):
    print("An enemy entered the area")
```

This lets an `Area3D` hit anything that *can* take damage without knowing its exact class.

### 12. Debugging and tooling

- **`print()`, `print_debug()`, `push_warning()`, `push_error()`:** log to the Output panel; the last two also appear in the Debugger with a stack trace.
- **`assert(condition, "message")`:** stops a debug run if a condition you believe is true isn't.
- **Breakpoints:** click the gutter next to a line number; the game pauses there and the Debugger shows variables and the call stack.
- **Remote Scene tree:** inspect and edit live nodes while the game runs.
- **Profiler / Monitors (Debugger tab):** frame time per function, memory, draw calls, physics objects.
- **Debug > Visible Collision Shapes:** shows colliders at runtime, which solves a large share of "why isn't it colliding" questions.
- **Common error: `Invalid access to property or key on a base value of type 'Nil'`**: a variable is `null`, usually a node path that didn't resolve or an `@onready` used too early.

### 13. Performance habits

- Don't call `get_node`/`$` every frame; cache in an `@onready` variable.
- Disable processing on nodes that don't need it.
- Use typed GDScript.
- Prefer signals over polling (checking a condition every frame).
- Use object pooling (reuse bullets) only after profiling shows spawn cost is a real problem.

### 14. GDScript vs C# vs C++ (GDExtension)

- **GDScript:** tightest editor integration, fastest iteration, no compile step. Best default.
- **C#:** requires the .NET build of Godot; stronger tooling and raw speed for heavy logic; slightly more friction (compile step, some features lag behind GDScript).
- **GDExtension (C++/Rust):** native code loaded as a library, no engine recompile. For performance-critical systems or wrapping native libraries.

You can mix them in one project.

### 15. Style conventions (official style guide)

- Files and variables/functions: `snake_case` (`player_controller.gd`, `take_damage`)
- Classes and nodes: `PascalCase` (`class_name PlayerController`)
- Constants and enum values: `CONSTANT_CASE`
- Private-by-convention members start with `_` (`_velocity_cache`); GDScript has no true private.
- Order inside a script: `class_name`, `extends`, docstring, signals, enums, constants, `@export` vars, regular vars, `@onready` vars, built-in callbacks, public methods, private methods.

### 16. Common beginner pitfalls (checklist)

1. Forgetting `* delta` on per-second values.
2. Using `_process` for physics movement.
3. Using `$Node` in a variable initializer without `@onready`.
4. Forgetting `add_child()` after `instantiate()`.
5. Mixing `position` and `global_position`.
6. Shared Resources being edited unintentionally (use Make Unique / `duplicate()`).
7. Freeing a node with `free()` instead of `queue_free()`.
8. Collision not working because of missing CollisionShape or wrong layer/mask.
9. Assuming forward is +Z (it is -Z).
10. Not disconnecting signals from long-lived nodes to short-lived ones (leaks and errors).

---

<a id="15-state-machines"></a>
## 15. State Machines

*Source: `godot-state-machines.md`*

## Godot State Machines

Last reviewed: 2026-12-01

### Related notes

- [Godot primer](godot-primer.md) — nodes, scenes, and GDScript basics.
- [Godot animation](godot-animation.md) — AnimationTree setup and playback.
- [GDScript deep dive](godot-scripting-deep-dive.md) — signals and script organization.

### 1. Why state machines?

A character does different things at different times: idle, run, jump, fall, attack, get hurt. The naive approach is a pile of booleans (`is_jumping`, `is_attacking`, `is_hurt`) checked with nested `if`s. This breaks down fast: what happens if `is_jumping` and `is_attacking` are both true? Every new feature multiplies the number of combinations you must reason about.

A **state machine** fixes this with one rule: the object is in **exactly one state at a time**. Each state owns its own behavior, and the rules for moving between states are explicit. Bugs become local: "falling feels wrong" means you open the Fall state and nothing else.

Unreal equivalent: an Animation State Machine, or a hand-rolled enum plus switch in a Character class.

### 2. Level 1: enum + match (start here)

For a small controller, a single script is enough. An **enum** is a named list of constants; `match` is GDScript's switch statement.

```gdscript
extends CharacterBody3D

enum State { IDLE, RUN, JUMP, FALL }

var state: State = State.IDLE

@export var speed := 6.0
@export var jump_velocity := 5.0

func _physics_process(delta: float) -> void:
    match state:
        State.IDLE:
            _state_idle(delta)
        State.RUN:
            _state_run(delta)
        State.JUMP:
            _state_jump(delta)
        State.FALL:
            _state_fall(delta)
    move_and_slide()

func _change_state(new_state: State) -> void:
    if new_state == state:
        return
    state = new_state   # one place to hook enter/exit logic later

func _get_input_dir() -> Vector2:
    return Input.get_vector("move_left", "move_right", "move_up", "move_down")

func _apply_horizontal(dir: Vector2) -> void:
    velocity.x = dir.x * speed
    velocity.z = dir.y * speed

func _state_idle(delta: float) -> void:
    _apply_horizontal(Vector2.ZERO)
    if not is_on_floor():
        _change_state(State.FALL)
    elif Input.is_action_just_pressed("jump"):
        velocity.y = jump_velocity
        _change_state(State.JUMP)
    elif _get_input_dir() != Vector2.ZERO:
        _change_state(State.RUN)

func _state_run(delta: float) -> void:
    var dir := _get_input_dir()
    _apply_horizontal(dir)
    if not is_on_floor():
        _change_state(State.FALL)
    elif Input.is_action_just_pressed("jump"):
        velocity.y = jump_velocity
        _change_state(State.JUMP)
    elif dir == Vector2.ZERO:
        _change_state(State.IDLE)

func _state_jump(delta: float) -> void:
    velocity += get_gravity() * delta
    _apply_horizontal(_get_input_dir())
    if velocity.y <= 0.0:
        _change_state(State.FALL)

func _state_fall(delta: float) -> void:
    velocity += get_gravity() * delta
    _apply_horizontal(_get_input_dir())
    if is_on_floor():
        _change_state(State.IDLE)
```

**Pros:** one file, easy to read, no extra nodes.
**Cons:** the file grows with every state, and states can't be reused between characters (player, enemy).

### 3. Level 2: nodes as states (the idiomatic Godot way)

Because everything in Godot is a node, a state can be a **child node with its own script**. The state machine is a parent node that tracks which child is active.

```
Player (CharacterBody3D)
├── StateMachine (Node)          <- state_machine.gd
│   ├── Idle (Node)              <- idle.gd, extends State
│   ├── Run (Node)               <- run.gd, extends State
│   ├── Jump (Node)
│   └── Fall (Node)
├── MeshInstance3D
└── CollisionShape3D
```

#### Base class: `state.gd`

```gdscript
class_name State
extends Node

## Emitted when this state wants to hand control to another state.
## The argument is the NODE NAME of the target state (e.g. "Run").
signal transition_requested(next_state: StringName)

var actor: CharacterBody3D   # the Player, injected by the StateMachine

func enter() -> void:
    pass

func exit() -> void:
    pass

func physics_update(_delta: float) -> void:
    pass
```

`class_name State` registers a global type name so other scripts can say `extends State` or type a variable as `State`. The `##` comments are doc comments that show up in the editor's help tooltips.

#### The machine: `state_machine.gd`

```gdscript
class_name StateMachine
extends Node

@export var initial_state: State

var current: State

func _ready() -> void:
    # The actor is our parent (the Player). Children of ours are the states.
    var actor := get_parent() as CharacterBody3D
    for child in get_children():
        if child is State:
            child.actor = actor
            child.transition_requested.connect(_on_transition_requested)
    current = initial_state
    current.enter()

func _physics_process(delta: float) -> void:
    current.physics_update(delta)

func _on_transition_requested(next_state: StringName) -> void:
    var next := get_node_or_null(NodePath(next_state)) as State
    if next == null:
        push_warning("Unknown state: %s" % next_state)
        return
    current.exit()
    current = next
    current.enter()
```

Notes on what is happening:

- `@export var initial_state: State` lets you drag the starting state node into the Inspector.
- The states **never reference each other or the machine directly**. They emit `transition_requested` (signals up) and the machine listens (calls down). This is the "call down, signal up" rule from the primer applied.
- `get_node_or_null` returns `null` instead of crashing when the name doesn't exist, so a typo gives a readable warning.
- `push_warning` prints a yellow warning with a stack trace in the debugger.

#### A concrete state: `run.gd`

```gdscript
extends State

@export var speed := 6.0

func physics_update(delta: float) -> void:
    var dir := Input.get_vector("move_left", "move_right", "move_up", "move_down")
    actor.velocity.x = dir.x * speed
    actor.velocity.z = dir.y * speed
    actor.move_and_slide()

    if not actor.is_on_floor():
        transition_requested.emit(&"Fall")
    elif Input.is_action_just_pressed("jump"):
        transition_requested.emit(&"Jump")
    elif dir == Vector2.ZERO:
        transition_requested.emit(&"Idle")
```

`&"Fall"` is a **StringName** literal: an interned string that is faster to compare than a normal String. Godot uses it for node names, signal names and input actions.

**Pros:** each state is small and focused, reusable across characters, tweakable per state through `@export` in the Inspector.
**Cons:** more files and nodes; overkill for a 3-state prototype.

### 4. Which to choose?

| Situation | Use |
|---|---|
| Prototype, under ~5 states | enum + match |
| Player with many abilities, enemies sharing states | nodes as states |
| Purely visual animation transitions (blend walk to run) | AnimationTree (see [Godot animation](godot-animation.md)) |

Keep gameplay state in code and visual playback in an `AnimationTree`; see [Godot animation](godot-animation.md) for driving its state machine.

### 5. Design tips

- **Enter/exit hooks matter.** `enter()` is where you start an animation, reset a timer, or apply a one-time impulse (the jump velocity). `exit()` is where you clean up. This is the main reason to move beyond plain `if` chains.
- **Gravity placement.** Decide once whether gravity lives in each state or in the actor. Applying it in the actor (always, before the state runs) avoids forgetting it in a new state.
- **Coyote time and jump buffering** (forgiving platformer feel) are easy to add as timers inside Fall and Jump states:
  - *Coyote time:* allow a jump for ~0.1s after walking off a ledge.
  - *Jump buffering:* if jump is pressed ~0.1s *before* landing, jump on landing.
- **Print the current state** in a `Label` while developing. Most state bugs are visible instantly this way.
- **Hierarchical states:** if Run and Walk share code, make a base `GroundState` that extends `State`, and have both extend it. Inheritance gives you shared behavior without duplication.
- **Pushdown / state stack:** for "go back to what I was doing" (e.g. hurt, then return to previous state), keep an array of states and push/pop.

### 6. Common mistakes

1. **Transitioning every frame.** A state that emits a transition each tick causes flicker. Ensure the condition is genuinely exclusive.
2. **Forgetting `move_and_slide()`** in a state, so the character never moves.
3. **States holding stale data.** Reset in `enter()`, not in `_ready()`, since a state is entered many times.
4. **States reaching into each other.** Route everything through the machine.
5. **Using `_physics_process` in state nodes too.** Only the machine should tick; otherwise inactive states keep running. (This is why `State` uses `physics_update`, a plain function, instead of the engine callback.)

---

<a id="16-terrain"></a>
## 16. Terrain

*Source: `godot-terrain.md`*

## Godot Terrain Solutions

Companion to [project structure](godot-project-structure.md) and [raycasting](godot-raycasting.md). Godot has **no built-in terrain sculpting/editor workflow** like Unreal's Landscape; it does provide terrain-related building blocks such as `HeightMapShape3D`. Choose an approach depending on your game. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Terrain3D Asset Library listing checked; addon compatibility changes by release).

Related notes: [project structure](godot-project-structure.md), [raycasting](godot-raycasting.md), and [AI/navigation](godot-ai.md).

---

### 1. First question: what kind of terrain?

| Your game | Best approach |
|---|---|
| Flat levels with props (tilted top-down, arena) | **Plain meshes + collision** (floor plane, modeled in Blender) |
| Hills and valleys, hand-sculpted | **Heightmap terrain** (addon) |
| Huge open world | **Heightmap terrain with LOD/streaming** (addon) |
| Caves, digging, overhangs | **Voxel terrain** (addon) |
| Randomly generated each run | **Procedural mesh from noise** (code) |
| 2D | **TileMapLayer** |

For a tilted top-down game with modest levels, the first option is usually the best: modeled level geometry in Blender, imported as `.glb`, with collision. It is simple, fast and looks exactly as authored.

---

### 2. Heightmap basics (how most terrain works)

A **heightmap** is a grayscale image where each pixel's brightness is the ground height at that spot: black = low, white = high. The terrain mesh is a grid of vertices, each pushed up by the matching pixel.

- **Pros:** compact, easy to sculpt and generate, easy collision (`HeightMapShape3D`).
- **Cons:** one height per XY position, so **no caves or overhangs**.

Godot ships `HeightMapShape3D` for collision from a height array, but nothing to sculpt or render it for you. That is where addons come in.

---

### 3. Addons worth knowing

Verify current status and Godot version support in the **AssetLib** (top of the editor) or on GitHub before committing to one; addons move fast.

- **[Terrain3D](https://godotengine.org/asset-library/asset/5572)** (C++ GDExtension): editable heightmap terrain with GPU-driven clipmap mesh, sculpting, texture painting, foliage instancing, and LOD. The Asset Library listing for v1.1.0 says it targets Godot 4.5–4.8+ on Windows, Linux, macOS, and mobile; verify the current release notes and platform caveats before choosing a build. It is designed for large terrain, but that does not make terrain unlimited: collision generation, visible/detail density, texture memory, foliage, and draw distance still cost CPU/GPU/memory. GDExtension binaries are version/platform-specific, and unsupported renderers/platforms may need special handling.
- **Zylann's HTerrain** (GDScript/C++): older, widely used heightmap terrain with painting and detail layers.
- **Zylann's Voxel Tools**: voxel terrain, caves, digging, Minecraft-like or smooth voxel surfaces. Heavier but the only real option for destructible 3D terrain.

**Installing an addon:** put it in `res://addons/`, then **Project -> Project Settings -> Plugins** and tick Enable. Some (GDExtension) need a platform binary matching your OS: check macOS support (Apple Silicon vs Intel) in the release notes before relying on one.

---

### 4. Procedural terrain from noise

`FastNoiseLite` is a built-in resource that generates smooth pseudo-random values; sampling it at (x, z) gives a height.

```gdscript
extends MeshInstance3D

@export var size := 64
@export var height_scale := 8.0
@export var noise: FastNoiseLite

func _ready() -> void:
	if noise == null:
		noise = FastNoiseLite.new()
		noise.frequency = 0.02
	mesh = _build_mesh()
	_build_collision()

func height_at(x: float, z: float) -> float:
	return noise.get_noise_2d(x, z) * height_scale

func _build_mesh() -> ArrayMesh:
	var st := SurfaceTool.new()
	st.begin(Mesh.PRIMITIVE_TRIANGLES)
	for z in size:
		for x in size:
			var a := Vector3(x,     height_at(x, z),         z)
			var b := Vector3(x + 1, height_at(x + 1, z),     z)
			var c := Vector3(x,     height_at(x, z + 1),     z + 1)
			var d := Vector3(x + 1, height_at(x + 1, z + 1), z + 1)
			for v in [a, b, c, b, d, c]:
				st.add_vertex(v)
	st.generate_normals()
	return st.commit()

func _build_collision() -> void:
	create_trimesh_collision()   # builds a StaticBody3D with a concave shape
```

**What each piece does:**
- `FastNoiseLite.get_noise_2d(x, z)` returns about -1 to 1; multiply for height.
- `frequency` controls feature size (lower = broader hills). Layer octaves (`fractal_octaves`) for detail.
- `SurfaceTool` builds a mesh vertex by vertex; `generate_normals()` computes lighting normals.
- `create_trimesh_collision()` makes exact collision from the mesh. Fine for static terrain; for large grids prefer `HeightMapShape3D`.
- The winding order (vertex order of each triangle) decides which side is visible. If the terrain looks invisible from above, reverse the order.

This simple version has no chunking; for big worlds split into chunks and build them on a thread.

---

### 5. Modeled terrain from Blender

1. Model or sculpt in Blender, export as `.glb` (Godot's preferred format).
2. In Godot, double-click the `.glb` to open **Advanced Import Settings**.
3. Tick **Generate -> Physics** (or add collision in the scene tree) to get collision shapes.
4. For large static meshes use **Trimesh** (concave) collision. Never use a concave shape on a moving `RigidBody3D`; it is only for static geometry.

Good for hand-crafted levels. You get full artistic control, caves and overhangs included.

---

### 6. Texturing terrain

A single huge texture looks blurry up close. Terrain tools use **splat maps**: several tiling textures (grass, rock, sand) blended by a mask. Addons handle this. For DIY:

- Write a **shader** that mixes textures by height or slope (`NORMAL.y` is near 1 on flat ground, lower on cliffs: rock on steep slopes, grass on flat).
- **Triplanar mapping** (a checkbox on `StandardMaterial3D`: Albedo -> Triplanar) projects textures from three axes so cliffs don't stretch.

---

### 7. Foliage and scatter

Thousands of individual grass or tree nodes kill performance. Use **`MultiMeshInstance3D`**: one mesh drawn many times with per-instance transforms in a single draw call. Addons like Terrain3D include instancers; for DIY, fill a `MultiMesh` with transforms placed by raycasting down onto the ground (see [raycasting](godot-raycasting.md)).

---

### 8. Navigation on terrain

AI (see [AI](godot-ai.md)) needs a `NavigationRegion3D` with a navigation mesh baked from your terrain geometry. Bake after the terrain is final; for procedural terrain, bake at runtime with `NavigationServer3D` or the region's `bake_navigation_mesh()`.

---

### 9. Limits and performance trade-offs

Terrain is not free just because the surface is represented by a heightmap. A heightmap stores only one elevation for each horizontal coordinate, so it cannot represent caves or overhangs. Voxel terrain can represent those shapes but has more complex generation, collision, and memory costs. A hand-authored mesh is predictable and efficient for a small fixed level, but less convenient to sculpt or stream.

- **Chunking/LOD** reduce work for distant terrain, but add seams, transitions, and authoring complexity; measure on target hardware.
- **Collision has a cost too.** Avoid generating collision for all distant terrain when a local/dynamic collision area is enough. Prefer heightmap collision for broad static heightfields; concave trimesh collision is suitable for static geometry, not moving rigid bodies.
- **Foliage density, texture count/resolution, shadows, and visibility distance** trade visual richness for GPU and memory use. Instance foliage (e.g. `MultiMeshInstance3D`) rather than creating a node for each blade.
- Prefer baked lighting and occlusion culling only where they fit the level and renderer; they are not universal fixes.

Terrain3D's Asset Library listing documents clipmap rendering, up to 10 LOD levels, foliage instancing, and large variable-sized regions. Those are capabilities, not a guarantee of a particular frame rate; profile the actual project, target renderer, and device.

---

### 10. 2D terrain

Use **`TileMapLayer`** with a `TileSet`: paint tiles in the editor. **Terrains** in the TileSet (autotiling) pick the correct edge and corner tiles automatically. Add physics layers to tiles for collision. For caves or destructible 2D, edit tiles at runtime with `set_cell()`.

---

### 11. Common mistakes

1. **Expecting a built-in terrain tool.** There isn't one.
2. **Choosing heightmaps for caves.** Heightmaps cannot do overhangs.
3. **Concave collision on moving bodies.**
4. **Texture stretching on slopes.** Use triplanar.
5. **One node per blade of grass.** Use MultiMesh.
6. **Addon binary missing for your OS or chip.** Check Apple Silicon support.
7. **Building terrain on the main thread** for large sizes, causing freezes.
8. **Skipping the navmesh bake.**

---

### 12. Recommendation for you

For a tilted top-down game: start with modeled or simple mesh levels plus collision. Only reach for Terrain3D if you need sculpted open landscapes, and Voxel Tools only if you need digging.

---

<a id="17-tips"></a>
## 17. Tips

*Source: `godot-tips.md`*

## Godot Tips

Last reviewed: 2026-12-01

### Related notes

- [Primer](godot-primer.md) and [Scripting deep dive](godot-scripting-deep-dive.md) — Godot concepts and GDScript explained.
- [State machines](godot-state-machines.md) — structuring behavior.
- [Animation](godot-animation.md), [Camera](godot-camera.md), [UI](godot-ui.md), [Save/load/export](godot-save-load-export.md), [AI](godot-ai.md), and [Game flow](godot-gameflow.md) — focused topic guides.

Short, practical habits. Longer explanations live in those topic notes.

**Shortcut notation:** macOS first, then Windows/Linux. `Cmd` (⌘) on Mac corresponds to `Ctrl` on Windows/Linux, and `Option` (⌥) corresponds to `Alt`. For example, `Cmd+S` / `Ctrl+S`. Bindings can vary by Godot version and editor settings; verify them in **Editor → Editor Settings → Shortcuts**.

### Editor shortcuts

| macOS | Windows / Linux | What it does |
|---|---|---|
| `F5` | `F5` | Run the project (main scene) on either platform |
| `F6` | `F6` | Run the **currently open** scene, great for testing in isolation |
| `Cmd+D` | `Ctrl+D` | Duplicate the selected node(s) |
| `Cmd+A` | `Ctrl+A` | Add a child node to the selected node (Scene dock) |
| `Enter` (Finder-style) or `F2` | `F2` | Rename the selected node |
| `Cmd+Shift+A` | `Ctrl+Shift+A` | Instantiate a scene as a child node |
| `Cmd+K` | `Ctrl+K` | Comment/uncomment lines in the script editor |
| `Cmd+Shift+F` | `Ctrl+Shift+F` | Find in all files |
| `Cmd+Click` on a symbol | `Ctrl+Click` | Jump to its definition |
| `Ctrl+Space` | `Ctrl+Space` | Force autocomplete (Ctrl on both; Cmd+Space is Spotlight on Mac) |
| `Cmd+S` / `Cmd+Option+S` | `Ctrl+S` / `Ctrl+Shift+Alt+S` | Save scene / save all scenes |
| `Q W E R` | `Q W E R` | Select / Move / Rotate / Scale tool in the viewport |

**Verify on your machine:** the exact bindings differ between Godot versions and change when you rebind keys. The authoritative list is **Editor → Editor Settings → Shortcuts** (on Mac the Editor menu is under the `Godot` app menu: Godot → Editor Settings). Search for an action there and you will see its binding for your OS. The F5/F6 keys are the safest to remember because they are the same everywhere; some Mac keyboards need `Fn` held for F-keys.

### Drag and drop tricks

- **Drag a node from the Scene dock into a script** to paste its `$Path`. Hold `Cmd` (Mac) / `Ctrl` (Windows) while dropping to get a `@onready` variable line.
- **Drag a node into an `@export` slot** in the Inspector to assign a node reference.
- **Drag a scene from the FileSystem into the viewport** to instance it where you drop it.
- **Drag a resource file onto a property** (a texture onto `texture`) to assign it.

### Scene and node habits

- **Right-click a node → Access as Unique Name** (`%Name`) so scripts keep working when you rearrange the tree.
- **Right-click → Save Branch as Scene** to turn part of a scene into a reusable scene.
- **Right-click → Change Type** to swap a node's type without rebuilding it.
- **Build small scenes.** One scene per thing (Player, Enemy, Bullet, Coin). Test each alone with the run-current-scene shortcut.
- **Name nodes clearly.** The name is part of paths, signals and debugging output.
- **Group related nodes** under plain `Node`, `Node2D` or `Node3D` parents to keep the tree tidy.
- **Use Editable Children sparingly.** Prefer exposing what you need through `@export` variables on the scene's root script.

### Scripting habits

- **Use types** (`var speed: float`, `var dir := Vector3.ZERO`) for better editor hints and earlier type-error feedback. See [GDScript types](godot-scripting-deep-dive.md#1-gdscript-fundamentals).
- **Use `print()` freely while learning**, and `print_debug()` for the file and line. Remove noise later.
- **`push_warning()` and `push_error()`** show up in the debugger with stack traces, better than plain print for real problems.
- **`assert(condition, "message")`** documents assumptions; it triggers in debug builds only.
- **Never hard-code input keys.** Use Input Map actions.
- **Put collision-based movement in `_physics_process`, visuals in `_process`.** See the [callback overview](godot-scripting-deep-dive.md#3-the-full-callback-set).
- **Multiply per-second changes by `delta`** (speed, rotation, timers) so they do not depend on frame rate. See [frame-time math](godot-scripting-deep-dive.md#7-math-you-will-use-constantly).
- **Prefer signals over polling.** Don't check every frame if something can announce when it changes.
- **Expose tuning values with `@export`** to edit them in the Inspector; see [annotations](godot-scripting-deep-dive.md#2-annotations-the--keywords).
- **Use `class_name`** when a script should have a globally recognized type; see [class names](godot-scripting-deep-dive.md#1-gdscript-fundamentals).

### Live tweaking

- While the game runs, open the **Remote** tab in the Scene dock. Select a node and change properties in the Inspector. The change is live and **not saved**, so note values you like and re-enter them in the editor scene.
- Enable **Debug → Visible Collision Shapes** to see colliders. Most "why isn't it colliding" bugs become obvious.
- **Debug → Visible Navigation** does the same for navigation meshes (important for the AI guide).
- **Debug → Synchronize Scene Changes** pushes editor changes into the running game.

### Debugging workflow

1. **Read the red error text.** It names the script, the line, and often the cause.
2. A `Nil` error ("Invalid access to a property on a base object of type 'Nil'") means a variable is empty: a wrong node path, a node not yet in the tree, or a missing export assignment.
3. **Click a breakpoint margin** (the dot left of a line number) to pause there and inspect variables in the Debugger.
4. Use the **Profiler** and **Monitors** tabs in the Debugger to check frame time, memory and node counts before guessing about performance.
5. A growing **Object count / Orphan nodes** number means you create nodes but never free them. Use `queue_free()`.

### Project organization

```
res://
├── scenes/        (player/, enemies/, levels/, ui/)
├── scripts/       (or keep each script next to its scene)
├── assets/        (art/, audio/, fonts/)
├── resources/     (.tres data: items, themes, stats)
└── autoloads/     (global scripts)
```

- Use **`snake_case` for file and folder names**. **This matters especially for you:** macOS filesystems are usually case-insensitive, so `Player.png` and `player.png` are the same file on your Mac. Windows behaves the same. Linux and Web exports are case-sensitive, so a case mismatch works on your machine and breaks in the export.
- Keep a scene and its script together and named the same (`player.tscn`, `player.gd`).
- **Don't move or rename files outside the editor.** Doing it in the FileSystem dock updates references automatically; doing it in Finder or Explorer can break them.

### Git and version control

- **Commit:** `project.godot`, `.tscn`, `.gd`, `.tres`, `*.import`, assets, `export_presets.cfg`.
- **Ignore:** `.godot/` (the import cache), export output folders, keystores and credentials.
- **Ignore `.DS_Store`** (macOS Finder metadata) so it never lands in the repo.
- Godot can generate a `.gitignore` for you when you choose Git as the version control plugin in the Project Manager.
- **Commit small and often.** Scene files are text but can produce large diffs if you shuffle many nodes at once.
- **Use branches for experiments.** Merge conflicts in `.tscn` files are usually resolvable by hand since they are readable text.
- Add a `.gitattributes` with `* text=auto eol=lf` to avoid line-ending churn when you work on both macOS and Windows.

### Performance reminders

- Cache node lookups in `@onready` variables instead of calling `get_node` / `$` every frame. See the [node-reference guide](godot-scripting-deep-dive.md#4-finding-and-referencing-nodes-safely).
- Turn off processing on nodes that do not need it: `set_process(false)` stops per-frame `_process` callbacks.
- Use **`MultiMeshInstance3D`** (or `MultiMeshInstance2D` in 2D) for thousands of identical objects, such as grass or repeated effects.
- Reuse (pool) frequently spawned objects instead of instancing and freeing every time.
- Profile first. Measure the problem before optimizing.

### Learning and ecosystem

- **The in-editor help:** press `F1` (or open Help if your OS captures it), or use `Cmd+Click` / `Ctrl+Click` on a class name to open its offline class reference.
- **Official docs:** docs.godotengine.org. Pick the version that matches your editor.
- **Asset Library** (the AssetLib tab in the editor) for plugins and demos. Read a plugin's code before trusting it.
- **Official demo projects** (`godot-demo-projects` on GitHub) show idiomatic examples of nearly every feature.
- **Read other people's scenes.** Everything is text and node-based, so open-source Godot projects are easy to learn from.

### macOS and Windows notes

- **Gatekeeper:** on Mac, an exported game that isn't signed and notarized triggers a warning on other people's machines. Fine for testing on your own Mac (see `godot-save-load-export.md`).
- **Windows SmartScreen** gives a similar warning for unsigned `.exe` files.
- **Mac F-keys:** if F5/F6 trigger brightness or media, hold `Fn` or enable "Use F1, F2 etc. keys as standard function keys" in System Settings → Keyboard.
- **Moving the project between machines:** use Git, not a shared folder. The `.godot/` cache is machine-specific and regenerates on first open.

### Mindset

- **Think in scenes.** If a thing could appear more than once, or be tested alone, it is a scene.
- **Call down, signal up.** Parents command children; children announce events.
- **Data in Resources, behavior in Nodes.**
- **Start with the smallest working version**, then add one feature at a time. Get the character moving and jumping before building the world around it.

---

<a id="18-ui"></a>
## 18. Ui

*Source: `godot-ui.md`*

## Godot UI (Control nodes)

Last reviewed: 2026-12-01

Companion to `godot-primer.md`. Covers how Godot builds interfaces: Control nodes, anchors, containers, themes, and wiring UI to gameplay.

### 1. The mental model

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

### 2. Common Control nodes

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

### 3. Layout: anchors, margins and containers

This is the part that confuses newcomers most. There are two ways to position controls.

#### Anchors (manual layout)

An **anchor** pins a side of a control to a fraction of its parent's rectangle: `0.0` is the left/top edge, `1.0` is the right/bottom edge. A control anchored to the bottom-right stays in the bottom-right when the window resizes. The toolbar's **Anchor Preset** menu sets these for you (Top Left, Center, Full Rect, etc.). **Full Rect** makes a control fill its parent, which is what you want for a root UI node.

#### Containers (automatic layout)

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

#### Size flags

Inside a container, a child's **Size Flags** tell the container what to do with it:

- **Fill:** stretch to fill the space allotted.
- **Expand:** ask for any leftover space in the container.
- **Shrink Center / End:** keep minimum size, aligned.

A common recipe: put a `Label` and a `Control` spacer in an `HBoxContainer`, and set the spacer to **Expand** to push things apart.

Controls also have a **Custom Minimum Size** that stops containers from squeezing them smaller.

### 4. Themes

A **`Theme`** is a resource that holds fonts, colors, spacing constants and **StyleBoxes** (the backgrounds/borders of controls). Assign a theme to a top-level control and every child inherits it, like a CSS cascade.

- **StyleBoxFlat:** a rounded, colored rectangle with borders and shadows, with no image needed.
- **StyleBoxTexture:** a 9-slice image (the corners stay fixed, the middle stretches).
- **Theme Type Variations:** named variants (e.g. a "DangerButton" based on Button).
- Set one project-wide theme in **Project Settings → GUI → Theme → Custom**.

Per-control overrides exist in the Inspector under *Theme Overrides*, handy for one-offs, but a shared theme keeps the game consistent.

### 5. Signals: connecting UI to code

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

### 6. Connecting a HUD to gameplay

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

### 7. Focus, keyboard and gamepad navigation

Controls can have **focus**: the one control that receives keyboard/gamepad input. The built-in actions `ui_up`, `ui_down`, `ui_accept`, `ui_cancel` drive navigation between focusable controls. For gamepad support:

- Call `grab_focus()` on the first button when a menu opens, or nothing is selected.
- Set **Focus Neighbors** in the Inspector if the automatic order is wrong.
- Style the focus state in the theme so players can see the selection.

### 8. Mouse input and mouse filter

Each Control has a **Mouse Filter**:

- **Stop:** consumes mouse events (default for buttons).
- **Pass:** handles the event but also lets it continue to controls beneath.
- **Ignore:** this control does not receive mouse input; the event can pass through it to controls underneath.

A full-screen decorative `Control` set to *Stop* will **block clicks to everything under it**. Set decorative elements to **Ignore**. This is the cause of the classic "my button doesn't respond" bug.

In gameplay code, use `_unhandled_input` so clicks on UI don't also trigger game actions.

### 9. Pausing and menus

`get_tree().paused = true` freezes nodes whose **Process Mode** is *Inherit/Pausable*. Set your pause menu's **Process Mode to *When Paused*** (or *Always*) so it still works while the game is frozen.

Set the node running this handler (or an ancestor) to **Process Mode: Always** if it must receive the key while paused; set the pause menu to **When Paused** so its controls remain interactive.

```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("pause"):
        get_tree().paused = not get_tree().paused
        $PauseMenu.visible = get_tree().paused
```

### 10. Scaling to different screen sizes

In **Project Settings → Display → Window → Stretch**:

- **Mode `disabled`:** no scaling; UI is pixel-exact.
- **Mode `canvas_items`:** scales 2D/UI to fit the window. Best for most 2D and UI-heavy games.
- **Mode `viewport`:** renders at the base resolution and upscales the image. Best for pixel art.
- **Aspect:** `keep`, `expand` etc. decide what happens with different aspect ratios. `expand` plus anchors/containers lets the UI adapt to ultrawide screens.

Set a sensible **base window size** (e.g. 1920x1080) and build the UI at that size.

### 11. World-space and in-3D UI

- **Floating health bars over enemies:** use a `Sprite3D` or `Label3D`, or put Controls in a `SubViewport` and show it on a `Sprite3D`/`MeshInstance3D`.
- **Project a 3D position to screen:** `camera.unproject_position(world_pos)` gives the 2D screen point, handy for placing a marker over an object. Check `camera.is_position_behind(world_pos)` first.

### 12. Pitfalls

1. **Moving a container's child by hand.** The container resets it on the next layout pass. Change the container, margins or flags instead.
2. **Mouse Filter *Stop* on decorative nodes** blocking buttons.
3. **No focus on menu open**, so gamepad users can't navigate.
4. **Pause menu paused along with the game** because Process Mode wasn't changed.
5. **Hard-coded pixel positions** that break on other resolutions.
6. **HUD referencing the player by a long path** (`get_node("../../Player")`) that snaps when the tree changes. Use signals or exports.
7. **Drawing UI directly under the game world** instead of a CanvasLayer, so it moves with the camera.
8. **Updating text every frame** in `_process` when a signal on change would do.

### Related notes

- [Godot primer](godot-primer.md) — node and scene fundamentals.
- [Scripting deep dive](godot-scripting-deep-dive.md) — signals and event buses.
- [Game flow](godot-gameflow.md) — scene transitions and menus.
- [Animation](godot-animation.md) — animating controls and UI feedback.

---

<a id="19-vfx"></a>
## 19. Vfx

*Source: `godot-vfx.md`*

## Godot VFX (Visual Effects)

Companion to `godot-primer.md`. Covers particles, shaders, lights, post-processing and common effect recipes. Unreal equivalents: Niagara/Cascade, Materials, Post Process Volume. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Godot 4.x; verify version-specific APIs against the docs)


**Default shortcuts:** macOS first: **Cmd+R** runs the current scene; Windows/Linux: **F6**. To run the project, use **Cmd+B** on macOS or **F5** on Windows/Linux. These are Godot 4.x editor defaults; check Editor > Editor Settings > Shortcuts if customized. See [Godot’s default key mapping](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [running the current scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html).

Related notes: [coroutines and tweening](godot-coroutines-tweening.md), [camera effects](godot-camera.md), [audio](godot-audio.md), and [animation](godot-animation.md).

---

### 1. The toolbox

| Tool | Good for |
|---|---|
| **Particles** (`GPUParticles`, `CPUParticles`) | Fire, smoke, sparks, dust, rain, hit bursts |
| **Shaders** | Dissolves, outlines, water, glow, distortion, custom materials |
| **Tweens / AnimationPlayer** | Flashes, scale pops, screen shake, fades |
| **Lights and Environment** | Glow, fog, color grading, mood |
| **Meshes with animated materials** | Slashes, beams, shockwaves |
| **Decals** | Bullet holes, blood, footprints |

---

### 2. Particles

#### GPU vs CPU
- **`GPUParticles3D/2D`:** simulated on the graphics card. Thousands of particles cheaply, the default choice.
- **`CPUParticles3D/2D`:** simulated on the processor. Fewer features but works on weak hardware and some web targets. You can convert between them: select the node, then the **Particles** menu in the toolbar -> **Convert to CPUParticles**.

#### Setting up GPU particles
1. Add a `GPUParticles3D`.
2. In the Inspector, **Process Material -> New ParticleProcessMaterial**. This controls motion.
3. **Draw Pass 1 -> New QuadMesh** (a flat square for each particle) and give it a material with a texture, typically with **Billboard** mode on so it faces the camera, and a transparent blend mode (additive for fire/glow).

Key `ParticleProcessMaterial` settings:

| Section | What it does |
|---|---|
| **Emission Shape** | Where particles spawn: point, sphere, box, ring |
| **Direction / Spread** | Initial direction and cone width |
| **Initial Velocity** | Speed range at spawn |
| **Gravity** | Constant acceleration (negative Y for smoke rising) |
| **Damping** | Slows particles over time |
| **Scale (+ Curve)** | Size, and size over lifetime (shrink to nothing) |
| **Color Ramp** | `Gradient` that recolors and fades particles over life |
| **Turbulence** | Noisy swirling motion (smoke, magic) |

Node properties:
- **Amount:** how many particles exist at once.
- **Lifetime:** seconds each lives.
- **One Shot:** emit one burst and stop (explosions, impacts). Off = continuous.
- **Explosiveness:** 0 = spread evenly across the lifetime; 1 = all at once.
- **Local Coords:** off (default) = particles stay in the world when the emitter moves (trail); on = they move with the emitter.
- **Emitting:** toggle in code to start/stop; for one-shots set `emitting = true` to replay (use `restart()` to force).

#### One-shot burst scene pattern
Make a scene `hit_effect.tscn` with a one-shot particle node, then:
```gdscript
func spawn_effect(scene: PackedScene, pos: Vector3) -> void:
	var fx := scene.instantiate() as GPUParticles3D
	get_tree().current_scene.add_child(fx)
	fx.global_position = pos
	fx.emitting = true
	fx.finished.connect(fx.queue_free)   # `finished` fires after a one-shot completes
```
For a one-shot `GPUParticles3D`, `finished` is emitted after all active particles finish, so it is the reliable cleanup point rather than a guessed timer. Confirm signal availability in the class reference for the exact Godot version you target.

#### Testing
Select the node and use the **Particles** toolbar at the top of the viewport to restart the preview. Watching it loop in the editor is the fastest way to tune.

#### Sub-emitters and trails
Particles can spawn other particles (sub-emitters) and leave ribbon **trails** (enable Trail in the node, use a mesh designed for it). Useful for fireworks and magic.

---

### 3. Shaders

A **shader** is a small program run on the GPU for every vertex or pixel. Godot's shading language resembles GLSL.

Create: select a mesh/sprite -> Material -> New **ShaderMaterial** -> Shader -> New Shader (choose type: Spatial for 3D, CanvasItem for 2D, Particles, Sky, Fog).

A tiny CanvasItem example: flash white on hit. For tween sequencing and parameter animation, see the [canonical tweening note](godot-coroutines-tweening.md).
```glsl
shader_type canvas_item;

uniform float flash : hint_range(0.0, 1.0) = 0.0;
uniform vec4 flash_color : source_color = vec4(1.0);

void fragment() {
	vec4 tex = texture(TEXTURE, UV);
	COLOR = vec4(mix(tex.rgb, flash_color.rgb, flash), tex.a);
}
```
- `uniform` exposes a value to the Inspector and to code.
- `fragment()` runs per pixel; `vertex()` runs per vertex.
- `mix(a, b, t)` blends from a to b.

Set it from code, and animate with a tween:
```gdscript
var mat := sprite.material as ShaderMaterial
var t := create_tween()
t.tween_method(func(v): mat.set_shader_parameter("flash", v), 1.0, 0.0, 0.15)
```

**Visual Shader** (graph editor) builds shaders with nodes, like Unreal's material editor. Good for learning; text shaders are more compact once you are comfortable.

#### Dissolve shader (3D)
A dissolve samples a grayscale noise texture and discards fragments below a moving threshold. The narrow band above the threshold is tinted as a bright rim, making the cut edge readable. Assign a tiling `NoiseTexture2D` to `noise_texture`; adjust `dissolve_amount` from 0 (whole mesh) toward 1 (gone). This is an opaque cutout effect; use a separate transparent material if the effect needs soft translucent pixels.
```glsl
shader_type spatial;

uniform sampler2D noise_texture;
uniform float dissolve_amount : hint_range(0.0, 1.0) = 0.0;
uniform float edge_width : hint_range(0.001, 0.2) = 0.04;
uniform vec4 edge_color : source_color = vec4(1.0, 0.35, 0.05, 1.0);

void fragment() {
	float noise_value = texture(noise_texture, UV).r;
	if (noise_value < dissolve_amount) {
		discard;
	}
	float edge = 1.0 - smoothstep(dissolve_amount, dissolve_amount + edge_width, noise_value);
	ALBEDO = vec3(0.2, 0.55, 0.9);
	EMISSION = edge_color.rgb * edge;
}
```
Animate `dissolve_amount` from 0 to 1 with a shader-parameter tween. Noise values below the threshold disappear; values within `edge_width` create the glowing band. The material’s base color and the rim color are intentionally separate.

#### 2D texture outline shader
This `CanvasItem` example draws an outline around the opaque pixels of a sprite. It samples four neighboring texels; increasing `outline_width` makes the outline thicker, while many samples increase GPU work. Set the shader material’s `outline_color` in the Inspector or from code.
```glsl
shader_type canvas_item;

uniform vec4 outline_color : source_color = vec4(1.0, 0.8, 0.1, 1.0);
uniform float outline_width : hint_range(0.0, 8.0) = 1.0;

void fragment() {
	vec4 base = texture(TEXTURE, UV);
	vec2 step_uv = TEXTURE_PIXEL_SIZE * outline_width;
	float around = 0.0;
	around = max(around, texture(TEXTURE, UV + vec2(step_uv.x, 0.0)).a);
	around = max(around, texture(TEXTURE, UV - vec2(step_uv.x, 0.0)).a);
	around = max(around, texture(TEXTURE, UV + vec2(0.0, step_uv.y)).a);
	around = max(around, texture(TEXTURE, UV - vec2(0.0, step_uv.y)).a);
	if (base.a < 0.01 && around > 0.01) {
		COLOR = outline_color;
	} else {
		COLOR = base;
	}
}
```
The outline appears only on transparent pixels next to a visible texel, so the sprite’s original colors stay intact. This is a simple four-direction outline; diagonal samples or a dedicated outline pass can give a smoother result.

**Shader tip:** the shader editor's built-in autocompletion shows available variables for the current shader type; use it to discover them.

---

### 4. Environment and post-processing

Add a `WorldEnvironment` node with an **Environment** resource (or use the one on your Camera). Common toggles:

- **Glow (bloom):** bright things bleed light. Pair with emissive materials and additive particles.
- **Tonemap:** maps HDR to screen (Filmic, ACES); changes overall contrast.
- **Adjustments:** brightness, contrast, saturation, color correction LUT.
- **Fog / Volumetric Fog:** depth and mood (Forward+ renderer for volumetric).
- **SSAO, SSIL, SSR:** ambient occlusion, indirect light, reflections (Forward+ only, costly).
- **Depth of Field and Motion Blur:** on the `CameraAttributes` resource.

#### Renderer matters
Project Settings -> Rendering -> Renderer:
- **Forward+:** most features, desktop-oriented (Mac and PC).
- **Mobile:** fewer features, better on mobile.
- **Compatibility:** widest support (older hardware, web), fewer effects.

Many effects (volumetric fog, SSR, SDFGI) only exist in Forward+. If an effect from a tutorial doesn't appear, check your renderer. On a Mac, Forward+ runs through Metal on recent Godot versions; confirm in your version's notes.

#### Full-screen post effects
A `ColorRect` covering the screen on a `CanvasLayer` with a shader that reads `hint_screen_texture` gives custom effects (vignette, chromatic aberration, CRT, damage flash). In 3D a large `MeshInstance3D` quad (or a Compositor effect in recent versions) can do the same.

---

### 5. Lighting for effects

- **`OmniLight3D` / `SpotLight3D`:** add a light to fire or explosions and animate its energy with a tween for a flicker.
- **Emissive materials** (Emission enabled) glow and, with Glow on, bloom.
- **`PointLight2D`** with a gradient texture gives 2D glow and dynamic light; needs `CanvasModulate` to darken the scene first.

---

### 6. Screen shake and hit stop (game feel)

**Screen shake:** add a random offset to a camera (or its pivot) that decays over time; see [camera effects](godot-camera.md).

**Hit stop (freeze frame):** briefly slow the game on a strong hit.
```gdscript
func hit_stop(duration := 0.06, scale := 0.05) -> void:
	Engine.time_scale = scale
	await get_tree().create_timer(duration, true, false, true).timeout
	Engine.time_scale = 1.0
```
`Engine.time_scale` slows gameplay and, by default, also slows `SceneTree.create_timer()`. Passing `ignore_time_scale = true` (the fourth argument) makes the timer measure real elapsed time, so do not multiply `duration` by `scale` as well. Otherwise the hit stop lasts much longer than intended. The timer still waits while the tree is paused because `process_always` is `true`. Keep durations tiny: 50-100 ms is already strong.

---

### 7. Decals and trails

- **`Decal` node (3D):** projects a texture onto surfaces within its box: bullet holes, scorch marks, blood. Set albedo/normal/emission textures and a lifetime.
- **`Line2D` / `MeshInstance3D` ribbons:** weapon trails and motion streaks: keep a list of recent positions and update points each frame.

---

### 8. Recipes

**Hit spark:** one-shot particles, additive blend, short lifetime (0.2 s), high initial velocity, damping, scale curve shrinking to 0, bright-to-transparent color ramp.

**Fire:** continuous particles, upward gravity, orange-to-red-to-transparent color ramp, scale shrinking, additive blend, plus a flickering OmniLight3D.

**Smoke:** slower, larger, alpha blend (not additive), turbulence, scale growing, gray color ramp fading out.

**Pickup glow:** emissive material + sine bob + slow rotation + sparkle particles.

**Damage flash:** the shader flash above, tweened over 0.15 s.

**Dust on landing:** one-shot burst at the feet when `is_on_floor()` changes from false to true.

---

### 9. Performance

- Particle **overdraw** (many large transparent quads stacked) is the usual cost; keep particles small and count modest.
- Reuse effects: pool instead of instantiating constantly in tight loops.
- Set a particle node's **Visibility AABB** correctly, or the node disappears when its default bounding box is offscreen (the Particles toolbar has **Generate Visibility AABB**).
- Limit realtime shadows and costly screen-space effects; profile with the **Debugger -> Profiler / Monitors**.
- Disable effects you don't need on the Compatibility renderer.

---

### 10. Common mistakes

1. **Particles invisible:** no Draw Pass mesh or material, or the visibility AABB is wrong.
2. **Nothing glows:** Glow is off, or the material is not emissive, or the renderer is Compatibility.
3. **Black or opaque quads:** blend mode and transparency are not set on the particle material.
4. **Effect follows the emitter** when it should stay behind (or vice versa): check Local Coords.
5. **One-shot never replays:** call `restart()`, or toggle `emitting`.
6. **Effect spawned as a child of a node that is freed** disappears instantly. Parent it to the level.
7. **Following Godot 3 tutorials:** `Particles` became `GPUParticles`, shader syntax and `ParticlesMaterial` names changed.
8. **Too much bloom and shake:** subtlety reads as quality.

---

### 11. Suggested learning path

1. A one-shot hit spark with GPU particles.
2. The white flash shader and a tween.
3. Glow and a color adjustment in `WorldEnvironment`.
4. Fire with a flickering light.
5. A dissolve shader.
6. A full-screen vignette or damage effect.

---
