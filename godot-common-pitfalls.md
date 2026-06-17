# Godot 4.x has recurring traps people hit often — null nodes, queue_free not deleting immediately, duplicate signal connections, integer division, Godot 3→4 breaking changes

A collection of recurring traps/bugs that the Godot community (r/godot, kidscancode, migration blogs) runs into often in **Godot 4.x**. Each one: symptom → cause → fix, with wrong/right code. The end is a list of Godot 3→4 breaking changes you'll hit when porting an old game.

## 1. Accessing a node before it's ready → null (`@onready` vs `_init`)

**Symptom:** `Cannot call method ... on a null value` at game start
**Cause:** node variables used in `_init()` or the class body **don't have children in the scene tree yet** — child nodes are only ready in `_ready()`

```gdscript
# wrong — _init() has no children yet, $Sprite2D = null
func _init():
    $Sprite2D.visible = false   # crash

# right — @onready resolves at _ready
@onready var sprite: Sprite2D = $Sprite2D
func _ready():
    sprite.visible = false
```

The real order: `_init` → children enter the tree → `_enter_tree` → `@onready` assigns → `_ready`.

## 2. `queue_free()` doesn't delete immediately (waits until end of frame)

**Symptom:** you free a node but can still access it / call a dead node's method → error, or a signal fires into an already-dead node
**Cause:** `queue_free()` only "queues a deletion" for the end of the frame, it doesn't delete immediately (unlike `free()`)

```gdscript
enemy.queue_free()
# still valid on this line!
if is_instance_valid(enemy) and not enemy.is_queued_for_deletion():
    enemy.take_damage(10)   # avoid hitting a corpse
```

Check `is_instance_valid()` + `is_queued_for_deletion()` before touching a node that may have been freed. If you want it gone right now, use `free()` (careful — it can crash if there are still dangling references).

## 3. Connecting a signal twice → callback fires multiple times

**Symptom:** a function gets called 2-3 times per single event
**Cause:** `connect()` called on the same thing multiple times (e.g. in a loop / re-entering a scene) stacks duplicate connections

```gdscript
# prevent duplicates
if not button.pressed.is_connected(_on_pressed):
    button.pressed.connect(_on_pressed)

# or ONESHOT if you only want it once
button.pressed.connect(_on_pressed, CONNECT_ONE_SHOT)
```

## 4. Changing scenes loses your state

**Symptom:** after `change_scene_to_file()` your money/HP/inventory reset
**Cause:** the old scene's whole tree gets freed, and its variables go with it
**Fix:** keep state that must persist across scenes in an **autoload singleton** (`GameState`), not in a scene's nodes → see Autoload Singleton

## 5. Integer division silently truncates + float comparison

```gdscript
var x = 5 / 2        # = 2, not 2.5 (int/int = int)
var y = 5.0 / 2      # = 2.5, you need at least one .0

# float == goes wrong due to precision
if speed == 0.0:                  # risky, can miss
if is_zero_approx(speed):         # right
if is_equal_approx(a, b):         # compare two floats
```

Also: assigning a float into a variable declared `int` will **truncate silently with no warning** — watch your types.

## 6. random no longer needs `randomize()` + use the new functions

Godot 4 seeds the RNG automatically at startup — **you don't need to call `randomize()`**. Use `seed(n)` when you want reproducible results. `rand_range()` → `randf_range()` / `randi_range()`.

## 7. Confusing collision layer vs mask

**Symptom:** things collide sometimes but not others / an area doesn't detect
**Rule:** **layer** = "which layer I'm on" · **mask** = "which layers I scan for". A sees B only if **A's mask covers B's layer**. Setting the layer alone isn't enough — you must also set the mask on the side that wants to detect.

## 8. A heavy `_process` / not using `delta` → framerate-dependent

**Symptom:** a character moves faster/slower on machines with different FPS
**Cause:** adding values directly without multiplying by `delta`

```gdscript
func _process(delta):
    position.x += 100 * delta   # right: a constant 100 px/second at any FPS
    # position.x += 100         # wrong: 100 px/frame → tied to framerate
```

Don't cram heavy work / long loops into `_process` every frame — use a `Timer`/signal instead. Physics work goes in `_physics_process` (fixed step).

## 9. Resources are shared by reference (you must `duplicate()`)

**Symptom:** editing one instance's stats bleeds into every other instance using the same resource
**Cause:** instances of the same scene/resource **reference one shared Resource object**, not a copy

```gdscript
var my_stats = stat_resource.duplicate()   # get your own copy
```

See Custom Resources.

## 10. base functions aren't called automatically when you inherit

When you `extends` and override `_ready()`/`_process()`, Godot 4 **does not call** the parent's version for you — you must `super()` it yourself:

```gdscript
func _ready():
    super._ready()   # call the parent's first
    ...
```

---

## Godot 3 → 4 breaking changes you hit often when porting

| Godot 3 | Godot 4 |
|---|---|
| `export var hp = 10` | `@export var hp := 10` |
| `onready var s = $Sprite` | `@onready var s = $Sprite` |
| `tool` | `@tool` |
| `yield(timer, "timeout")` | `await timer.timeout` |
| `scene.instance()` | `scene.instantiate()` |
| `KinematicBody2D` | `CharacterBody2D` |
| `Spatial` | `Node3D` |
| `translation` / `global_translation` | `position` / `global_position` (3D now matches 2D) |
| `connect("pressed", self, "_on_x")` | `button.pressed.connect(_on_x)` |
| `emit_signal("hit")` | `hit.emit()` |
| `rand_range(a, b)` | `randf_range(a, b)` |
| `File.new()` + `file.open(...)` | `FileAccess.open(path, FileAccess.READ)` |

**`move_and_slide()` changed a lot:** Godot 4 no longer takes parameters — use the built-in `velocity` property:

```gdscript
# Godot 4 — CharacterBody2D
func _physics_process(delta):
    velocity.y += gravity * delta
    velocity.x = direction * SPEED
    move_and_slide()              # no longer pass velocity in
```

**Raycasting from code** uses a parameter object instead of an arg list:

```gdscript
var space = get_world_2d().direct_space_state
var query = PhysicsRayQueryParameters2D.create(from, to)
var hit = space.intersect_ray(query)
```

Others: GPUParticles use min/max instead of single values (`initial_velocity` → `initial_velocity_min`/`_max`), AnimatedSprite dropped the `playing` property in favor of `play()`/`stop()`, RPC became the `@rpc(...)` annotation, and Tween became a new object (`create_tween()`).

## Sources
- https://kidscancode.org/godot_recipes/4.x/basics/migrating/index.html
- https://wrhol.com/blog/posts/godot-migration/
- https://gist.github.com/WolfgangSenff/168cb0cbd486c8c9cd507f232165b976
- https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html
- https://ludonauta.itch.io/platformer-essentials/devlog/1137232/5-common-mistakes-in-godot-4-platformer-games

## See also
- **Autoload Singleton** — pitfall 4 (state lost across scenes) is fixed with an autoload
- **Signals** — duplicate signal connections / the new Godot 4 syntax (.sig.connect)
- **2D Movement** — move_and_slide() + delta + CharacterBody2D that changed in Godot 4
- **Custom Resources** — resources shared by reference must be duplicate()'d
- **Node & Scene Model** — the _init/_ready/@onready order that leaves a node null
- **GDScript Essentials** — integer division, float compare, silent type truncation
- **Best Practices & Decisions** — avoiding these traps from the design stage
