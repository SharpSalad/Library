# Godot Terrain Solutions

Companion to [project structure](godot-project-structure.md) and [raycasting](godot-raycasting.md). Godot has **no built-in terrain sculpting/editor workflow** like Unreal's Landscape; it does provide terrain-related building blocks such as `HeightMapShape3D`. Choose an approach depending on your game. Shortcuts are macOS first, then Windows/Linux.

Last reviewed: 2026-12-01 (Terrain3D Asset Library listing checked; addon compatibility changes by release).

Related notes: [project structure](godot-project-structure.md), [raycasting](godot-raycasting.md), and [AI/navigation](godot-ai.md).

---

## 1. First question: what kind of terrain?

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

## 2. Heightmap basics (how most terrain works)

A **heightmap** is a grayscale image where each pixel's brightness is the ground height at that spot: black = low, white = high. The terrain mesh is a grid of vertices, each pushed up by the matching pixel.

- **Pros:** compact, easy to sculpt and generate, easy collision (`HeightMapShape3D`).
- **Cons:** one height per XY position, so **no caves or overhangs**.

Godot ships `HeightMapShape3D` for collision from a height array, but nothing to sculpt or render it for you. That is where addons come in.

---

## 3. Addons worth knowing

Verify current status and Godot version support in the **AssetLib** (top of the editor) or on GitHub before committing to one; addons move fast.

- **[Terrain3D](https://godotengine.org/asset-library/asset/5572)** (C++ GDExtension): editable heightmap terrain with GPU-driven clipmap mesh, sculpting, texture painting, foliage instancing, and LOD. The Asset Library listing for v1.1.0 says it targets Godot 4.5–4.8+ on Windows, Linux, macOS, and mobile; verify the current release notes and platform caveats before choosing a build. It is designed for large terrain, but that does not make terrain unlimited: collision generation, visible/detail density, texture memory, foliage, and draw distance still cost CPU/GPU/memory. GDExtension binaries are version/platform-specific, and unsupported renderers/platforms may need special handling.
- **Zylann's HTerrain** (GDScript/C++): older, widely used heightmap terrain with painting and detail layers.
- **Zylann's Voxel Tools**: voxel terrain, caves, digging, Minecraft-like or smooth voxel surfaces. Heavier but the only real option for destructible 3D terrain.

**Installing an addon:** put it in `res://addons/`, then **Project -> Project Settings -> Plugins** and tick Enable. Some (GDExtension) need a platform binary matching your OS: check macOS support (Apple Silicon vs Intel) in the release notes before relying on one.

---

## 4. Procedural terrain from noise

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

## 5. Modeled terrain from Blender

1. Model or sculpt in Blender, export as `.glb` (Godot's preferred format).
2. In Godot, double-click the `.glb` to open **Advanced Import Settings**.
3. Tick **Generate -> Physics** (or add collision in the scene tree) to get collision shapes.
4. For large static meshes use **Trimesh** (concave) collision. Never use a concave shape on a moving `RigidBody3D`; it is only for static geometry.

Good for hand-crafted levels. You get full artistic control, caves and overhangs included.

---

## 6. Texturing terrain

A single huge texture looks blurry up close. Terrain tools use **splat maps**: several tiling textures (grass, rock, sand) blended by a mask. Addons handle this. For DIY:

- Write a **shader** that mixes textures by height or slope (`NORMAL.y` is near 1 on flat ground, lower on cliffs: rock on steep slopes, grass on flat).
- **Triplanar mapping** (a checkbox on `StandardMaterial3D`: Albedo -> Triplanar) projects textures from three axes so cliffs don't stretch.

---

## 7. Foliage and scatter

Thousands of individual grass or tree nodes kill performance. Use **`MultiMeshInstance3D`**: one mesh drawn many times with per-instance transforms in a single draw call. Addons like Terrain3D include instancers; for DIY, fill a `MultiMesh` with transforms placed by raycasting down onto the ground (see [raycasting](godot-raycasting.md)).

---

## 8. Navigation on terrain

AI (see [AI](godot-ai.md)) needs a `NavigationRegion3D` with a navigation mesh baked from your terrain geometry. Bake after the terrain is final; for procedural terrain, bake at runtime with `NavigationServer3D` or the region's `bake_navigation_mesh()`.

---

## 9. Limits and performance trade-offs

Terrain is not free just because the surface is represented by a heightmap. A heightmap stores only one elevation for each horizontal coordinate, so it cannot represent caves or overhangs. Voxel terrain can represent those shapes but has more complex generation, collision, and memory costs. A hand-authored mesh is predictable and efficient for a small fixed level, but less convenient to sculpt or stream.

- **Chunking/LOD** reduce work for distant terrain, but add seams, transitions, and authoring complexity; measure on target hardware.
- **Collision has a cost too.** Avoid generating collision for all distant terrain when a local/dynamic collision area is enough. Prefer heightmap collision for broad static heightfields; concave trimesh collision is suitable for static geometry, not moving rigid bodies.
- **Foliage density, texture count/resolution, shadows, and visibility distance** trade visual richness for GPU and memory use. Instance foliage (e.g. `MultiMeshInstance3D`) rather than creating a node for each blade.
- Prefer baked lighting and occlusion culling only where they fit the level and renderer; they are not universal fixes.

Terrain3D's Asset Library listing documents clipmap rendering, up to 10 LOD levels, foliage instancing, and large variable-sized regions. Those are capabilities, not a guarantee of a particular frame rate; profile the actual project, target renderer, and device.

---

## 10. 2D terrain

Use **`TileMapLayer`** with a `TileSet`: paint tiles in the editor. **Terrains** in the TileSet (autotiling) pick the correct edge and corner tiles automatically. Add physics layers to tiles for collision. For caves or destructible 2D, edit tiles at runtime with `set_cell()`.

---

## 11. Common mistakes

1. **Expecting a built-in terrain tool.** There isn't one.
2. **Choosing heightmaps for caves.** Heightmaps cannot do overhangs.
3. **Concave collision on moving bodies.**
4. **Texture stretching on slopes.** Use triplanar.
5. **One node per blade of grass.** Use MultiMesh.
6. **Addon binary missing for your OS or chip.** Check Apple Silicon support.
7. **Building terrain on the main thread** for large sizes, causing freezes.
8. **Skipping the navmesh bake.**

---

## 12. Recommendation for you

For a tilted top-down game: start with modeled or simple mesh levels plus collision. Only reach for Terrain3D if you need sculpted open landscapes, and Voxel Tools only if you need digging.
