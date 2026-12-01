# Godot Primer (for someone coming from Unreal)

Last reviewed: 2026-12-01

## Related notes

- [GDScript deep dive](godot-scripting-deep-dive.md) — language, callbacks, signals, and scene instancing.
- [Godot tips](godot-tips.md) — editor workflow and quick reminders.
- [Project structure](godot-project-structure.md) — organizing scenes and files.


I'm assuming Godot 4.x. Everything below is stable across the 4.x versions.

## 1. The core mental model: Nodes, Scenes, the SceneTree

Almost everything in Godot follows from three ideas.

- **Node:** the single building block. A node has a name, a type (e.g. `Sprite2D`, `Camera3D`, `Timer`), properties, and it can have children. There is no Actor/Component split as in Unreal: a "character" is just a node with child nodes (mesh, collider, camera) that each do one job.
- **Scene:** a tree of nodes saved to a file (`.tscn`). A scene can be *instanced* inside another scene, where it appears as a single node. A scene therefore plays the role of both Unreal's Blueprint class (a reusable player, enemy or bullet) and its Level (a world built from instances). Godot makes no distinction: a level is just a scene containing other scenes.
- **SceneTree:** the one live tree of nodes while the game runs. The engine loads your main scene, attaches it under a root node, and every frame walks the tree calling each node's callbacks. A node only "lives" (processes, draws, receives input) while it's inside this tree.

Children inherit their parent's transform (position, rotation and scale), so moving a parent moves everything under it. This is why a character's mesh and collider are children of its body.

Godot has no built-in gameplay framework: no GameMode, PlayerController or Pawn. You build that structure yourself from nodes.

## 2. The editor

- **Scene dock (top-left):** the node tree of the scene you're editing.
- **FileSystem dock (bottom-left):** your project folder. Paths start with `res://`, meaning the project root.
- **Inspector (right):** properties of the selected node.
- **Node dock (tab next to Inspector):** the selected node's signals and groups (both explained in section 5).
- **Center workspace:** switchable between 2D, 3D and Script views. The script editor is built in.
- **Bottom panel:** Output (your `print()` logs), Debugger (errors, profiler), Animation, and so on.

**F5** runs the project's main scene, which you set the first time you press it. **F6** runs the scene you currently have open. Being able to test any scene in isolation is a big part of the Godot workflow.

While the game runs, the Scene dock gains a **Remote** tab showing the live SceneTree. You can inspect and edit running nodes there.

## 3. What's on disk

- **`project.godot`:** project settings, in plain text.
- **`.tscn`:** scenes, in plain text.
- **`.gd`:** GDScript files.
- **`.tres`:** resources (see section 6), in plain text.
- **`.godot/`:** the engine's cache of imported assets. It is regenerated automatically, so it is the one folder to put in `.gitignore`.
- **`*.import`:** files that appear next to assets (a PNG, a GLB) and store their import settings. Commit these.

Since nearly everything is text, Git works well: diffs are readable, and you don't need the binary-asset locking you would in Unreal.

## 4. Scripting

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

## 5. How nodes talk to each other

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

## 6. Resources

A **Resource** is a data object, as opposed to a node, which is a behavior object. Meshes, textures, collision shapes, materials and audio are all resources, and nodes reference them. A `MeshInstance3D` node, for example, displays a `Mesh` resource.

Resources are shared by reference: if two nodes use the same material, editing it changes both. The Inspector's "Make Unique" option makes a separate copy when you don't want that.

You can define your own resource types (`extends Resource`) for things like item stats, similar to Unreal's Data Assets.

## 7. Input

In **Project Settings → Input Map** you define named **actions** ("jump", "move_left") and bind keys or gamepad buttons to them. Code only refers to action names:

```gdscript
Input.is_action_just_pressed("jump")   # true only on the frame it was pressed
Input.get_vector("move_left", "move_right", "move_up", "move_down")
# returns a Vector2 from 4 actions, already normalized, with stick deadzones handled
```

There are two styles. Polling (`Input.…` inside `_physics_process`) suits continuous input such as movement. Events (`_unhandled_input`) suit one-off presses.

## 8. Physics

Physics objects are nodes, with 2D and 3D versions of each:

- **StaticBody:** doesn't move (floors, walls).
- **RigidBody:** fully simulated by the physics engine (crates, debris).
- **CharacterBody:** moved by your code, but with collision help. You set its `velocity` and call `move_and_slide()`, which moves it, slides it along obstacles, and tells you things like `is_on_floor()`. This is the one you use for a player.
- **Area:** detects overlaps without blocking (triggers, pickups, hitboxes).

A body has no shape on its own. It needs a **CollisionShape** child node that holds a Shape resource (capsule, box, etc.). The editor shows a warning icon until you add one.

**Layers and masks:** each body has a *layer* (what I am) and a *mask* (what I want to detect). A can detect B when A's mask includes one of B's layers; configure reciprocal masks if both sides need to detect each other.

## 9. Coordinates

- **3D:** Y is up, units are meters, and "forward" is **-Z**. Unreal uses Z up and X forward, so this will trip you up at first.
- **2D:** units are pixels, the origin is top-left, and **Y points down**.

2D and 3D are separate engines with separate node families (`Node2D` and `Node3D` descendants). You pick one per game world.

## 10. A decision for your controller: 2D or 3D?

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
