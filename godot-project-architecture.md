# A Godot 4.x project organizes scenes/scripts/assets scene-based and wires dependencies through @export/signals, not get_node("../..")

How to lay out a Godot 4.x project as recommended by the core team + community (GDQuest, abmarnie). The big principle: Godot is **scene-based** and uses the filesystem directly — there is no asset database — so the folder structure *is* the truth, not hidden metadata. Each scene should be **loosely coupled** (it doesn't know about the outside world) and you assemble them through composition.

## Folder / file organization

The idea: **keep assets as close as possible to the scene that uses them** (group by feature, not rigidly by type). As the project grows, this is easier to maintain than dumping all sprites into a single folder.

```
res://
├─ addons/            # all third-party / editor plugins (with their licenses)
├─ src/               # source code (if you want to separate code from assets — abmarnie recommends this)
├─ assets/
│  ├─ player/
│  │  ├─ player.tscn
│  │  ├─ player.gd
│  │  └─ player.png      # scene-specific assets live with the scene
│  └─ enemy/
│     └─ enemy_goblin.tscn   # prefix by group for easy searching
├─ shaders/           # resources shared across the whole game → grouped by data type
└─ levels/
   └─ level_01.tscn   # a level assembles sub-scenes together
```

Naming rules (important — they prevent bugs at export time):
- **Files/folders = `snake_case`** always (`player_controller.gd`, `enemy_goblin.tscn`). Reason: the Godot PCK virtual filesystem is **case-sensitive** but Windows/macOS are not → if you mix case and export from Windows to run on Linux, it breaks. The exception is `.cs` (C#), which uses `PascalCase`.
- **Nodes in a scene + `class_name` = `PascalCase`** (`extends CharacterBody2D`, `class_name PlayerController`) to match the built-in node casing.
- prefix resources with the scene name for fast searching (`balls_fish.tscn`, `balls_fish.gltf`).
- put everything third-party in `addons/` even if it isn't an editor plugin — you instantly know which things aren't yours.
- drop a (blank) `.gdignore` file in folders you don't want Godot to import → speeds up imports + hides them from the FileSystem dock.
- format: use `.tres` (text) not `.res` (binary) so Git can diff/merge it.
- **always move/rename files through the Godot editor**, not in Explorer — otherwise the `.import` cache + references break silently.

## Scene organization — when to split out a sub-scene

The standard scene-tree structure: one **Main scene** as the single entry point, then split into subsystems.

```
Main (Node)
├─ World        # gameplay / level
└─ GUI          # UI layer
```

Split into a new sub-scene when:
- it needs to be **reused** in many places (enemy, bullet, item) → make it a `.tscn` and `instantiate()` it.
- it has **enough controller logic** (the script is the core). Don't make a scene that's just 1-2 empty nodes with no logic — inline it instead.
- ownership criterion: ask **"if I delete the parent, should the child disappear with it?"** If it shouldn't → it isn't truly a child, it should be a sibling in a separate scene.

Each scene has **a single controller script on the root node** that can only reference its own children/descendants — it doesn't reach outside the scene. This is what makes a scene "self-contained" → you can copy it into another project.

## "The Godot way": composition over inheritance

Nodes are **building blocks** — composing behavior by snapping nodes together (composition) is better than building deep class trees with `extends`. For example, to give a character health → attach a `HealthComponent` (a node) instead of `extends Entity extends DamageableEntity`.

```gdscript
# health_component.gd — a component you can attach to any node
class_name HealthComponent
extends Node

signal died
@export var max_health: int = 100
var health: int

func _ready() -> void:
    health = max_health

func take_damage(amount: int) -> void:
    health -= amount
    if health <= 0:
        died.emit()
```

```gdscript
# player.gd — Player doesn't extend anything special, it just "has" a HealthComponent as a child
extends CharacterBody2D

@onready var health: HealthComponent = $HealthComponent

func _ready() -> void:
    health.died.connect(_on_died)

func _on_died() -> void:
    queue_free()
```

Inheritance is still fine when something genuinely "is-a" (e.g. a base scene for enemies), but use it sparingly, one level deep.

## Dependency: who knows whom — "call down, signal up"

Godot's golden rule:
- **a parent can call a child's method directly** (call down) — the parent already owns the child.
- **a child must not pull in or know about its parent directly** — the child tells the parent through a **signal** (signal up). The child just "announces what happened", it doesn't command anyone.

Don't do this — `get_node("../../GameManager")` is extremely fragile: move a node and the path breaks, and you can't copy the scene into another project.

The right way: inject the dependency (dependency injection):
```gdscript
# bullet.gd — the bullet doesn't know who fired it; the parent sets that
extends Area2D

@export var speed: float = 600.0
@export var target_group: String = "enemies"   # injected via inspector / parent

signal hit_something(body)                        # signal up — notify the parent

func _on_body_entered(body: Node) -> void:
    if body.is_in_group(target_group):
        hit_something.emit(body)
        queue_free()
```

Order of node-referencing approaches, from safe → dangerous:
1. **`signal` + `.connect()`** — safest, used to "react to" events (child→parent).
2. **`@export var target: Node`** — pick it in the inspector, fastest, doesn't traverse the tree.
3. **`@onready var x = $Child`** — cache your own child at ready (`$Child` = `get_node("Child")`).
4. Scene Unique Node `%Name` — referenceable even if you move the node within the same scene.
5. `is_in_group()` — use a group as an interface instead of referencing by name.
6. `get_node("../..")` — **avoid**.

Confirm the dependency was actually provided with an assert in `_ready`:
```gdscript
@export var target: Node
func _ready() -> void:
    assert(target != null, "target must be set in the inspector")
```

## autoload vs scene-local

- **autoload (singleton)** = things that must persist across scenes: game state, save system, audio bus, **event bus**, settings. Register them in Project Settings → Globals → Autoload and call them by name directly (`SaveManager.save()`). Limit yourself to ~5-10; don't have too many or they become a God object + tight coupling.
- **Don't store scene-specific state in an autoload** (e.g. the number of enemies in the current level) — an autoload lives a long time, so the state leaks/lingers. Keep that kind of thing in scene-local nodes.
- Don't `free()`/`queue_free()` an autoload at runtime → engine crash.
- Always prefer scene-local first: the node tree + signals + groups solve decoupling without relying on globals. Autoload is a **last resort**, for when "passing a reference / connecting a signal directly is genuinely too hard".

## scene inheritance

A base scene that you then inherit (right-click scene → New Inherited Scene): use it when several variants share a node layout, e.g. `enemy_base.tscn` (Sprite + Collision + HealthComponent), then `enemy_goblin.tscn`, `enemy_orc.tscn` inherit it and only change differing values. Warning: use it sparingly, **one level is enough** — go several levels deep and editing the base affects all descendants and is hard to debug. It works best when inheriting from an imported 3D file (`.gltf`).

## Sources
- https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html
- https://docs.godotengine.org/en/stable/tutorials/best_practices/scene_organization.html
- https://docs.godotengine.org/en/stable/tutorials/best_practices/godot_interfaces.html
- https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html
- https://github.com/abmarnie/godot-architecture-organization-advice
- https://www.gdquest.com/tutorial/godot/design-patterns/event-bus-singleton/

## See also
- **Godot Foundation** — the hub gathering all Godot knowledge; this atom is the big-picture architecture of a whole project
- **Node and Scene Model** — nodes/scenes are the building blocks this architecture assembles
- **Best Practices and Decisions** — a sibling atom, a decision table for "when to choose what", going deeper than this overview
- **Signals** — the signal-up mechanism used to let a child notify its parent without coupling
- **Autoload Singleton** — details on autoload, which this atom says when to use
- **Custom Resource** — `.tres` for storing data-driven values instead of hardcoding
- **Groups and the Scene Tree** — groups as an interface instead of referencing nodes directly
- **GDScript Essentials** — the @export/@onready/class_name syntax used throughout this atom
- **Common Pitfalls** — `get_node("../..")` is fragile, one of the pitfalls you should avoid
