# Godot Scripting Deep Dive

Last reviewed: 2026-12-01

## Related notes

- [Primer](godot-primer.md)
- [Project structure](godot-project-structure.md)
- [Coroutines and tweening](godot-coroutines-tweening.md)
- [Tips](godot-tips.md)

## 1. GDScript fundamentals

### Variables, constants, and types

```gdscript
var health = 100                 # inferred Variant
var speed: float = 6.0           # typed
const MAX_HEALTH := 100          # constant, inferred type
@export var jump_velocity := 5.0 # editable in Inspector
```

Use `:=` to infer a static type when possible. Type annotations help the editor catch mistakes and improve autocomplete.

### Typed collections

```gdscript
var enemies: Array[Node3D] = []
var by_name: Dictionary[String, int] = {}
```

Typed arrays are helpful when you know what goes into them; dictionaries can specify key and value types.

### Control flow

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

match state:
    "idle": play_idle()
    "run": play_run()
    _: pass                 # "_" is the default case
```

### Functions

```gdscript
func take_damage(amount: int) -> void:
    health -= amount
```

Functions can declare parameter and return types. Use `-> void` when there is no return value.

### Enums

```gdscript
enum State { IDLE, RUN, JUMP }
var state: State = State.IDLE
```

Enums are named integer values. They're useful for mutually exclusive states or modes.

### Inner classes and `class_name`

```gdscript
class_name HealthComponent
extends Node
```

`class_name` registers a globally available script class. Use it sparingly; scenes, Resources, and clear node ownership are often enough.

## 2. Annotations (the `@` keywords)

Common annotations include:

- `@export`: editable in the Inspector.
- `@onready`: initialize after the node enters the scene tree.
- `@tool`: run the script in the editor.
- `@export_enum("Easy", "Normal", "Hard")`: dropdown.

```gdscript
@export_group("Movement")
@export_range(1.0, 20.0, 0.5) var speed := 6.0
@export var jump_velocity := 5.0
```

## 3. The full callback set

Beyond the ones in the primer:

- `_enter_tree()` / `_exit_tree()`: just before entering / after leaving the scene tree.
- `_input(event)` / `_unhandled_input(event)`: input routing; prefer unhandled input for gameplay.
- `_draw()`: custom 2D drawing; call `queue_redraw()` when it should be refreshed.
- `_notification(what)`: lower-level engine lifecycle notifications.

Don't add callbacks you don't need. A simpler lifecycle is easier to reason about.

## 4. Finding and referencing nodes safely

```gdscript
$Mesh                          # relative path shortcut
get_node("Mesh")
get_node_or_null("Mesh")       # null if absent
get_node("../Sibling")         # ".." = parent
get_parent()
get_tree().get_first_node_in_group("player")
```

Use `%UniqueName` for nodes marked **Access as Unique Name** in a scene. For references that should be visible and replaceable, use `@export var target: Node3D` and assign it in the Inspector.

## 5. Signals in depth

Declare signal arguments so listeners get useful types:

```gdscript
signal health_changed(new_value: int, max_value: int)

func take_damage(n: int) -> void:
    health -= n
    health_changed.emit(health, MAX_HEALTH)
```

Connecting in code:

```gdscript
player.health_changed.connect(_on_health_changed)
player.health_changed.disconnect(_on_health_changed)

func _on_health_changed(new_value: int, max_value: int) -> void:
    bar.value = float(new_value) / max_value
```

The editor can also connect signals and generate a matching callback. Anonymous callables are convenient for tiny local handlers:

```gdscript
button.pressed.connect(func(): print("clicked"))
```

Avoid making a signal architecture so indirect that tracing who changes a value becomes difficult.

### `await` and asynchronous work

`await` pauses the current function until a signal or coroutine completes, without blocking the whole game:

```gdscript
func flash() -> void:
    modulate = Color.RED
    await get_tree().create_timer(0.1).timeout
    modulate = Color.WHITE

await animation_player.animation_finished
```

An `await` function returns control to its caller. Keep references valid across the wait; nodes can be freed while work is pending.

## 6. Instancing scenes from code

```gdscript
const BULLET := preload("res://bullet.tscn")

