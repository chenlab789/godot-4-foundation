# Make 3D Godot 4.x scenes visible and good-looking with StandardMaterial3D (PBR) + Light3D + WorldEnvironment glow/fog

A 3D scene in Godot that only has bare meshes looks "flat and dark" — the three things that make it visible and atmospheric are **material** (the surface of objects), **light**, and **WorldEnvironment** (ambient/sky/fog/glow). Unlike 2D, where a sprite is bright on its own without any light — in 3D, if there is no light at all, everything turns black (unless you rely on ambient/emission).

## StandardMaterial3D — PBR workflow

Godot 4's standard material is `StandardMaterial3D`, using PBR (Physically Based Rendering) — you define the surface of an object with the main channels:

- `albedo_color` / `albedo_texture` — the base color
- `metallic` (0–1) — how metallic it is
- `roughness` (0–1) — rough/matte (1) vs smooth/glossy (0)
- `emission_enabled` + `emission` + `emission_energy_multiplier` — emits its own light (use together with glow to make things glow)
- `normal_enabled` + `normal_texture` — a normal map that makes the surface look bumpy without adding polygons
- `transparency` — the transparency mode (alpha, alpha scissor)

You can set these in the Inspector, or create them in code:

```gdscript
extends MeshInstance3D

func _ready() -> void:
	var mat := StandardMaterial3D.new()
	mat.albedo_color = Color(0.1, 0.7, 0.3)        # green
	mat.metallic = 0.0
	mat.roughness = 0.4
	mat.emission_enabled = true
	mat.emission = Color(0.0, 1.0, 0.4)
	mat.emission_energy_multiplier = 2.0           # glows (stands out more if glow is enabled)
	material_override = mat                          # override the material of the entire mesh
```

`material_override` overrides the whole mesh; if you want to override only one surface, use `set_surface_override_material(idx, mat)`.

## Other material families (brief intro)

- `ORMMaterial3D` — like StandardMaterial3D but packs Occlusion/Roughness/Metallic into a single texture (from a Substance/glTF workflow), saving texture slots
- `ShaderMaterial` — write your own shader (the Godot Shading Language, similar to GLSL) for effects StandardMaterial can't do, such as dissolve, water, toon — `mat.shader = preload("res://my.gdshader")` then set `mat.set_shader_parameter("name", value)`

## Light3D — the 3 types you use most

If there is no light at all, the scene goes dark (you can only rely on ambient/emission) — place at least one light:

- `DirectionalLight3D` — parallel light, the "sun", illuminating the whole scene along the direction it faces (position doesn't matter, only direction). Set the direction by rotating the node.
- `OmniLight3D` — a bulb radiating in all directions from a point (a point light), with an `omni_range`
- `SpotLight3D` — a spotlight shaped like a cone, with `spot_range` / `spot_angle`

Every light has `light_energy` (brightness), `light_color`, and `shadow_enabled` (turn on shadows — costs more but looks much better).

```gdscript
extends Node3D

@onready var sun: DirectionalLight3D = $DirectionalLight3D
@onready var lamp: OmniLight3D = $OmniLight3D

func _ready() -> void:
	sun.light_energy = 1.2
	sun.shadow_enabled = true
	sun.rotation_degrees = Vector3(-50, -30, 0)   # angle the sunlight comes down at

func toggle_lamp(on: bool) -> void:
	lamp.visible = on                              # turn the lamp off/on
	# or dim it: lamp.light_energy = 0.0 .. 3.0
```

## WorldEnvironment — the thing that gives a scene "atmosphere"

Place one `WorldEnvironment` node in the scene and assign it an `Environment` resource — it controls the atmosphere of the entire scene:

- **ambient light / sky** — light from all directions (so shadows aren't pitch black); use `Sky` + `ProceduralSkyMaterial` to make a sky
- **fog** — distance fog (there's `volumetric_fog` too) for depth/atmosphere
- **tonemap** — the color-mapping mode (Filmic / ACES) to make the image look cinematic
- **glow / bloom** — bright things (high emission) bloom and glow — this is what makes neon/lights look like they're "glowing"
- **SSAO / SSIL / SSR** — screen-space ambient occlusion in nooks / GI / reflections, adding realism

```gdscript
extends WorldEnvironment

func _ready() -> void:
	var env: Environment = environment
	# ambient so shadows aren't pitch black
	env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
	env.ambient_light_color = Color(0.2, 0.25, 0.3)
	env.ambient_light_energy = 0.5
	# glow / bloom — high emission will bloom and glow
	env.glow_enabled = true
	env.glow_intensity = 0.8
	env.glow_bloom = 0.2
	env.glow_hdr_threshold = 1.0      # only brightness above this value will glow
	# distance fog
	env.fog_enabled = true
	env.fog_density = 0.01
	env.tonemap_mode = Environment.TONE_MAPPER_FILMIC

func set_night() -> void:
	environment.glow_intensity = 1.4   # at night, crank up glow to make neon stand out
	environment.fog_density = 0.03
```

Note: glow stands out on objects whose emission energy exceeds `glow_hdr_threshold` — so glowing objects need their `emission_energy_multiplier` set high enough (see the material example above).

## Baked vs Realtime GI (trade-off intro)

- **realtime** — lights/shadows are computed every frame, freely adjustable at runtime, but heavy on the GPU
- **LightmapGI** (baked) — "bakes" indirect light (bounces) into a lightmap ahead of time → a static scene looks very nice and is light at runtime, but you must re-bake every time you move static geometry/lights; use with lights set to `light_bake_mode = STATIC`
- `VoxelGI` / `SDFGI` — realtime GI for large scenes (SDFGI suits open worlds, no baking needed) but more expensive
- trade-off: static scene + need high framerate/mobile → bake; dynamic scene/changing light → realtime or SDFGI

## Renderer — when to choose which

Godot 4 has 3 rendering methods (chosen in Project Settings → Rendering → Renderer; switchable later, but some features differ):

- **Forward+** — full features (SDFGI, SSIL, full volumetric fog) for modern **desktop** GPUs — the default for new projects
- **Mobile** — drops the heavy features, aimed at phones/tablets that support Vulkan
- **Compatibility** — uses OpenGL ES 3 / WebGL2 for **web export, older phones, low-spec machines** — the fewest features (no SDFGI, glow/some features limited)

Choose: desktop/PC game → Forward+, exporting to web → Compatibility, mid-range mobile → Mobile.

## See also
- **3D Basics** — you need 3D nodes + a camera + a character before materials/light have anything to shine on
- **Custom Resource** — `Material` / `Environment` are Resources; save them as `.tres` and reuse across scenes
- **Node and Scene Model** — WorldEnvironment / Light are nodes placed in the scene tree like any other node
- **GDScript Essentials** — typed GDScript + `preload` used to load shaders/materials in code
- **Godot Foundation** — the hub gathering all Godot knowledge
