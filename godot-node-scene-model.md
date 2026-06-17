# In Godot, everything is a Node — a Scene is a tree of nodes saved as a reusable component (.tscn) that you can instance and nest

The heart of Godot's architecture is that **everything is a Node** and **a Scene is a tree of nodes** saved as a `.tscn` file that you can reuse / instance / nest. There's no "GameObject + Component" concept like in Unity — Godot uses the node tree directly, where child nodes act like components (composition over inheritance).

## Node tree, SceneTree, root viewport

- Every active node in the game hangs on the **`SceneTree`** (accessed with `get_tree()`)
- At the very top of the tree is the **root `Viewport`** (accessed with `get_tree().root`, which is a `Window`)
- The currently running scene is `get_tree().current_scene`
- Each node has one parent (except the root) and can have many children — forming a tree

```gdscript
# Access the tree and the root
print(get_tree())                 # SceneTree
print(get_tree().root)            # Window (root viewport)
print(get_tree().current_scene)   # the main scene currently playing
```

## Scene = reusable prefab — instantiate with preload + instantiate + add_child

A Scene (.tscn) is a "prefab" / reusable component. Write the enemy scene once, then spawn as many as you want. The standard steps:

1. `preload()` the `PackedScene` (compile time — recommended) or `load()` (runtime)
2. `.instantiate()` to get a new node instance
3. `add_child()` to hang it into the tree (before add_child the node is not yet "in the game", and `_ready()` hasn't been called)

```gdscript
# preload at compile time — a class-level variable
const EnemyScene: PackedScene = preload("res://enemies/enemy.tscn")

func spawn_enemy(pos: Vector2) -> void:
    var enemy := EnemyScene.instantiate()   # create the instance
    enemy.global_position = pos             # you can set this "before" add_child
    add_child(enemy)                        # hang into the tree → the enemy's _ready() fires here
```

> Note: if you set a property before `add_child()`, it's set before the child's `_ready()` is called — watch the ordering if the child's `_ready()` overwrites the value.

## Node lifecycle callbacks — when they fire and how they differ

Godot calls these virtual methods automatically across a node's life cycle:

| callback | called when |
|---|---|
| `_init()` | the node is created in memory (not yet in the tree; children/`@onready` not ready yet) |
| `_enter_tree()` | the node enters the tree (parent is set, but children may not be fully ready) — called top-down |
| `_ready()` | the node and all its children are ready, entering the tree for the first time — called bottom-up (children before parent) |
| `_process(delta)` | every rendered frame (variable frame rate) |
| `_physics_process(delta)` | every physics tick (fixed timestep, default 60Hz) |
| `_exit_tree()` | the node leaves the tree (remove_child / queue_free / scene change) |

```gdscript
extends Node2D

func _init() -> void:
    print("1. _init — can't access $Child / @onready yet")

func _enter_tree() -> void:
    print("2. _enter_tree — has a parent now")

func _ready() -> void:
    print("3. _ready — all children ready, do initial setup here")

func _exit_tree() -> void:
    print("4. _exit_tree — about to leave the tree, clean up here")
```

The ordering matters: a child's `_ready()` is **called before the parent's** (bottom-up), so inside the parent's `_ready()` you can be certain every child is already ready — perfect for setup that references children.

## `_process` vs `_physics_process` — keep them distinct

- **`_process(delta)`** — fires every rendered frame, `delta` is variable (a fast machine fires it more often, a slow one less). Use for visuals / UI / logic unrelated to physics.
- **`_physics_process(delta)`** — fires every fixed physics tick, `delta` is constant. Use for **movement, collisions, `move_and_slide()`, anything that touches a physics body** so behavior is identical on every machine regardless of frame rate.

```gdscript
extends CharacterBody2D

@export var speed: float = 300.0

# movement → always physics_process
func _physics_process(delta: float) -> void:
    var dir := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
    velocity = dir * speed
    move_and_slide()   # Godot 4: takes no argument, reads the velocity property itself

# visual logic unrelated to physics → process
func _process(delta: float) -> void:
    $Label.text = "HP: %d" % hp
```

## Accessing child nodes: get_node / `$` / `%`

- `$Path` — shorthand for `get_node("Path")`, uses a path relative to the current node, e.g. `$Sprite2D`, `$"UI/HealthBar"`
- `get_node_or_null("Path")` — returns `null` instead of erroring if not found
- `%UniqueName` — a scene-unique node (tick "Access as Unique Name" in the editor) referenced without binding to the full path, great when you move nodes around in the tree

```gdscript
@onready var sprite: Sprite2D = $Sprite2D            # relative path
@onready var bar: ProgressBar = %HealthBar           # unique name, path-independent
@onready var maybe := get_node_or_null("Optional")   # null-safe
```

## Composition over inheritance — the core philosophy

Godot encourages you to "compose" behavior from child nodes rather than building deep class hierarchies. Instead of `class FlyingShootingEnemy extends Enemy`, build an enemy scene that hangs sub-nodes like `HealthComponent`, `HurtboxComponent`, `StateMachine`, then reuse those components across many scenes — change behavior by swapping/adding children, not by editing a class hierarchy.

```gdscript
# HealthComponent.gd — a reusable child node you can attach to any entity
extends Node
class_name HealthComponent

signal died
@export var max_hp: int = 100
var hp: int

func _ready() -> void:
    hp = max_hp

func take_damage(amount: int) -> void:
    hp = max(0, hp - amount)
    if hp == 0:
        died.emit()
```

## See also
- **Signals** — how nodes communicate on the tree (call down / signal up), the natural follow-up to the node tree here
- **GDScript essentials** — `@onready`, `@export`, preload/load, typed vars used in every example here; details there
- **Autoload singleton** — nodes that live outside the normal scene tree (global), accessible everywhere; follow this when you want to share state across scenes
- **Groups & scene tree** — group nodes and command the whole group at once through the SceneTree; follow this when you want to find many nodes simultaneously
- **State machine** — a StateMachine is a child node, following the composition principle here; follow this when building character behavior
- **Foundation** — the hub gathering all Godot atoms; start here if you're lost
