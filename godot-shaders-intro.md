# Shaders in Godot 4 Run on the GPU per Pixel/Vertex for Effects Nodes Can't Do (or Do Slowly) — canvas_item (2D) and spatial (3D)

A **shader** is a tiny program that runs on the **GPU**, massively in parallel, executing **per vertex** (corner points) and **per pixel/fragment** (every pixel drawn). You use it for visual effects that nodes/CPU can't do, or can do but only slowly — things like a hit flash, outlines, dissolve, water waves, glow, screen distortion. Godot has its own language called **GDShader** (Godot Shading Language), similar to **GLSL** but simplified — written in a `.gdshader` file or inline in a ShaderMaterial.

> Rule of thumb: if the effect has to be computed for **every pixel, every frame** (color flowing across the whole image, glowing edges) → shader. If you're just moving/rotating/changing the modulate of the whole thing → a node/tween is enough, no shader needed.

## The two main types: shader_type

The first line of every shader declares what it's for:

| `shader_type` | Used with | Example nodes |
|---|---|---|
| `canvas_item` | Everything **2D** (Sprite2D, TileMap, **Control/UI** of all kinds) | Sprite2D, TextureRect |
| `spatial` | **3D** work (MeshInstance3D) | MeshInstance3D |
| `particles` | Logic for **GPUParticles2D/3D** (computing particle positions) | GPUParticles2D |
| `sky` / `fog` | Sky / volumetric fog (3D) | WorldEnvironment |

This note focuses on **`canvas_item`** (2D) because it's the most common in 2D/pixel-art games and also covers UI.

## Structure: vertex() / fragment() / built-ins / uniforms

A shader is made of three processor functions (write only the ones you need, not all):

```gdshader
shader_type canvas_item;

void vertex() {
    // Runs per "corner point" of the mesh — move the VERTEX position, edit UV
}

void fragment() {
    // Runs per "every pixel" — set the output color in COLOR (the most commonly used one)
}

void light() {
    // Adjust the response to 2D light (Light2D) — rarely used
}
```

### Built-in variables (canvas_item, Godot 4)

Values the engine feeds you, ready to use — **all uppercase**:

- **`UV`** — texture coordinates normalized `0.0`–`1.0` (top-left 0,0 → bottom-right 1,1). Available in both vertex/fragment
- **`COLOR`** — the input color (vertex color × texture × modulate), and also an **output**: writing `COLOR` in `fragment()` is the color actually drawn
- **`TEXTURE`** — the node's main texture (e.g. a Sprite2D's image), a `sampler2D`, read with `texture(TEXTURE, UV)`
- **`TEXTURE_PIXEL_SIZE`** — the size of one pixel in UV units (`vec2`), used for outline/blur (stepping UV one pixel at a time)
- **`SCREEN_UV`** — this pixel's UV coordinate on the **screen** (used for distortion/glass)
- **`VERTEX`** — the vertex position in local space (edit it in `vertex()` for wave/wobble)
- **`MODULATE`** — the node's modulate value
- **`TIME`** — seconds since engine start — the backbone of animation in a shader (`sin(TIME)`)
- **`FRAGCOORD`** — the pixel coordinate on screen (screen-space)

> Godot 4 **no longer has `SCREEN_TEXTURE`** as a built-in (it existed in 3.x). In 4.x you have to declare `uniform sampler2D screen_tex : hint_screen_texture;` yourself if you want to read the screen image.

### uniform — passing values from GDScript into a shader

A `uniform` is an input variable set from the outside (the Inspector or GDScript). It can carry a **hint** describing its type/range:

```gdshader
uniform vec4 tint_color : source_color;            // source_color = show a color picker (correct sRGB→linear)
uniform float strength : hint_range(0.0, 1.0, 0.01); // hint_range(min, max, step) = a slider in the Inspector
uniform int width : hint_range(0, 5, 1);
uniform sampler2D noise_tex;                        // pass an extra texture (e.g. noise for dissolve)
```

- `source_color` = tells Godot this uniform is a **color** → the Inspector shows a color picker and converts the color space correctly (important — without it, colors come out wrong)
- `hint_range(min, max, step)` = clamps the range + shows it as a slider

## ShaderMaterial vs StandardMaterial3D / CanvasItemMaterial

- **ShaderMaterial** = a material that uses your own custom shader. Plug a `.gdshader` into it and set uniforms. **This is the one you use to run a shader you wrote.**
- **StandardMaterial3D** (3D) / **CanvasItemMaterial** (2D) = ready-made materials with checkbox properties (blend mode, normal map, etc.), but you can't write your own shader in them.

