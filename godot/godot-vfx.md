# Godot VFX (Visual Effects)

Companion to `godot-primer.md`. Covers particles, shaders, lights, post-processing and common effect recipes. Unreal equivalents: Niagara/Cascade, Materials, Post Process Volume. Shortcuts are macOS first, then Windows/Linux.

---

## 1. The toolbox

| Tool | Good for |
|---|---|
| **Particles** (`GPUParticles`, `CPUParticles`) | Fire, smoke, sparks, dust, rain, hit bursts |
| **Shaders** | Dissolves, outlines, water, glow, distortion, custom materials |
| **Tweens / AnimationPlayer** | Flashes, scale pops, screen shake, fades |
| **Lights and Environment** | Glow, fog, color grading, mood |
| **Meshes with animated materials** | Slashes, beams, shockwaves |
| **Decals** | Bullet holes, blood, footprints |

---

## 2. Particles

### GPU vs CPU
- **`GPUParticles3D/2D`:** simulated on the graphics card. Thousands of particles cheaply, the default choice.
- **`CPUParticles3D/2D`:** simulated on the processor. Fewer features but works on weak hardware and some web targets. You can convert between them: select the node, then the **Particles** menu in the toolbar -> **Convert to CPUParticles**.

### Setting up GPU particles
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

### One-shot burst scene pattern
Make a scene `hit_effect.tscn` with a one-shot particle node, then:
```gdscript
func spawn_effect(scene: PackedScene, pos: Vector3) -> void:
	var fx := scene.instantiate() as GPUParticles3D
	get_tree().current_scene.add_child(fx)
	fx.global_position = pos
	fx.emitting = true
	fx.finished.connect(fx.queue_free)   # `finished` fires after a one-shot completes
```
The `finished` signal on `GPUParticles` exists in Godot 4.2 and later; on older versions use a timer matching Lifetime.

### Testing
Select the node and use the **Particles** toolbar at the top of the viewport to restart the preview. Watching it loop in the editor is the fastest way to tune.

### Sub-emitters and trails
Particles can spawn other particles (sub-emitters) and leave ribbon **trails** (enable Trail in the node, use a mesh designed for it). Useful for fireworks and magic.

---

## 3. Shaders

A **shader** is a small program run on the GPU for every vertex or pixel. Godot's shading language resembles GLSL.

Create: select a mesh/sprite -> Material -> New **ShaderMaterial** -> Shader -> New Shader (choose type: Spatial for 3D, CanvasItem for 2D, Particles, Sky, Fog).

A tiny CanvasItem example: flash white on hit.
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

### Common shader effects
- **Dissolve:** compare a noise texture to a threshold uniform, `discard` pixels below it, and add a glowing edge near the threshold.
- **Outline:** extra pass (`next_pass` material with inverted normals) or edge detection post-process.
- **Scrolling UV:** `UV + TIME * speed` for water, conveyor belts, energy beams.
- **Fresnel (rim light):** brightness based on view angle; shields and holograms.
- **Vertex displacement:** move vertices with sine/noise for waves and swaying grass.

Useful built-ins: `TIME` (seconds), `UV`, `COLOR`, `ALBEDO`, `EMISSION`, `NORMAL`.

**Shader tip:** the shader editor's built-in autocompletion shows available variables for the current shader type; use it to discover them.

---

## 4. Environment and post-processing

Add a `WorldEnvironment` node with an **Environment** resource (or use the one on your Camera). Common toggles:

- **Glow (bloom):** bright things bleed light. Pair with emissive materials and additive particles.
- **Tonemap:** maps HDR to screen (Filmic, ACES); changes overall contrast.
- **Adjustments:** brightness, contrast, saturation, color correction LUT.
- **Fog / Volumetric Fog:** depth and mood (Forward+ renderer for volumetric).
- **SSAO, SSIL, SSR:** ambient occlusion, indirect light, reflections (Forward+ only, costly).
- **Depth of Field and Motion Blur:** on the `CameraAttributes` resource.

### Renderer matters
Project Settings -> Rendering -> Renderer:
- **Forward+:** most features, desktop-oriented (Mac and PC).
- **Mobile:** fewer features, better on mobile.
- **Compatibility:** widest support (older hardware, web), fewer effects.

