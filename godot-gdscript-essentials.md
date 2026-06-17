# GDScript essentials — typed vars + @export + @onready + preload/load + match/enum + Callable are the idioms you'll use in every Godot 4 script

A collection of GDScript idioms used frequently in every Godot 4.x script, along with the gotchas people trip over constantly. Focused on 4.x syntax (the `@` in front of annotations, Callable style).

## Typed GDScript — always add types

Adding types to vars / parameters / return values helps with **performance** (Godot generates faster bytecode), **autocomplete**, and **catching errors at compile time** instead of at runtime:

```gdscript
var hp: int = 100
var speed: float = 300.0
var player_name: String = "Chen"
var target: Node2D = null

# := is type inference — Godot guesses the type from the right-hand value (still typed)
var direction := Vector2.ZERO     # inferred as Vector2
var count := 0                    # inferred as int

# parameter + return type
func take_damage(amount: int) -> void:
    hp -= amount

func get_distance_to(other: Node2D) -> float:
    return global_position.distance_to(other.global_position)
```

## `@export` — expose for tweaking in the Inspector without editing code

`@export` makes a variable tweakable in the editor's Inspector, per instance — no hardcoding needed:

```gdscript
@export var speed: float = 300.0
@export var max_hp: int = 100
@export var enemy_name: String = "Slime"

# a range slider in the inspector (min, max, step)
@export_range(0.0, 1.0, 0.05) var volume: float = 0.8

# pick a scene/resource from the inspector
@export var bullet_scene: PackedScene
@export var icon: Texture2D

# drag a node in via the inspector
@export var target_path: NodePath
@export var target_node: Node2D

# group things in the inspector to keep it tidy
@export_group("Combat")
@export var damage: int = 10
@export var attack_cooldown: float = 0.5
```

## `@onready` — assigned at _ready, not _init

`@onready var x = $Node` makes the value get assigned during `_ready()` instead of `_init()`. It's needed because at `_init()` time the child nodes (`$Sprite2D`) are **not yet in the tree** and the get would return null:

```gdscript
@onready var sprite: Sprite2D = $Sprite2D
@onready var anim: AnimationPlayer = $AnimationPlayer
@onready var health_bar: ProgressBar = %HealthBar   # unique name
@onready var label := $UI/Label as Label
```

> Ordering gotcha: `@onready` variables are initialized **in the order they're written, before the body of `_ready()`**. If `@onready var a` needs the value from `@onready var b`, write `b` **above** `a`.

## `preload` (compile time) vs `load` (runtime)

```gdscript
# preload: resolved at compile time, recommended when the path is fixed — faster, errors sooner
const BulletScene: PackedScene = preload("res://bullet.tscn")

# load: resolved at runtime, use when the path is computed/varies during play
func load_level(n: int) -> void:
    var scene := load("res://levels/level_%d.tscn" % n) as PackedScene
    get_tree().change_scene_to_packed(scene)
```

## Callable / lambda — first-class functions

Functions are values you can pass around (into `.connect()`, `Tween`, `call_deferred`):

```gdscript
# a reference to a method = a Callable
var cb := _on_done
cb.call()

# inline lambda
var add := func(a: int, b: int) -> int: return a + b
print(add.call(3, 4))   # 7

# used with a tween (Godot 4: create_tween() — not a node)
var tween := create_tween()
tween.tween_property(sprite, "modulate:a", 0.0, 0.5)   # fade out over 0.5s
tween.tween_callback(queue_free)                       # pass a Callable directly

# sort/filter with a lambda
enemies.sort_custom(func(a, b): return a.hp < b.hp)
```

## enum / const / match

`match` is a more powerful switch (supports patterns, arrays, the `_` wildcard):

```gdscript
enum State { IDLE, RUN, JUMP, ATTACK, DEAD }
const MAX_SPEED := 600.0
const GRAVITY := 980.0

var state: State = State.IDLE

func update_state() -> void:
    match state:
        State.IDLE:
            play("idle")
        State.RUN:
            play("run")
        State.ATTACK, State.JUMP:     # multiple values on one line
            play("busy")
        _:                             # default / wildcard
            push_warning("unknown state")

# match with a pattern
match [type, amount]:
    ["heal", var n]:        # bind n from the second element
        hp += n
    ["coin", _]:
        coins += 1
```

## Typed Array / Dictionary + loops

```gdscript
# typed array (Godot 4) — can only hold the specified type
var enemies: Array[Node2D] = []
var scores: Array[int] = [10, 20, 30]
var inventory: Dictionary = {"potion": 3, "key": 1}

# for + range
for i in range(5):          # 0..4
    print(i)
for i in range(2, 10, 2):   # 2,4,6,8
    print(i)

# iterate values in an array / dict
for e in enemies:
    e.take_damage(10)
for item_name in inventory:
    print(item_name, " x", inventory[item_name])
```

## Common gotchas

```gdscript
# 1. integer division truncates — cast to float first
var ratio := 3 / 2            # = 1 (int!)
var ratio2 := 3.0 / 2.0      # = 1.5

# 2. null-check before using a node that might not exist
if target and is_instance_valid(target):
    target.take_damage(5)

# 3. queue_free() doesn't delete immediately — deletes at the end of the frame (safe with physics)
enemy.queue_free()
# enemy is still valid until the end of this frame → don't use values from it after this

# 4. comparing a node that may already be freed
if is_instance_valid(boss):
    boss.do_thing()
```

## See also
- **Node & Scene model** — `@onready` / lifecycle tied to the node tree + `_ready()` explained there; read them together
- **Signals** — `.connect()` takes the Callable explained in the lambda section here; follow it for the full signal story
- **Custom resource** — `@export` a custom `Resource` for data-driven config; follow this when you want to store data separately from nodes
- **State machine** — `enum` + `match` are the basis of a simple FSM; follow this to see them used for real
- **Foundation** — the hub gathering all Godot atoms
