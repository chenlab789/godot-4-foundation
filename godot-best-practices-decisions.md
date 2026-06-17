# Godot 4.x design decisions — signal vs autoload, @export vs get_node, composition vs inheritance, Resource vs JSON, scene vs script (decision tables)

A set of decisions you hit over and over when designing a Godot 4.x game — "which should I choose, and when". Collected from the official best practices + GDQuest + the community. The umbrella rule: **start with the lowest-coupling/most-local option first**, then move toward global only when truly necessary.

## 1. communication: signal vs direct call vs event bus

| Situation | Choose | Reason |
|---|---|---|
| Parent wants to make a child do something | **direct call** `child.do_thing()` | the parent already owns the child (call down) |
| Child wants to tell the parent something happened | **signal** `done.emit()` | decoupled, the child doesn't need to know the parent (signal up) |
| 2 nodes near each other in the tree | **direct signal connect** | simplest, easy to trace, via inspector or code |
| Nodes very far apart / spawned at runtime / UI and gameplay | **autoload event bus** | direct connect is hard, but you trade it for harder tracing |

```gdscript
# event_bus.gd (an autoload named Events) — only signals, no state
extends Node
signal enemy_died(position: Vector2, points: int)
signal player_took_damage(amount: int)
```
```gdscript
# any enemy can emit       →  Events.enemy_died.emit(global_position, 10)
# any HUD can listen        →  Events.enemy_died.connect(_on_enemy_died)
```
Downside of an event bus: unrelated signals all pile up in one file, and you have to grep the whole codebase to see who connects/emits. Use it as a **fallback**, not a default — try direct signals / groups first.

## 2. referencing a node/dependency: @export vs get_node vs autoload

| You want | Choose | Code |
|---|---|---|
| Reference a dependency outside the scene | **`@export var`** (DI) | `@export var target: Node2D`, pick it in the inspector |
| Reference your own child | **`@onready var` + `$`** | `@onready var sprite = $Sprite2D` |
| Reference a node in the same scene that might move | **Scene Unique `%`** | `@onready var hp = %HealthBar` |
| Something truly global that persists across scenes | **autoload** | `SaveManager.save()` |
| A path up to a parent `../..` | **don't** | fragile, the scene breaks when copied elsewhere |

Order of safety: `signal` > `@export` injection > `@onready $child` > `%unique` > `is_in_group()` > `get_node("../..")` (never). `@export` is faster than `get_node` because it doesn't traverse the tree at runtime. Assert that it was provided:
```gdscript
@export var spawner: Node
func _ready() -> void:
    assert(spawner, "spawner must be set first")
```

## 3. composition (sub-nodes/components) vs inheritance (extends)

| You want | Choose | Example |
|---|---|---|
| Reuse behavior across unrelated objects | **composition** | `HealthComponent`, `HitboxComponent` attachable to any node |
| A genuine "is-a" + a shared node layout | **scene inheritance / extends** | `enemy_goblin` inherits `enemy_base` |
| To add/remove behavior at runtime | **composition** | add/remove a component node |

```gdscript
# composition: the Player "has" these things, it isn't "them"
extends CharacterBody2D
@onready var health: HealthComponent = $HealthComponent
@onready var hitbox: HitboxComponent = $HitboxComponent
```
default = composition. Use inheritance when "is-a" is clear + one level deep. Avoid deep class trees (`A extends B extends C`) — editing the base affects everything.

## 4. storing data: custom Resource (.tres) vs JSON vs hardcode

| Data | Choose | Reason |
|---|---|---|
| Game config / character stats / item definitions (data-driven) | **custom Resource `.tres`** | type-safe, editable in the inspector, auto-serialized, nestable — "the Godot way" |
| Talking to a web API / a tool outside Godot / mods that people edit as text | **JSON** | readable, cross-tool, but you handle Godot types (Vector2 etc.) entirely yourself |
| A value that never changes / exists in one place | **hardcode / `const`** | no need to over-engineer |

```gdscript
# enemy_data.gd — a custom Resource for data-driven design
class_name EnemyData
extends Resource

@export var display_name: String
@export var max_health: int = 50
@export var move_speed: float = 120.0
@export var sprite: Texture2D
```
```gdscript
# load and use it — change the enemy by just swapping the .tres file, no code changes
@export var data: EnemyData
func _ready() -> void:
    $Sprite2D.texture = data.sprite
```
`.tres` (text) > `.res` (binary) during dev so Git can diff it. Convert to `.res` at release if you want faster loading/smaller files.

## 5. making a Scene (.tscn) vs just a Script (.gd)

| Condition | Choose |
|---|---|
| Needs to be reused + instantiated many times (enemy, bullet, item) | **Scene** |
| Has a node layout (Sprite + Collision + children) | **Scene** |
| Pure logic, no nodes, a single class (component, util, autoload) | **Script** only |
| Just 1-2 empty nodes with no logic | **don't make a scene** — inline it in the parent |

The cutoff: a scene is worth it when it can be reused or has controller logic as its core. A trivial scene used once that doesn't persist → inline it and drop it, reducing file noise.

## 6. the umbrella rule "call down, signal up" + don't let a child know its parent

- **parent → child**: can call methods directly (`child.start()`).
- **child → parent**: through a **signal only** (`finished.emit()`). The child just announces, it doesn't command.
- a scene should have **no dependencies outside itself** → you can copy it into another project immediately.
- a child must not `get_parent().xxx` or `get_node("../..")` — if it needs something from the parent, the parent should **inject** it via `@export` / a setter / a signal callback.

```gdscript
# door.gd — ✅ the door doesn't know anyone, it just announces it opened
extends Area2D
signal opened
func open() -> void:
    opened.emit()        # the parent (level) handles the rest

# ❌ wrong: the door commands the level directly — tight coupling, breaks when moved
# get_node("../../Level").on_door_open()
```

## Sources
- https://docs.godotengine.org/en/stable/tutorials/best_practices/scene_organization.html
- https://docs.godotengine.org/en/stable/tutorials/best_practices/godot_interfaces.html
- https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html
- https://www.gdquest.com/tutorial/godot/design-patterns/event-bus-singleton/
- https://github.com/abmarnie/godot-architecture-organization-advice
- https://www.gdquest.com/library/save_game_godot4/
- https://simondalvai.org/blog/godot-custom-resources/

## See also
- **Project Architecture** — a sibling atom that lays out the project at a high level; this atom drills into "choose what, when"
- **Signals** — the signal mechanism used in the communication decisions 1+6
- **Custom Resource** — details on `.tres`, which decision 4 recommends as the default for data
- **Autoload Singleton** — the event bus / globals discussed in decisions 1+2
- **Save and Load** — Resource vs JSON from the save/load angle, building on decision 4
- **Groups and the Scene Tree** — groups as another decoupling option besides signals
- **Node and Scene Model** — the scene-vs-script fundamentals decision 5 decides on
- **Common Pitfalls** — `get_node("../..")` + unnecessary autoload are the pitfalls these decisions guard against
- **Godot Foundation** — the hub for all things Godot
