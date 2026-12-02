# Rendering and World

**Index:** [Table of Contents](000_table-of-contents.md) · [Foundations](010_foundations.md) · [Scripting and Architecture](020_scripting-and-architecture.md) · [Gameplay and AI](030_gameplay-and-ai.md) · [Animation](040_animation.md) · [UI and Audio](060_ui-and-audio.md) · [Data and Delivery](070_data-and-delivery.md)

<a id="15-terrain"></a>
## 15. Terrain

Companion to [project structure](010_foundations.md#3-project-structure) and [raycasting](030_gameplay-and-ai.md#12-raycasting). Godot has **no built-in terrain sculpting/editor workflow** like Unreal's Landscape; it does provide terrain-related building blocks such as `HeightMapShape3D`. Choose an approach depending on your game. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Terrain3D Asset Library listing checked; addon compatibility changes by release).

Related notes: [project structure](010_foundations.md#3-project-structure), [raycasting](030_gameplay-and-ai.md#12-raycasting), and [AI/navigation](030_gameplay-and-ai.md#10-ai).

---

### 15.1. First question: what kind of terrain?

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

### 15.2. Heightmap basics (how most terrain works)

A **heightmap** is a grayscale image where each pixel's brightness is the ground height at that spot: black = low, white = high. The terrain mesh is a grid of vertices, each pushed up by the matching pixel.

- **Pros:** compact, easy to sculpt and generate, easy collision (`HeightMapShape3D`).
- **Cons:** one height per XY position, so **no caves or overhangs**.

Godot ships `HeightMapShape3D` for collision from a height array, but nothing to sculpt or render it for you. That is where addons come in.

---

### 15.3. Addons worth knowing

Verify current status and Godot version support in the **AssetLib** (top of the editor) or on GitHub before committing to one; addons move fast.

- **[Terrain3D](https://godotengine.org/asset-library/asset/5572)** (C++ GDExtension): editable heightmap terrain with GPU-driven clipmap mesh, sculpting, texture painting, foliage instancing, and LOD. The Asset Library listing for v1.1.0 says it targets Godot 4.5–4.8+ on Windows, Linux, macOS, and mobile; verify the current release notes and platform caveats before choosing a build. It is designed for large terrain, but that does not make terrain unlimited: collision generation, visible/detail density, texture memory, foliage, and draw distance still cost CPU/GPU/memory. GDExtension binaries are version/platform-specific, and unsupported renderers/platforms may need special handling.
- **Zylann's HTerrain** (GDScript/C++): older, widely used heightmap terrain with painting and detail layers.
- **Zylann's Voxel Tools**: voxel terrain, caves, digging, Minecraft-like or smooth voxel surfaces. Heavier but the only real option for destructible 3D terrain.

**Installing an addon:** put it in `res://addons/`, then **Project → Project Settings → Plugins** and tick Enable. Some (GDExtension) need a platform binary matching your OS: check macOS support (Apple Silicon vs Intel) in the release notes before relying on one.

---

### 15.4. Procedural terrain from noise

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

This simple version has no chunking; for large worlds, split it into chunks and build them on a thread.

---

### 15.5. Modeled terrain from Blender

1. Model or sculpt in Blender, export as `.glb` (Godot's preferred format).
2. In Godot, double-click the `.glb` to open **Advanced Import Settings**.
3. Tick **Generate -> Physics** (or add collision in the scene tree) to get collision shapes.
4. For large static meshes use **Trimesh** (concave) collision. Never use a concave shape on a moving `RigidBody3D`; it is only for static geometry.

Good for hand-crafted levels. You get full artistic control, caves and overhangs included.

---

### 15.6. Texturing terrain

A single huge texture looks blurry up close. Terrain tools use **splat maps**: several tiling textures (grass, rock, sand) blended by a mask. Addons handle this. For DIY:

- Write a **shader** that mixes textures by height or slope (`NORMAL.y` is near 1 on flat ground, lower on cliffs: rock on steep slopes, grass on flat).
- **Triplanar mapping** (a checkbox on `StandardMaterial3D`: Albedo -> Triplanar) projects textures from three axes so cliffs don't stretch.

---

### 15.7. Foliage and scatter

Thousands of individual grass or tree nodes kill performance. Use **`MultiMeshInstance3D`**: one mesh drawn many times with per-instance transforms in a single draw call. Addons like Terrain3D include instancers; for DIY, fill a `MultiMesh` with transforms placed by raycasting down onto the ground (see [raycasting](030_gameplay-and-ai.md#12-raycasting)).

---

### 15.8. Navigation on terrain

AI (see [AI](030_gameplay-and-ai.md#10-ai)) needs a `NavigationRegion3D` with a navigation mesh baked from your terrain geometry. Bake after the terrain is final; for procedural terrain, bake at runtime with `NavigationServer3D` or the region's `bake_navigation_mesh()`.

---

### 15.9. Limits and performance trade-offs

Terrain is not free just because the surface is represented by a heightmap. A heightmap stores only one elevation for each horizontal coordinate, so it cannot represent caves or overhangs. Voxel terrain can represent those shapes but has more complex generation, collision, and memory costs. A hand-authored mesh is predictable and efficient for a small fixed level, but less convenient to sculpt or stream.

- **Chunking/LOD** reduce work for distant terrain, but add seams, transitions, and authoring complexity; measure on target hardware.
- **Collision has a cost too.** Avoid generating collision for all distant terrain when a local/dynamic collision area is enough. Prefer heightmap collision for broad static heightfields; concave trimesh collision is suitable for static geometry, not moving rigid bodies.
- **Foliage density, texture count/resolution, shadows, and visibility distance** trade visual richness for GPU and memory use. Instance foliage (e.g. `MultiMeshInstance3D`) rather than creating a node for each blade.
- Prefer baked lighting and occlusion culling only where they fit the level and renderer; they are not universal fixes.

Terrain3D's Asset Library listing documents clipmap rendering, up to 10 LOD levels, foliage instancing, and large variable-sized regions. Those are capabilities, not a guarantee of a particular frame rate; profile the actual project, target renderer, and device.

---

### 15.10. 2D terrain

Use **`TileMapLayer`** with a `TileSet`: paint tiles in the editor. **Terrains** in the TileSet (autotiling) pick the correct edge and corner tiles automatically. Add physics layers to tiles for collision. For caves or destructible 2D, edit tiles at runtime with `set_cell()`.

---

### 15.11. Common mistakes

1. **Expecting a built-in terrain tool.** There isn't one.
2. **Choosing heightmaps for caves.** Heightmaps cannot do overhangs.
3. **Concave collision on moving bodies.**
4. **Texture stretching on slopes.** Use triplanar.
5. **One node per blade of grass.** Use MultiMesh.
6. **Addon binary missing for your OS or chip.** Check Apple Silicon support.
7. **Building terrain on the main thread** for large sizes, causing freezes.
8. **Skipping the navmesh bake.**

---

### 15.12. Recommendation for you

For a tilted top-down game: start with modeled or simple mesh levels plus collision. Only reach for Terrain3D if you need sculpted open landscapes, and Voxel Tools only if you need digging.

---

<a id="16-visual-effects"></a>
## 16. Visual Effects

Companion to the primer section. Covers particles, shaders, lights, post-processing and common effect recipes. Unreal equivalents: Niagara/Cascade, Materials, Post Process Volume. Shortcuts are macOS first, then Windows/Linux.

Related notes: [coroutines and tweening](020_scripting-and-architecture.md#5-coroutines-and-tweening), [camera effects](030_gameplay-and-ai.md#11-camera), [audio](060_ui-and-audio.md#18-audio), and [animation](040_animation.md#13-animation).

---

### 16.1. The toolbox

| Tool | Good for |
|---|---|
| **Particles** (`GPUParticles`, `CPUParticles`) | Fire, smoke, sparks, dust, rain, hit bursts |
| **Shaders** | Dissolves, outlines, water, glow, distortion, custom materials |
| **Tweens / AnimationPlayer** | Flashes, scale pops, screen shake, fades |
| **Lights and Environment** | Glow, fog, color grading, mood |
| **Meshes with animated materials** | Slashes, beams, shockwaves |
| **Decals** | Bullet holes, blood, footprints |

---

### 16.2. Particles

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

### 16.3. Shaders

A **shader** is a small program run on the GPU for every vertex or pixel. Godot's shading language resembles GLSL.

Create: select a mesh/sprite -> Material -> New **ShaderMaterial** -> Shader -> New Shader (choose type: Spatial for 3D, CanvasItem for 2D, Particles, Sky, Fog).

A tiny CanvasItem example: flash white on hit. For tween sequencing and parameter animation, see the [canonical tweening note](020_scripting-and-architecture.md#5-coroutines-and-tweening).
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

### 16.4. Environment and post-processing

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

### 16.5. Lighting for effects

- **`OmniLight3D` / `SpotLight3D`:** add a light to fire or explosions and animate its energy with a tween for a flicker.
- **Emissive materials** (Emission enabled) glow and, with Glow on, bloom.
- **`PointLight2D`** with a gradient texture gives 2D glow and dynamic light; needs `CanvasModulate` to darken the scene first.

---

### 16.6. Screen shake and hit stop (game feel)

**Screen shake:** add a random offset to a camera (or its pivot) that decays over time; see [camera effects](030_gameplay-and-ai.md#11-camera).

**Hit stop (freeze frame):** briefly slow the game on a strong hit.
```gdscript
func hit_stop(duration := 0.06, scale := 0.05) -> void:
	Engine.time_scale = scale
	await get_tree().create_timer(duration, true, false, true).timeout
	Engine.time_scale = 1.0
```
`Engine.time_scale` slows gameplay and, by default, also slows `SceneTree.create_timer()`. Passing `ignore_time_scale = true` (the fourth argument) makes the timer measure real elapsed time, so do not multiply `duration` by `scale` as well. Otherwise the hit stop lasts much longer than intended. The timer still waits while the tree is paused because `process_always` is `true`. Keep durations tiny: 50-100 ms is already strong.

---

### 16.7. Decals and trails

- **`Decal` node (3D):** projects a texture onto surfaces within its box: bullet holes, scorch marks, blood. Set albedo/normal/emission textures and a lifetime.
- **`Line2D` / `MeshInstance3D` ribbons:** weapon trails and motion streaks: keep a list of recent positions and update points each frame.

---

### 16.8. Recipes

**Hit spark:** one-shot particles, additive blend, short lifetime (0.2 s), high initial velocity, damping, scale curve shrinking to 0, bright-to-transparent color ramp.

**Fire:** continuous particles, upward gravity, orange-to-red-to-transparent color ramp, scale shrinking, additive blend, plus a flickering OmniLight3D.

**Smoke:** slower, larger, alpha blend (not additive), turbulence, scale growing, gray color ramp fading out.

**Pickup glow:** emissive material + sine bob + slow rotation + sparkle particles.

**Damage flash:** the shader flash above, tweened over 0.15 s.

**Dust on landing:** one-shot burst at the feet when `is_on_floor()` changes from false to true.

---

### 16.9. Performance

- Particle **overdraw** (many large transparent quads stacked) is the usual cost; keep particles small and count modest.
- Reuse effects: pool instead of instantiating constantly in tight loops.
- Set a particle node's **Visibility AABB** correctly, or the node disappears when its default bounding box is offscreen (the Particles toolbar has **Generate Visibility AABB**).
- Limit realtime shadows and costly screen-space effects; profile with the **Debugger -> Profiler / Monitors**.
- Disable effects you don't need on the Compatibility renderer.

---

### 16.10. Common mistakes

1. **Particles invisible:** no Draw Pass mesh or material, or the visibility AABB is wrong.
2. **Nothing glows:** Glow is off, or the material is not emissive, or the renderer is Compatibility.
3. **Black or opaque quads:** blend mode and transparency are not set on the particle material.
4. **Effect follows the emitter** when it should stay behind (or vice versa): check Local Coords.
5. **One-shot never replays:** call `restart()`, or toggle `emitting`.
6. **Effect spawned as a child of a node that is freed** disappears instantly. Parent it to the level.
7. **Following Godot 3 tutorials:** `Particles` became `GPUParticles`, shader syntax and `ParticlesMaterial` names changed.
8. **Too much bloom and shake:** subtlety reads as quality.

---

### 16.11. Suggested learning path

1. A one-shot hit spark with GPU particles.
2. The white flash shader and a tween.
3. Glow and a color adjustment in `WorldEnvironment`.
4. Fire with a flickering light.
5. A dissolve shader.
6. A full-screen vignette or damage effect.

---
