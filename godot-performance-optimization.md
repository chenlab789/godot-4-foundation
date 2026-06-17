# In Godot 4.x, always profile before you optimize — fix the real bottleneck, don't guess

# Godot 4.x Performance Optimization

**Core claim: don't optimize by guessing — open the Profiler and find the real bottleneck first, every time.** "Premature optimization" makes code more complex without actually making it faster. Measure first, fix later.

## 1. Profile first — Debugger > Profiler / Monitors

The editor Profiler **does not record automatically** — you have to press **Start** before playing the slow scene you want to capture, then press Stop.
- Open the **Debugger** panel at the bottom of the screen → the **Profiler** tab
- key metrics: `FPS` (target 60), `Process Time` (ms in `_process`), `Physics Process Time` (ms in `_physics_process`), `Draw Calls`
- sort by **Self Time before Total Time** — Self = the time the function itself spends, not counting what it calls on (Total can fool you if it calls a slow library)
- click on the graph to pause at the frame that spiked, then zoom in to find the culprit function
- the **Monitors** tab shows trends in node count / objects / video memory over time

You can also measure manually in a hot path with `Time.get_ticks_usec()` — run 1,000+ iterations and take the average, don't measure a single run:

```gdscript
var start := Time.get_ticks_usec()
for i in 1000:
    _worker_function()
var elapsed_ms := (Time.get_ticks_usec() - start) / 1000.0
print("avg: ", elapsed_ms / 1000.0, " ms")
```

## 2. `_process` vs `_physics_process` discipline

Don't do heavy work **every frame**. `_process` runs at the framerate (possibly 144+ fps) — throttle work that doesn't need to run every frame.
- **rendering / animation / visual input** code goes in `_process`
- **physics / movement / collision** code goes in `_physics_process` (a fixed tick, 60 Hz by default) — don't put render code there or you get jitter when the render rate ≠ physics rate
- periodic work (find the nearest enemy, AI think) → use a **Timer** node or an accumulator instead of a loop every frame:

```gdscript
@onready var _ai_timer: Timer = $AITimer  # wait_time = 0.2, autostart

func _ready() -> void:
    _ai_timer.timeout.connect(_update_ai)  # Godot 4 signal Callable

func _update_ai() -> void:
    var target := _find_nearest_enemy()  # 5 times/sec is enough, no need for 60
```

- you can lower the physics tick rate if the game doesn't need to be real-time (Project Settings > Physics > Common > Physics Ticks per Second → 30/20 Hz) + enable **physics interpolation** to avoid jitter

## 3. Reduce node count / draw calls / disable what isn't seen

Lots of nodes (thousands–tens of thousands, depending on platform) = overhead in the SceneTree
- **removing a node from the tree is faster than hiding/pausing it** if you won't use it for a while
- reused things → reuse them with **Object Pooling** instead of freeing them
- temporarily disable things that aren't seen: `node.visible = false`, `node.process_mode = Node.PROCESS_MODE_DISABLED`
- reduce **draw calls**: batch sprites that use the same texture — pattern: 1 PNG sprite sheet → an `AtlasTexture` per frame → 1 `SpriteFrames` per character → 1 `AnimatedSprite2D` per instance, all sharing one texture = batched into a single draw call

## 4. Physics: keep collision layer/mask narrow

- set **collision_layer / collision_mask** as narrow as possible — things that don't need to collide shouldn't have overlapping layers/masks, which reduces pair-checking work
- use simple collision shapes (capsule/box) instead of the actual mesh
- reduce heavily-overlapping **Area2D/3D** — every overlap is a cost
- remove physics bodies from the tree when they go off-screen instead of leaving them lying around

## 5. 2D: MultiMeshInstance2D + atlas for lots of repeated objects

Drawing thousands of identical sprites (falling leaves, stars, particles, crowds) that **don't need a per-instance script** → use **`MultiMeshInstance2D`**, GPU-instanced = **1 draw call no matter how many instances**
- real numbers: 4,000 falling-leaf instances with MultiMesh is cheaper than a single `Sprite2D` / a star-generation case got ~**3x faster** when switching from separate Sprite2D nodes to MultiMeshInstance2D
- limitation: a MultiMesh uses **one texture** per instance set — different textures need a separate MultiMesh
- trade-off: you lose per-instance flexibility (no node tree/script per instance), suitable for visual-only things driven from a single point

```gdscript
@onready var mm: MultiMeshInstance2D = $MultiMeshInstance2D

func _ready() -> void:
    mm.multimesh.instance_count = 4000
    for i in 4000:
        var t := Transform2D(0.0, Vector2(randf() * 1920, randf() * 1080))
        mm.multimesh.set_instance_transform_2d(i, t)
```

## 6. 3D: LOD, occlusion culling, baked lighting (brief intro)

- **LOD** for distant meshes → use a coarse mesh (Godot 4 has auto LOD on import + manual visibility ranges)
- **Occlusion culling** — set up an `OccluderInstance3D` to cull objects that are blocked and not send them to draw
- **Baked lighting** (`LightmapGI`) instead of realtime lights in a static scene — avoids computing shadows every frame

## 7. Language: typed GDScript + avoid string lookups + cache get_node

- **typed GDScript is faster than untyped** — add types everywhere in hot paths (`var v: int`, `func f(x: float) -> Vector2:`) so the engine can skip dynamic dispatch
- **cache `get_node`** — don't call it every frame in `_process`, fetch it once with `@onready`:

```gdscript
@onready var sprite: Sprite2D = $Sprite2D   # cached once
# don't: get_node("Sprite2D").modulate = ... every frame in _process
```

- avoid **string lookups in hot paths** — `set("position", v)` / `call("method")` / `get_node(NodePath)` are more expensive than calling the property/method directly
- GDScript prioritizes ease-of-use over speed — for very heavy computation, move it to **C# / C++ GDExtension** or call the low-level **server API**

## 8. Low-level Server API (brief intro)

When you need the absolute maximum, bypass the entire SceneTree — talk to **`RenderingServer`** / **`PhysicsServer2D`/`3D`** directly (create canvas items / bodies without a Node), reducing node overhead but at the cost of much harder code. Use only for a bottleneck the profiler has clearly identified.

## Sources
- Godot docs — CPU optimization: https://github.com/godotengine/godot-docs/blob/master/tutorials/performance/cpu_optimization.rst
- GDQuest — Measuring code performance: https://www.gdquest.com/tutorial/godot/gdscript/optimization-measure/
- How to Profile GDScript Performance in Godot 4 (2026): https://dev.to/ziva/how-to-profile-gdscript-performance-in-godot-4-a-2026-guide-16jn
- I Love Sprites — Working With Sprites in Godot 4 (atlas/batching): https://ilovesprites.com/blog/godot-sprite-nuances-best-practices
- Godot docs — MultiMeshInstance2D: https://docs.godotengine.org/en/stable/classes/class_multimeshinstance2d.html

## See also
- **Object Pooling** — reusing instances instead of rapid instantiate/free is the main optimization for node count + stutter
- **Node and Scene Model** — the node count you can cut comes from understanding SceneTree overhead
- **2D Animation** — AnimatedSprite2D + AtlasTexture sharing one texture = batched draw calls
- **GDScript Essentials** — typed GDScript, which is faster, starts from this basic syntax
- **Common Pitfalls** — calling get_node/string lookups every frame is the pitfall this atom fixes
