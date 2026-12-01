# Godot Coroutines, Timeline Equivalents and Tweening

Companion to `godot-primer.md` and `godot-scripting-deep-dive.md`. This covers how to do things *over time*: waiting, sequencing, and animating values. If you come from Unreal this is the equivalent of the **Delay** node, **Timelines** and **Lerp/Curve** workflows. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Godot 4.x; verify version-specific APIs against the docs)


**Default shortcuts:** macOS first: **Cmd+R** runs the current scene; Windows/Linux: **F6**. To run the project, use **Cmd+B** on macOS or **F5** on Windows/Linux. These are Godot 4.x editor defaults; check Editor > Editor Settings > Shortcuts if customized. See [Godot’s default key mapping](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [running the current scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html).

Related notes: [authored animation timelines](godot-animation.md), [VFX recipes](godot-vfx.md), [audio crossfades](godot-audio.md), and [camera smoothing](godot-camera.md).

---

## 1. The problem

Game code runs once per frame. Anything that should take time ("flash red for 0.2 s, then fade out") has to be spread across frames. There are four main tools in Godot:

| Need | Tool |
|---|---|
| Wait, then continue a function | `await` (coroutine) |
| Run something repeatedly or after a delay, as a node | `Timer` node |
| Animate a value or property from A to B in code | `Tween` |
| Authored, editable, multi-track timeline | `AnimationPlayer` |

---

## 2. Coroutines with `await`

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

### What can you await?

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

### Getting a value back

If the signal carries data, `await` returns it:
```gdscript
func ask_player() -> void:
	var result = await dialog.choice_made   # whatever the signal emitted
	print("Player chose ", result)
```

### Calling a coroutine

```gdscript
func caller() -> void:
	flash_and_hide()          # starts it; does NOT wait, the caller continues immediately
	await flash_and_hide()    # waits until it fully finishes
```
This surprises people: **forgetting `await` on the call means the caller runs on while the coroutine is still in progress.** Use `await` when order matters.

### Dangers of coroutines

1. **The node is freed while waiting.** If the node is deleted during the wait, the function resumes on a dead object or is simply dropped. Check `is_instance_valid(self)` after long awaits if the node might disappear. (Godot cancels the continuation if the *object* is freed, but any other references you hold may be stale.)
2. **Overlapping runs.** Calling `flash_and_hide()` twice quickly runs two copies interleaved. Guard with a flag, or use a Tween you can kill (see below).
3. **Pausing and time scale.** By default a SceneTree timer processes while the tree is paused and is affected by `Engine.time_scale`. Set the second argument (`process_always`) to `false` to pause with the tree; use the fourth (`ignore_time_scale`) to opt out of time scaling. These are different settings.
4. **Hard to cancel.** There is no built-in "stop this coroutine". If you need cancellation, use a Tween or a state variable.

---

## 3. The Timer node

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

## 4. Tweens: animating values in code

A **Tween** interpolates a property from its current value to a target over time. It is code-driven, needs no editor setup, and is ideal for UI motion, pickups, hit reactions and polish.

```gdscript
func pop_in() -> void:
	scale = Vector2.ZERO
	var tween := create_tween()
	tween.tween_property(self, "scale", Vector2.ONE, 0.3)
```

Reading it: "over 0.3 s, change this node's `scale` to `Vector2.ONE`." The property is named by a **string** (`"scale"`); use `"position:x"` to target one component.

### Easing and transitions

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

### Sequencing and parallel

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

### Killing and restarting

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

### Pause behavior

By default tweens pause with the tree. `tween.set_pause_mode(Tween.TWEEN_PAUSE_PROCESS)` makes it ignore pause, useful for menu animations.

---

## 5. The Unreal Timeline equivalent

An Unreal **Timeline** is a node with curves that plays over a duration and outputs values you wire to things. Godot has no single identical node; you pick by how much authoring you need.

| Unreal Timeline use | Godot equivalent |
|---|---|
| Float track driving a lerp (door opening) | **Tween** with `tween_property`, or `AnimationPlayer` |
| Custom curve shape | **`Curve` resource** sampled by time, or a Tween with a transition |
| Multi-track sequence (move, light, sound, event) | **`AnimationPlayer`**, which can key any property, call methods and play audio |
| Play / Reverse / Stop controls | `AnimationPlayer.play()`, `play_backwards()`, `stop()`; a Tween can only play forward, so create a new one for reversing |
| Event track | **Call Method Track** in `AnimationPlayer` |

### Using a `Curve` resource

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

### Using `AnimationPlayer` as a timeline

It is the closest to Unreal's Timeline: open the Animation panel at the bottom, add tracks for any property of any node, key values, add Call Method keys. It is covered in `godot-animation.md`. Prefer it when a designer-style, visual, repeatable sequence is wanted (cutscene beats, a door with sound and light).

---

## 6. Choosing between them

- **"Do X after N seconds"** -> `await get_tree().create_timer(n).timeout`
- **Cooldown / repeating tick** -> `Timer` node
- **Polish on a value (UI pop, fade, bob, shake)** -> `Tween`
- **Reusable authored sequence with several tracks** -> `AnimationPlayer`
- **Continuous smoothing toward a target** -> `lerp` / `move_toward` in `_process` with `delta`
- **Step-by-step gameplay sequence** (cutscene logic) -> a coroutine chaining `await`s on tweens, animations and signals

### A combined example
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

## 7. Frame-rate independent smoothing

A common mistake is `position = position.lerp(target, 0.1)` every frame. It runs faster on a 144 Hz screen than a 60 Hz one. Use:

```gdscript
func _process(delta: float) -> void:
	position = position.lerp(target, 1.0 - exp(-speed * delta))
```
`speed` around 5-15 feels natural. The `exp` term makes the result the same regardless of frame rate. (See [camera smoothing](godot-camera.md) for its use in a camera.)

---

## 8. Common mistakes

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
