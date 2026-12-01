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

Anything that is a **signal**:
```gdscript
func wait_for_examples() -> void:
	# Each await is an alternative; use the one matching the signal you need.
	await get_tree().create_timer(0.5).timeout     # a one-shot timer
	await animation_player.animation_finished      # an animation ending
	await tween.finished                           # a tween ending
	await get_tree().process_frame                 # next frame
	await get_tree().physics_frame                 # next physics tick
	await button.pressed                           # a UI click
	await some_function()                          # another coroutine
```

`await some_function()` works when that function itself awaits a signal. In signal code you can also connect using `signal.connect(callable)`; use `await` when linear "do this, then that" reads more clearly. (`await some_function()` is not a signal, but illustrates awaiting another coroutine.)

### Sequence several things

```gdscript
func open_chest() -> void:
	$Lid.play("open")
	await $Lid.animation_finished
	$Loot.show()
	$Loot.modulate.a = 0.0
	var tween := create_tween()
	tween.tween_property($Loot, "modulate:a", 1.0, 0.3)
	await tween.finished
	$Label.text = "You found a potion!"
```

**Cancellation matters:** if the node is freed before a timer/tween finishes, code after the `await` should not assume the node still exists. For longer-lived work, cancel explicitly or check `is_inside_tree()` / `is_instance_valid()` after resuming.

---

## 3. Timer node vs `create_timer()`

Use a **Timer node** for recurring or designer-visible timing (cooldowns, countdowns). Use `get_tree().create_timer(seconds)` for a one-off delay.

```gdscript
# One-shot, no node required:
await get_tree().create_timer(2.0).timeout

# Repeating Timer node:
func _ready() -> void:
	$SpawnTimer.timeout.connect(_on_spawn_timer_timeout)
	$SpawnTimer.start()

func _on_spawn_timer_timeout() -> void:
	spawn_enemy()
```

`Timer` nodes can be paused, autostarted, and configured to process while paused. One-shot SceneTreeTimers default to processing while paused; pass `process_always = false` if pause should stop the wait.

---

## 4. Tween: animate properties in code

A Tween interpolates a property or value over time. It is ideal for transient effects without setting up a full AnimationPlayer.

```gdscript
func fade_out() -> void:
	var tween := create_tween()
	tween.tween_property(self, "modulate:a", 0.0, 0.5)
	tween.tween_callback(queue_free)
```

Chain tweens sequentially by default; call `set_parallel(true)` for simultaneous actions. You can also use `tween_interval`, `tween_callback`, and `tween_method`. Tweens started with `create_tween()` are bound to the node and stop when it is freed.

---

## 5. Combining timers and tweens: damage flash

```gdscript
var _flash_tween: Tween

func take_damage() -> void:
	if _flash_tween and _flash_tween.is_running():
		_flash_tween.kill()
	modulate = Color.WHITE
	_flash_tween = create_tween()
	_flash_tween.tween_property(self, "modulate", Color.RED, 0.05)
	_flash_tween.tween_property(self, "modulate", Color.WHITE, 0.15)
```

Stopping the previous tween avoids multiple tweens fighting over the same property.

---

## 6. Timelines and curves

Use **AnimationPlayer** when non-programmers need to edit a sequence, or when several properties change together over a timeline. Use **Tween** for short effects created by code. For curves, create a `Curve` resource and sample it with `curve.sample_baked(t)` during your tween/update.

---

## 7. Frame-rate independent smoothing

A common mistake is `position = position.lerp(target, 0.1)` every frame. It runs faster on a 144 Hz screen than a 60 Hz one. Use:

```gdscript
func _process(delta: float) -> void:
	position = position.lerp(target, 1.0 - exp(-speed * delta))
```
`speed` around 5-15 feels natural. The `exp` term makes the result the same regardless of frame rate. (See [camera smoothing](godot-camera.md) for its use in a camera.)

---

## Common pitfalls

- Calling a coroutine without `await` when the caller needs to wait for its completion.
- Expecting code after `await` to run if the object was destroyed.
- Creating a new Tween every frame instead of reusing or killing the prior one.
- Awaiting the wrong signal (for example, a looping animation never emits `animation_finished`).
- Using `_process` smoothing for physics-driven movement without considering update timing.
