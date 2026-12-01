# Godot State Machines

Last reviewed: 2026-12-01

## Related notes

- [Godot primer](godot-primer.md) — nodes, scenes, and GDScript basics.
- [Godot animation](godot-animation.md) — AnimationTree setup and playback.
- [GDScript deep dive](godot-scripting-deep-dive.md) — signals and script organization.

## 1. Why state machines?

A character does different things at different times: idle, run, jump, fall, attack, get hurt. The naive approach is a pile of booleans (`is_jumping`, `is_attacking`, `is_hurt`) checked with nested `if`s. This breaks down fast: what happens if `is_jumping` and `is_attacking` are both true? Every new feature multiplies the number of combinations you must reason about.

A **state machine** fixes this with one rule: the object is in **exactly one state at a time**. Each state owns its own behavior, and the rules for moving between states are explicit. Bugs become local: "falling feels wrong" means you open the Fall state and nothing else.

Unreal equivalent: an Animation State Machine, or a hand-rolled enum plus switch in a Character class.

## 2. Level 1: enum + match (start here)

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

## 3. Level 2: nodes as states (the idiomatic Godot way)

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

### Base class: `state.gd`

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

### The machine: `state_machine.gd`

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

### A concrete state: `run.gd`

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

## 4. Which to choose?

| Situation | Use |
|---|---|
| Prototype, under ~5 states | enum + match |
| Player with many abilities, enemies sharing states | nodes as states |
| Purely visual animation transitions (blend walk to run) | AnimationTree (see [Godot animation](godot-animation.md)) |

Keep gameplay state in code and visual playback in an `AnimationTree`; see [Godot animation](godot-animation.md) for driving its state machine.

## 5. Design tips

- **Enter/exit hooks matter.** `enter()` is where you start an animation, reset a timer, or apply a one-time impulse (the jump velocity). `exit()` is where you clean up. This is the main reason to move beyond plain `if` chains.
- **Gravity placement.** Decide once whether gravity lives in each state or in the actor. Applying it in the actor (always, before the state runs) avoids forgetting it in a new state.
- **Coyote time and jump buffering** (forgiving platformer feel) are easy to add as timers inside Fall and Jump states:
  - *Coyote time:* allow a jump for ~0.1s after walking off a ledge.
  - *Jump buffering:* if jump is pressed ~0.1s *before* landing, jump on landing.
- **Print the current state** in a `Label` while developing. Most state bugs are visible instantly this way.
- **Hierarchical states:** if Run and Walk share code, make a base `GroundState` that extends `State`, and have both extend it. Inheritance gives you shared behavior without duplication.
- **Pushdown / state stack:** for "go back to what I was doing" (e.g. hurt, then return to previous state), keep an array of states and push/pop.

## 6. Common mistakes

1. **Transitioning every frame.** A state that emits a transition each tick causes flicker. Ensure the condition is genuinely exclusive.
2. **Forgetting `move_and_slide()`** in a state, so the character never moves.
3. **States holding stale data.** Reset in `enter()`, not in `_ready()`, since a state is entered many times.
4. **States reaching into each other.** Route everything through the machine.
5. **Using `_physics_process` in state nodes too.** Only the machine should tick; otherwise inactive states keep running. (This is why `State` uses `physics_update`, a plain function, instead of the engine callback.)
