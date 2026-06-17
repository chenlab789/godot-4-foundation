# Godot 4 2D lighting starts with CanvasModulate to darken the whole scene first, then you carve out light with PointLight2D and shadows with LightOccluder2D

By default a 2D scene in Godot is **unshaded** (no lighting or shadows — fast to render, but flat and dull-looking). To pull off a "nighttime + torchlight" look you stack three layers in order: **(1) CanvasModulate tints the whole scene dark → (2) PointLight2D / DirectionalLight2D carve out light at specific spots → (3) LightOccluder2D makes objects block light and cast shadows**. If you skip layer 1 and add lights straight away, the scene is already bright and the lights have no visible effect (the Add blend mode adds on top of something that's already fully lit).

## 1. CanvasModulate — the darkness base (ambient)

`CanvasModulate` is the node that sets the **base ambient color** = the final color of any area that **no 2D light reaches**. Use exactly one per scene (multiple ones conflict). Set a dark blue/black for nighttime.

```gdscript
# NightScene.gd — set a nighttime mood
extends Node2D

@onready var canvas_modulate: CanvasModulate = $CanvasModulate

func _ready() -> void:
	# dark bluish-gray = faint moonlight; areas the light doesn't reach will be this color
	canvas_modulate.color = Color(0.12, 0.14, 0.28)
```

> Careful: without a CanvasModulate the scene is fully lit (color = white) — a PointLight2D using the Add blend mode adds on top of that white and you can't see the cone of light. CanvasModulate always comes first.

## 2. PointLight2D — a point light (Godot 4's replacement for Godot 3's old Light2D)

`PointLight2D` casts light in all directions from a single point. Key properties:

- **texture** — the image that defines the light's shape and size. You normally use a **soft white radial gradient** (a white circle in the center fading out to the edge). No texture = no light.
- **energy** — intensity (a multiplier). Higher = brighter.
- **color** — the light's color (warm orange = torch, blue = magic).
- **texture_scale** — scale the light up/down from the texture's native size.
- **offset** — shift the light's position without moving its shadow.
- **height** — a virtual height; it matters when using a normal map (see section 5).
- **blend_mode** — an enum: `PointLight2D.BLEND_MODE_ADD` (default, adds light = brighter) · `BLEND_MODE_SUB` (subtracts = makes a shadow / a special dark light) · `BLEND_MODE_MIX` (mixes the texture with what's beneath).

```gdscript
# build a radial light texture in code (no need to load an external .png)
func make_light_texture(size: int = 256) -> GradientTexture2D:
	var grad := Gradient.new()
	grad.set_color(0, Color(1, 1, 1, 1))      # opaque white in the center
	grad.set_color(1, Color(1, 1, 1, 0))      # transparent at the edge
	var tex := GradientTexture2D.new()
	tex.gradient = grad
	tex.fill = GradientTexture2D.FILL_RADIAL
	tex.fill_from = Vector2(0.5, 0.5)
	tex.fill_to = Vector2(1.0, 0.5)
	tex.width = size
	tex.height = size
	return tex
```

## 3. DirectionalLight2D — single-direction light across the whole scene

`DirectionalLight2D` simulates sunlight/moonlight = parallel rays across the entire scene (the direction comes from the node's rotation). Notable properties:

- **height** (0.0–1.0) — affects how much the light tilts when using a normal map.
- **max_distance** — the shadow cull distance (in pixels).

Use it together with CanvasModulate to give the whole scene a faint "single-direction" light, then add PointLight2D as focal highlights.

## 4. LightOccluder2D + OccluderPolygon2D — shadows

Shadows happen when an object **blocks light**. The steps:

1. Turn on **Shadow > Enabled** (`shadow_enabled = true`) on the PointLight2D / DirectionalLight2D.
2. Add a `LightOccluder2D` as a child of the object you want to cast a shadow (a wall, a pillar, a character).
3. Assign an `OccluderPolygon2D` resource into the LightOccluder2D's `occluder`, with a polygon surrounding the object's shape.

Shadow properties on the light:
- **shadow_enabled** — turn shadows on
- **shadow_color** — the color inside the shadow (default black)
- **shadow_filter** — `SHADOW_FILTER_NONE` / `SHADOW_FILTER_PCF5` / `SHADOW_FILTER_PCF13` (higher = softer)
- **shadow_filter_smooth** — adjust how blurry the shadow edge is

```gdscript
# give a wall a shadow in code
func add_occluder_to(wall: Node2D, half_size: Vector2) -> void:
	var occ := LightOccluder2D.new()
	var poly := OccluderPolygon2D.new()
	poly.polygon = PackedVector2Array([
		Vector2(-half_size.x, -half_size.y),
		Vector2( half_size.x, -half_size.y),
		Vector2( half_size.x,  half_size.y),
		Vector2(-half_size.x,  half_size.y),
	])
	occ.occluder = poly
	wall.add_child(occ)
```

### Light mask / item cull mask — choose which sprite is hit by which light
- **range_item_cull_mask** (Range > Item Cull Mask) on the light — controls which nodes *receive light* from this light (compared bit-wise against the CanvasItem's `light_mask`)
- **shadow_item_cull_mask** (Shadow > Item Cull Mask) — controls which occluders *cast shadows* from this light
- **occluder_light_mask** on the LightOccluder2D — controls which lights this occluder blocks

Use them to separate layers — e.g. have the character's light hit the floor/enemy sprites but not the UI or a background you don't want lit.

## 5. Normal maps give a sprite depth

Add a **normal map** through a `CanvasTexture` resource on the `Sprite2D` (not by assigning the texture directly):
- **CanvasTexture.diffuse_texture** — the actual color image (base color)
- **CanvasTexture.normal_texture** — the normal map (the bluish-purple image that encodes surface direction)
- **CanvasTexture.specular_texture / specular_color / specular_shininess** — shininess/reflection

After adding a normal map you must **raise the light's `height`** so the light tilts and the depth becomes visible (low height = light straight-on, normals don't stand out). The result is that a flat sprite looks bumpy and grooved as the light moves across it.

## 6. Pattern: a light attached to the player + a flickering torch

A light on the player = place a `PointLight2D` as a **child of the player** and it follows along on its own. A flickering torch = jitter `energy` with noise/tween:

```gdscript
# Torch.gd — a softly flickering torch using FastNoiseLite (smoother than randf because it's continuous)
extends PointLight2D

@export var base_energy: float = 1.2
@export var flicker_amount: float = 0.35
@export var flicker_speed: float = 8.0

var _noise := FastNoiseLite.new()
var _t: float = 0.0

func _ready() -> void:
	color = Color(1.0, 0.7, 0.35)      # warm orange
	texture = _make_radial()           # set the light texture (see the function in section 2)
	shadow_enabled = true
	_noise.seed = randi()
	_noise.frequency = 0.5

func _process(delta: float) -> void:
	_t += delta * flicker_speed
	# noise returns -1..1 → energy swings around base continuously, no stutter
	var n := _noise.get_noise_1d(_t)
	energy = base_energy + n * flicker_amount
	# nudge the offset slightly so the flame wavers
	offset = Vector2(n, _noise.get_noise_1d(_t + 100.0)) * 2.0

func _make_radial() -> GradientTexture2D:
	var grad := Gradient.new()
	grad.set_color(0, Color(1, 1, 1, 1))
	grad.set_color(1, Color(1, 1, 1, 0))
	var tex := GradientTexture2D.new()
	tex.gradient = grad
	tex.fill = GradientTexture2D.FILL_RADIAL
	tex.fill_from = Vector2(0.5, 0.5)
	tex.fill_to = Vector2(1.0, 0.5)
	return tex
```

A dark top-down farming ARPG can use this approach for atmosphere: `CanvasModulate` tints the dungeon dark + a `PointLight2D` attached to the player as a cone of light that follows along + LightOccluder2D running along the tilemap walls so shadows shift as you walk. This instantly gives a dark game its mood.

## Sources
- https://docs.godotengine.org/en/4.4/tutorials/2d/2d_lights_and_shadows.html
- https://github.com/godotengine/godot-docs/blob/master/tutorials/2d/2d_lights_and_shadows.rst
- https://uhiyama-lab.com/en/notes/godot/godot-2d-lighting-pointlight2d-shadows/
- https://medium.com/@merxon22/godot-mastering-2d-lighting-a949320e1f68
- https://www.connorwolf.com/post/realtime-2d-lighting-with-shadows-on-isometric-tiles-in-godot-4-4

## See also
- **2D TileMap** — LightOccluder2D ties into the tilemap collision so dungeon walls cast shadows along the level.
- **Shaders Intro** — normal map / specular + a custom 2D light shader build on the CanvasTexture this atom uses.
- **Camera & Viewport** — the player's light works together with the camera that follows them; in a dark scene you only see inside the cone of light.
- **Particles** — sparks/dust inside the torch's light cone add atmosphere that light alone can't produce.
- **2D Movement** — the PointLight2D is a child of the player node, which moves via this movement system.