Many effects (volumetric fog, SSR, SDFGI) only exist in Forward+. If an effect from a tutorial doesn't appear, check your renderer. On a Mac, Forward+ runs through Metal on recent Godot versions; confirm in your version's notes.

### Full-screen post effects
A `ColorRect` covering the screen on a `CanvasLayer` with a shader that reads `hint_screen_texture` gives custom effects (vignette, chromatic aberration, CRT, damage flash). In 3D a large `MeshInstance3D` quad (or a Compositor effect in recent versions) can do the same.

---

## 5. Lighting for effects

- **`OmniLight3D` / `SpotLight3D`:** add a light to fire or explosions and animate its energy with a tween for a flicker.
- **Emissive materials** (Emission enabled) glow and, with Glow on, bloom.
- **`PointLight2D`** with a gradient texture gives 2D glow and dynamic light; needs `CanvasModulate` to darken the scene first.

---

## 6. Screen shake and hit stop (game feel)

**Screen shake:** add a random offset to a camera (or its pivot) that decays over time (see `godot-camera.md`).

**Hit stop (freeze frame):** briefly slow the game on a strong hit.
```gdscript
func hit_stop(duration := 0.06, scale := 0.05) -> void:
	Engine.time_scale = scale
	await get_tree().create_timer(duration * scale, true, false, true).timeout
	Engine.time_scale = 1.0
```
`Engine.time_scale` slows everything. Because the timer is also scaled, the wait is multiplied by `scale`. The last argument (`ignore_time_scale`) exists in Godot 4.x for `create_timer`; check your version. Keep durations tiny: 50-100 ms is already strong.

---

## 7. Decals and trails

- **`Decal` node (3D):** projects a texture onto surfaces within its box: bullet holes, scorch marks, blood. Set albedo/normal/emission textures and a lifetime.
- **`Line2D` / `MeshInstance3D` ribbons:** weapon trails and motion streaks: keep a list of recent positions and update points each frame.

---

## 8. Recipes

**Hit spark:** one-shot particles, additive blend, short lifetime (0.2 s), high initial velocity, damping, scale curve shrinking to 0, bright-to-transparent color ramp.

**Fire:** continuous particles, upward gravity, orange-to-red-to-transparent color ramp, scale shrinking, additive blend, plus a flickering OmniLight3D.

**Smoke:** slower, larger, alpha blend (not additive), turbulence, scale growing, gray color ramp fading out.

**Pickup glow:** emissive material + sine bob + slow rotation + sparkle particles.

**Damage flash:** the shader flash above, tweened over 0.15 s.

**Dust on landing:** one-shot burst at the feet when `is_on_floor()` changes from false to true.

---

## 9. Performance

- Particle **overdraw** (many large transparent quads stacked) is the usual cost; keep particles small and count modest.
- Reuse effects: pool instead of instantiating constantly in tight loops.
- Set a particle node's **Visibility AABB** correctly, or the node disappears when its default bounding box is offscreen (the Particles toolbar has **Generate Visibility AABB**).
- Limit realtime shadows and costly screen-space effects; profile with the **Debugger -> Profiler / Monitors**.
- Disable effects you don't need on the Compatibility renderer.

---

## 10. Common mistakes

1. **Particles invisible:** no Draw Pass mesh or material, or the visibility AABB is wrong.
2. **Nothing glows:** Glow is off, or the material is not emissive, or the renderer is Compatibility.
3. **Black or opaque quads:** blend mode and transparency are not set on the particle material.
4. **Effect follows the emitter** when it should stay behind (or vice versa): check Local Coords.
5. **One-shot never replays:** call `restart()`, or toggle `emitting`.
6. **Effect spawned as a child of a node that is freed** disappears instantly. Parent it to the level.
7. **Following Godot 3 tutorials:** `Particles` became `GPUParticles`, shader syntax and `ParticlesMaterial` names changed.
8. **Too much bloom and shake:** subtlety reads as quality.

---

## 11. Suggested learning path

1. A one-shot hit spark with GPU particles.
2. The white flash shader and a tween.
3. Glow and a color adjustment in `WorldEnvironment`.
4. Fire with a flickering light.
5. A dissolve shader.
6. A full-screen vignette or damage effect.
