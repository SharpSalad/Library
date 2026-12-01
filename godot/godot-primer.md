# Godot Primer (for someone coming from Unreal)

Last reviewed: 2026-12-01

## Related notes

- [Scripting deep dive](godot-scripting-deep-dive.md)
- [State machines](godot-state-machines.md)
- [Project structure](godot-project-structure.md)
- [Camera notes](godot-camera.md)
- [Animation](godot-animation.md)
- [Procedural animation](godot-procedural-animation.md)
- [Raycasting](godot-raycasting.md)
- [Save/load/export](godot-save-load-export.md)
- [UI](godot-ui.md)
- [AI](godot-ai.md)
- [Game flow](godot-gameflow.md)
- [Tips](godot-tips.md)

## 1. The mental model

Almost everything in Godot follows from three ideas.

1. **A project is a folder.** Godot reads the folder and its `project.godot` settings file.
2. **A game is a tree of nodes.** Nodes are the pieces; a saved tree is a scene.
3. **A scene is a reusable composition.** Scenes can contain other scenes, so your game is a tree of trees.

## 2. The editor

The main panels are the **Scene** tree, **FileSystem**, **Inspector**, and the central 2D/3D viewport. Select a node to change its properties in the Inspector. Drag files from FileSystem into the scene or viewport to use them.

Godot's editor and engine are the same application. Press **F6** to run the current scene or **F5** to run the project (which starts the configured main scene).

## 3. What's on disk

- **`project.godot`:** project settings, in plain text.
- **`.tscn`:** scenes, in plain text.
- **`.gd`:** GDScript files.
- **`.tres`:** resources (see section 6), in plain text.
- **`.godot/`:** generated editor/import cache; usually don't commit it.

The plain-text formats are a feature: they work well with Git and can be diffed and reviewed.

## 4. Scripting

A script is attached to a node and extends that node's type:

```gdscript
extends CharacterBody3D

@export var speed := 6.0

func _ready() -> void:
    print("I'm in the tree and my children are ready")

func _process(delta: float) -> void:
    pass  # every rendered frame

func _physics_process(delta: float) -> void:
    pass  # fixed rate, 60 times/second by default
```

Indent with **tabs** in the official style. `@export` makes a property editable in the Inspector. `_ready()` runs once the node and its children are in the scene tree.

**Getting other nodes:**

- `$Child` is shorthand for `get_node("Child")`.
- `$"Path/To/Node"` addresses a descendant.
- Prefer exported node references or groups when a hard-coded path becomes brittle.

## 5. How nodes talk to each other

The rule of thumb is "call down, signal up."

- A parent can call a method on its child.
- A child emits a **signal** to announce something; a parent or sibling listens.
- Groups let unrelated nodes share a role, e.g. `get_tree().get_nodes_in_group("enemies")`.

```gdscript
signal died
# ...
died.emit()                    # announce it
```

Signals keep the sender from needing to know who is listening.

## 6. Resources

A **Resource** is data you can save and reuse: a texture, material, audio stream, or your own data class. Scenes are also resources. The Inspector can create and edit them; resources are commonly saved as `.tres` files.

## 7. Input

Define named actions in **Project > Project Settings > Input Map** (e.g. `move_left`, `jump`). Then query those actions rather than checking raw keycodes:

```gdscript
if Input.is_action_just_pressed("jump"):
    jump()
```

This lets players remap controls and supports keyboard, controller, and other devices through the same action.

## 8. Physics

Use the physics node that fits the job:

- **StaticBody:** doesn't move (floors, walls).
- **CharacterBody:** scripted character movement; call `move_and_slide()`.
- **RigidBody:** engine-driven physical simulation.
- **Area:** detects overlaps without acting as a solid body.

Do physics movement in `_physics_process()`. For `CharacterBody3D`, set `velocity`, then call `move_and_slide()`.

## 9. Coordinates

Godot is **Y-up** in 3D, and a camera looking forward faces **-Z**. In 2D, X goes right and Y goes down. A node's local `position` is relative to its parent; `global_position` is in world space.

## 10. A decision for your controller: 2D or 3D?

"Top-down inclined with jumping" can be built two ways:

- **2D:** use `CharacterBody2D`, `TileMapLayer`, and a 2D camera. A tilted look can be achieved with art and layering, but jump height is mostly a visual effect.
- **3D:** use `CharacterBody3D`, a sloped/isometric camera, and 3D collision. A real jump and height-dependent terrain are easier to model.

For a prototype with meaningful jumping and slopes, 3D is usually the simpler foundation. Keep movement on the X/Z ground plane and reserve Y for height:

```
       camera
         \
          \
    [player] ---- X
       |
       Z (ground plane; Y is up)
```

A minimal 3D movement sketch (input setup omitted):

```gdscript
extends CharacterBody3D

@export var speed := 6.0
@export var jump_velocity := 5.0

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity.y -= 9.8 * delta
    elif Input.is_action_just_pressed("jump"):
        velocity.y = jump_velocity

    var dir := Vector3.ZERO
    dir.x = Input.get_axis("move_left", "move_right")
    dir.z = Input.get_axis("move_up", "move_down")
    velocity.x = dir.x * speed
    velocity.z = dir.z * speed
    move_and_slide()
```