func shoot() -> void:
    var b := BULLET.instantiate()
    get_tree().current_scene.add_child(b)
    b.global_position = $Muzzle.global_position
```

`preload()` loads when the script loads; `load()` loads at runtime and returns a Resource. Use `PackedScene.instantiate()` to create the node tree. Add it to the tree before relying on its global transform.

## 7. Math you will use constantly

- **`lerp(a, b, t)`:** interpolate (often `t = speed * delta`, clamped to 0–1).
- **`move_toward(a, b, step)`:** move by a fixed maximum amount.
- **`clamp(x, min, max)`:** limits a value to a range.
- **`Vector2/3.normalized()`:** direction with length 1; prevents diagonal movement being faster.
- **`Vector3.direction_to(other)`:** direction from one point to another.

Use `delta` for frame-rate-independent changes, but don't multiply by it twice when an API already takes a rate or duration.

## 8. Resources as data (custom resource scripts)

```gdscript
class_name ItemStats
extends Resource

@export var display_name: String
@export var damage: int = 1
@export var icon: Texture2D
```

Save instances as `.tres`, then assign them in the Inspector. This separates data from behavior and avoids hard-coding per-item values.

## 9. Autoloads (global singletons) in practice

Autoloads are nodes or scripts registered in **Project Settings > Globals > Autoload**. They're useful for truly global services (save manager, audio manager), but can become hidden dependencies. Prefer passing references or using signals when practical.

```gdscript
# events.gd (autoload named "Events")
extends Node
signal enemy_killed(enemy)
```

## 10. Inheritance and composition

Inheritance shares a common contract and base behavior:

```gdscript
class_name Enemy
extends CharacterBody3D

var health := 10

func take_damage(n: int) -> void:
    health -= n
```

Composition builds behavior from small, cooperating nodes or Resources:

```gdscript
extends Node

func take_damage(n: int) -> void:
    get_parent().health -= n
    play_hurt_sound()
```

Start with the simplest structure. Use inheritance for a genuine "is-a" relationship; use composition for optional or mix-and-match behavior.

## 11. Duck typing and safe calls

```gdscript
if body.has_method("take_damage"):
    body.take_damage(10)
if body is Enemy:           # type check
    body.take_damage(10)
if body.is_in_group("enemies"):
    print("An enemy entered the area")
```

Prefer a shared base type or a small interface-like contract over many scattered string-based `has_method()` checks.

## 12. Debugging and tooling

- Use `print()` and `push_warning()` for quick diagnostics; remove noisy prints before release.
- The debugger's **Errors** and **Debugger** panels show script errors and runtime state.
- Breakpoints let you step through code and inspect locals.
- `assert(condition, "message")` can catch assumptions during development.

## 13. Performance habits

- Don't optimize by instinct; profile first.
- Cache references you use often instead of repeatedly searching the tree.
- Disable processing on nodes that don't need it.
- Use typed GDScript.
- Avoid allocations in very hot loops, but prioritize clarity until profiling points to a problem.

## 14. GDScript vs C# vs C++ (GDExtension)

- **GDScript:** quickest iteration and best engine integration; good default.
- **C#:** useful if you know .NET or need its ecosystem; requires a .NET Godot build.
- **C++ via GDExtension:** native performance and low-level integration, with more build/tooling work.

You can mix them in one project.

## 15. Style conventions (official style guide)

- Tabs for indentation.
- `snake_case` for variables/functions; `PascalCase` for classes/nodes.
- Constants and enum values: `CONSTANT_CASE`
- One class per script; keep scripts focused.
- Prefer explicit types for public APIs and exported variables.

## 16. Common beginner pitfalls (checklist)

1. Forgetting `* delta` on per-second values.
2. Using `_process` for physics movement.
3. Forgetting `move_and_slide()` after setting `velocity` on a `CharacterBody`.
4. Forgetting `add_child()` after `instantiate()`.
5. Mixing `position` and `global_position`.
6. Hard-coding node paths that silently change.
7. Using raw keycodes instead of Input Map actions.
8. Sharing mutable Resources unintentionally.
9. Assuming forward is +Z (it is -Z).

