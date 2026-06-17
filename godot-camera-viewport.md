# Godot 4.x: controlling Camera2D (follow + smoothing + limit + screen shake) and splitting rendering with SubViewport

In Godot 4.x, **Camera2D** controls the 2D scene's viewpoint, while **Viewport/SubViewport** handle separate rendering (minimap, split-screen, render texture). Several properties were renamed from Godot 3 — for example, the old `smoothing_enabled` became **`position_smoothing_enabled`**.

## Camera2D — current, smoothing, limit, zoom

A Camera2D with `enabled = true` that's in the tree becomes active on its own. If you have several, you choose which one is current with `make_current()`.

```gdscript
extends Camera2D

func _ready() -> void:
    enabled = true
    make_current()                       # force this camera to be the active one (needed when there are several)

    position_smoothing_enabled = true    # camera glides to follow smoothly (the new Godot 4 name)
    position_smoothing_speed = 5.0       # pixels/second of the smoothing

    # limit the camera from going past the map edges (in pixels, in world space)
    limit_left = 0
    limit_top = 0
    limit_right = 2048
    limit_bottom = 1536
    limit_smoothed = true                # ease to a stop when hitting an edge

    zoom = Vector2(2.0, 2.0)             # larger = zoomed in; x and y should match
```

Key properties/methods:
- **enabled** / **make_current()** — choose the active camera (enabled defaults to true)
- **position_smoothing_enabled** + **position_smoothing_speed** — the camera glides to follow (instead of snapping)
- **limit_left/right/top/bottom** — the world bounds the camera may not cross (prevents "seeing outside the map"); **limit_smoothed** eases to a stop
- **drag_horizontal_enabled** / drag margin — the camera only moves once the player passes the margin (letting them walk around the middle of the screen a bit before the camera follows)
- **zoom** (Vector2) — larger = zoom in
- **offset** (Vector2) — a relative offset "specifically meant for camera shake"
- **align()** snaps to the node being followed; **reset_smoothing()** sets the position instantly without waiting for the smoothing

## Following the player

There are two approaches: (a) make the Camera2D a **child of the player** node and turn on `position_smoothing` — it follows automatically, the easiest way; or (b) keep the camera outside the player and `lerp` its position yourself (more precise control, e.g. look-ahead).

```gdscript
extends Camera2D
@export var target: Node2D

func _process(delta: float) -> void:
    if target:
        global_position = global_position.lerp(target.global_position, 8.0 * delta)
```

## Screen shake — trauma + decay (Godot 4)

The popular technique: keep a **trauma** value (0..1) that decays over time, raise it to a power, and multiply it into the camera's `offset` — use `offset`, not `position`, because offset exists exactly for shake and won't interfere with the follow logic. Connects to Game Juice.

```gdscript
extends Camera2D

@export var decay: float = 0.8                       # how fast trauma decays [0,1]
@export var max_offset: Vector2 = Vector2(100, 75)   # max shake strength (pixels)
@export var max_roll: float = 0.1                    # max rotation (radians), use just a little

var trauma: float = 0.0
var trauma_power: int = 2                            # exponent 2-3
var rng := RandomNumberGenerator.new()

func _ready() -> void:
    rng.randomize()

func add_trauma(amount: float) -> void:             # call this when hit / on an explosion
    trauma = minf(trauma + amount, 1.0)

func _process(delta: float) -> void:
    if trauma > 0.0:
        trauma = maxf(trauma - decay * delta, 0.0)
        _shake()
    else:
        offset = Vector2.ZERO
        rotation = 0.0

func _shake() -> void:
    var amount: float = pow(trauma, trauma_power)
    rotation = max_roll * amount * rng.randf_range(-1.0, 1.0)
    offset.x = max_offset.x * amount * rng.randf_range(-1.0, 1.0)
    offset.y = max_offset.y * amount * rng.randf_range(-1.0, 1.0)
```

For a smoother shake than per-frame random, sample **FastNoiseLite** instead of `randf_range` (Godot 4 no longer has OpenSimplexNoise):

```gdscript
var noise := FastNoiseLite.new()
var noise_y: float = 0.0

func _shake_noise() -> void:
    noise_y += 1.0
    var amount: float = pow(trauma, trauma_power)
    offset.x = max_offset.x * amount * noise.get_noise_2d(0.0, noise_y)
    offset.y = max_offset.y * amount * noise.get_noise_2d(100.0, noise_y)
```

## Viewport / SubViewport — separate rendering

A **SubViewport** renders a scene off to the side as a texture — used for a minimap, split-screen, showing 3D inside a 2D UI, or render-to-texture. It must sit inside a **SubViewportContainer** to show on screen (or you grab `get_texture()` and stick it onto a TextureRect/Sprite yourself).

```
SubViewportContainer
└── SubViewport
    ├── Camera2D        # this sub-viewport's camera (the minimap)
    └── World (the scene re-rendered / instanced)
```

```gdscript
# pull the image from the SubViewport and stick it elsewhere (e.g. a minimap on the HUD)
@onready var sub_vp: SubViewport = $SubViewportContainer/SubViewport
@onready var mini: TextureRect = $HUD/MinimapRect

func _ready() -> void:
    mini.texture = sub_vp.get_texture()
```

## World space vs screen space + CanvasLayer

- **world space** = coordinates in the scene (they shift as the camera moves); **screen space** = coordinates on the actual screen
- `get_global_mouse_position()` returns the mouse position in **world space** (already accounting for camera/zoom), so you can aim at things in the scene directly — unlike `get_viewport().get_mouse_position()`, which is screen space
- **CanvasLayer**: put UI/HUD under a CanvasLayer and it **won't move with the camera** (it's drawn on a fixed layer). This is the correct way to keep a HUD from scrolling with the scene. Connects to UI / Control.

## Pitfalls

- With multiple Camera2D nodes (e.g. cutscene + gameplay) you must `make_current()` the one you want, or it gets confused about who controls the screen.
- **UI must live in a CanvasLayer** — if you hang a Control under a world node, it'll drift with the camera/zoom and look wrong.
- Shake uses `offset`, not `global_position` — otherwise it stomps on the follow logic.
- `position_smoothing_enabled` is the Godot 4 name — old code that writes `smoothing_enabled` is Godot 3 and won't work.

## Sources
- https://docs.godotengine.org/en/stable/classes/class_camera2d.html
- https://kidscancode.org/godot_recipes/4.x/2d/screen_shake/index.html
- https://uhiyama-lab.com/en/notes/godot/camera2d-techniques/
- https://docs.huihoo.com/godotengine/godot-docs/godot/classes/class_camera2d.html
- https://www.youtube.com/watch?v=9j7I_mEm49I

## See also
- **Game Juice** — screen shake is foundational juice; trauma+decay is the core pattern for feel.
- **2D Movement** — camera follow pairs with player movement, with look-ahead in the running direction.
- **UI / Control** — the HUD/minimap must live in a CanvasLayer to avoid scrolling with the camera.
- **Input Handling** — `get_global_mouse_position()` converts the mouse to world space for aiming/clicking in the scene.
- **Node & Scene model** — SubViewportContainer > SubViewport > Camera2D is the node structure for separate rendering.
