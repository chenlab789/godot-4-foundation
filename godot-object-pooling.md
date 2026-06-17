# Object pooling in Godot 4.x — reuse instances instead of rapid instantiate/queue_free to avoid stutter

# Godot 4.x Object Pooling

**Core claim: for things that are born/die frequently (bullets, enemies, particles), don't `instantiate()` + `queue_free()` rapidly — prepare instances ahead of time and reuse them.** Allocating/freeing memory frequently causes frame drops / stutter.

## The problem: frequent instantiate + queue_free = stutter

A machine gun firing 20 rounds/sec, each round doing `instantiate()` when fired + `queue_free()` when it leaves the screen/hits something = creating a new object + allocating memory + freeing it constantly. Even though the cost per object is small, doing it hundreds of times/sec loads the CPU heavily → **frame rate drops in bursts (stutter)**, especially in bullet hell / spawners.

## The core pool pattern (4 phases)

1. **Pre-populate** — create instances ahead of time at startup, store them in an array
2. **Acquire** — pull an inactive one from the pool to use (activate it)
3. **Use** — that one works normally
4. **Release** — return it to the pool: disable + reset its state for reuse (don't free it)

Returning to the pool means **`visible = false` + `process_mode = PROCESS_MODE_DISABLED`**, not `queue_free()`. You **must reset every instance's state before reuse** (position, velocity, modulate, scale, custom variables) or the old instance carries its old state along.

## ObjectPool — full code (autoload singleton)

Make it an **Autoload Singleton** named `Pool` (Project Settings > Autoload):

```gdscript
# pool.gd — Autoload singleton named "Pool"
extends Node

# map: scene_path -> array of free instances
var _pools: Dictionary = {}
var _scenes: Dictionary = {}  # scene_path -> PackedScene

func register(scene: PackedScene, prefill: int = 32) -> void:
    var path := scene.resource_path
    _scenes[path] = scene
    _pools[path] = []
    for i in prefill:
        var obj := scene.instantiate()
        add_child(obj)
        _deactivate(obj)
        _pools[path].append(obj)

func acquire(scene: PackedScene) -> Node:
    var path := scene.resource_path
    var pool: Array = _pools.get(path, [])
    var obj: Node
    if pool.is_empty():
        # pool empty → grow it (avoid null), but you should set prefill high enough
        obj = _scenes[path].instantiate()
        add_child(obj)
    else:
        obj = pool.pop_back()
    _activate(obj)
    return obj

func release(obj: Node, scene: PackedScene) -> void:
    _deactivate(obj)
    _pools[scene.resource_path].append(obj)

func _activate(obj: Node) -> void:
    obj.visible = true
    obj.process_mode = Node.PROCESS_MODE_INHERIT
    if obj.has_method("reset"):
        obj.reset()

func _deactivate(obj: Node) -> void:
    obj.visible = false
    obj.process_mode = Node.PROCESS_MODE_DISABLED
    # collision shape: disable it deferred to avoid breaking physics
    for c in obj.get_children():
        if c is CollisionShape2D or c is CollisionShape3D:
            c.set_deferred("disabled", true)
```

## Example with a bullet

```gdscript
# bullet.gd
extends Area2D

const SPEED := 800.0
var _dir := Vector2.RIGHT
@onready var _shape: CollisionShape2D = $CollisionShape2D

func spawn(pos: Vector2, dir: Vector2) -> void:
    global_position = pos
    _dir = dir.normalized()
    _shape.set_deferred("disabled", false)

# called on acquire — discard old state
func reset() -> void:
    _dir = Vector2.RIGHT
    rotation = 0.0
    modulate = Color.WHITE

func _physics_process(delta: float) -> void:
    global_position += _dir * SPEED * delta
    # off-screen → return to the pool, not queue_free
    if not get_viewport_rect().has_point(global_position):
        Pool.release(self, preload("res://bullet.tscn"))
```

The gun side — fire with `acquire` + `spawn`:

```gdscript
# gun.gd
const BULLET := preload("res://bullet.tscn")

func _ready() -> void:
    Pool.register(BULLET, 64)  # prepare 64 bullets ahead of time

func fire(muzzle_pos: Vector2, aim: Vector2) -> void:
    var b := Pool.acquire(BULLET)   # no new instantiate
    b.spawn(muzzle_pos, aim)
```

> Caution: with `Area2D`/physics, you must disable/enable the collision shape with `set_deferred("disabled", ...)` or the physics state won't be stable. If you release during a physics callback, you can use `call_deferred("release", ...)`.

## The pool size has to be big enough

The array has to be large enough for old instances to have time to "disappear" (be released) before they need to be reused — a machine gun at 20/sec × a 1.5 sec bullet lifetime ≈ needs ~32+ bullets in the pool. Set `prefill` with some headroom; if you acquire while the pool is empty often = it's set too low.

## When you **don't** need to pool

Things that spawn every few frames / occasionally (a single boss, an item drop once in a while, a UI popup) — **pooling isn't worth it**, the code gets more complex without getting faster, which is premature optimization. **Always confirm with the profiler first** that `instantiate()`/`queue_free()` is actually the bottleneck (see Performance Optimization), then pool.

## Compared to plain queue_free()

| | plain `queue_free()` | Object pool |
|---|---|---|
| memory | alloc/free every time → stutter | alloc once at prefill |
| suitable frequency | occasional | very frequent (bullet hell, spawner) |
| code | simple | more complex, must reset state |
| state | always clean (a new object) | must reset yourself, or old state lingers |

In short: very frequent → pool. Infrequent → plain `queue_free()`, which is simpler and more correct.

## Sources
- UhiyamaLab — Complete Guide to Object Pooling in Godot: https://uhiyama-lab.com/en/notes/godot/godot-object-pooling-basics/
- GDQuest — Design patterns in Godot: https://www.gdquest.com/tutorial/godot/design-patterns/intro-to-design-patterns/
- Godot Forum — Performance drops instantiating thousands of objects: https://forum.godotengine.org/t/performance-drops-when-instantiating-thousands-of-objects/105227
- Godot Forum — Trouble firing bullets after object pooling (collision deferred): https://forum.godotengine.org/t/trouble-with-firing-bullets-after-implementing-object-pooling/90249

## See also
- **Performance Optimization** — pooling is one tool for fixing stutter/node count in the optimization toolkit; profile before pooling
- **Autoload Singleton** — a pool manager is well suited to being an autoload, accessible throughout the game
- **Node and Scene Model** — pooling reduces instantiate/free, thus reducing churn in the SceneTree
- **2D Movement** — bullets/enemies moving in `_physics_process` are the main use case for pooling