How to use it: create a ShaderMaterial → assign your shader → assign it to the node's `material` (Sprite2D, TextureRect, etc.).

## Real examples (canvas_item)

### 1. White Flash — a white flash when hit (hit effect)

```gdshader
shader_type canvas_item;

uniform float flash_amount : hint_range(0.0, 1.0) = 0.0;
uniform vec4 flash_color : source_color = vec4(1.0);

void fragment() {
    vec4 tex = texture(TEXTURE, UV);
    // Mix the normal color with the flash color by flash_amount, but keep the original alpha (don't flash transparent areas)
    COLOR.rgb = mix(tex.rgb, flash_color.rgb, flash_amount);
    COLOR.a = tex.a;
}
```

### 2. Outline — an outline around a sprite (from godotshaders.com, adapted to use TEXTURE_PIXEL_SIZE)

```gdshader
shader_type canvas_item;

uniform int width : hint_range(0, 5, 1) = 1;
uniform vec4 outline_color : source_color = vec4(1.0, 1.0, 1.0, 1.0);

void fragment() {
    vec2 size = TEXTURE_PIXEL_SIZE;
    vec4 tex = texture(TEXTURE, UV);
    if (tex.a == 0.0) {
        // This pixel is transparent — if there's an opaque pixel nearby within `width` → draw the outline color
        float a = 0.0;
        for (int x = -width; x <= width; x++) {
            for (int y = -width; y <= width; y++) {
                a += texture(TEXTURE, UV + vec2(float(x), float(y)) * size).a;
            }
        }
        if (a > 0.0) {
            COLOR = outline_color;
            COLOR.a = outline_color.a;
        } else {
            COLOR = tex;
        }
    } else {
        COLOR = tex;
    }
}
```

### 3. Dissolve — dissolving away by noise (used on death/teleport)

```gdshader
shader_type canvas_item;

uniform sampler2D dissolve_noise;
uniform float threshold : hint_range(0.0, 1.0) = 0.0; // 0=full, 1=fully gone
uniform vec4 edge_color : source_color = vec4(1.0, 0.5, 0.0, 1.0);

void fragment() {
    vec4 tex = texture(TEXTURE, UV);
    float n = texture(dissolve_noise, UV).r;
    if (n < threshold) {
        discard; // drop this pixel entirely (truly transparent)
    } else if (n < threshold + 0.05) {
        COLOR = edge_color; // glowing edge along the dissolve line
    } else {
        COLOR = tex;
    }
}
```

## Setting shader parameters from GDScript (at runtime)

In Godot 4 use **`set_shader_parameter()`** (in 3.x it was `set_shader_param()` — the name changed):

```gdscript
extends Sprite2D

@onready var mat: ShaderMaterial = material as ShaderMaterial

func flash() -> void:
    # Tween flash_amount 0 → 1 → 0 to show a quick flash when hit
    var tw := create_tween()
    tw.tween_method(_set_flash, 0.0, 1.0, 0.05)
    tw.tween_method(_set_flash, 1.0, 0.0, 0.15)

func _set_flash(v: float) -> void:
    mat.set_shader_parameter("flash_amount", v)

func _ready() -> void:
    # Read a value back with get_shader_parameter()
    mat.set_shader_parameter("flash_color", Color.WHITE)
```

> Pitfall: the parameter name in `set_shader_parameter("flash_amount", ...)` must **match exactly** the `uniform` name in the shader. A typo fails silently — no error, no effect. And you must cast `material as ShaderMaterial` first; if the node has a different material type you'll get `null`.

## Sources
- https://github.com/godotengine/godot-docs/blob/master/tutorials/shaders/shader_reference/canvas_item_shader.rst
- https://godotengine.org/article/godot-40-gets-global-and-instance-shader-uniforms/
- https://godotshaders.com/shader/2d-outline-shader/
- https://www.kodeco.com/43354079-introduction-to-shaders-in-godot-4
- https://gdscript.com/solutions/shaders-in-godot/

## See also
- **2D Animation** — shader flash/dissolve effects are usually triggered in sync with AnimationPlayer/sprite animation on hit/death
- **3D Materials and Lighting** — the 3D side uses `shader_type spatial` with StandardMaterial3D, a different set of built-ins than canvas_item
- **Performance Optimization** — shaders run on the GPU for every pixel; watch out for nested loops (high outline width) eating fill-rate
- **UI Control** — Control/UI are also canvas_item, so you can put a shader (glow/flash) on a TextureRect/Panel the same way
