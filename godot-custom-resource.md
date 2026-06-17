# A Godot 4.x Custom Resource (class_name extends Resource) is a .tres data container you edit in the Inspector for data-driven design — separating data from logic

A **Resource** is a reference-counted data object that can be saved/loaded as a `.tres` (text) or `.res` (binary) file and shared between instances. A Custom Resource = creating your own type with `extends Resource` to do **data-driven design** — separating data (an item's HP, price, sprite) from logic so a designer can edit the values in the Inspector without touching code.

## Create a custom resource

```gdscript
class_name ItemData
extends Resource

@export var item_name: String = ""
@export var description: String = ""
@export var icon: Texture2D
@export var max_stack: int = 99
@export var price: int = 0
@export_enum("weapon", "armor", "potion", "material") var category: String = "material"
```

As soon as you have `class_name ItemData`, Godot adds `ItemData` to the `Create New Resource` menu immediately.

## Save as .tres + edit in the Inspector

In the FileSystem dock, right-click > `Create New > Resource > ItemData`, name it `sword.tres` → click the file and the Inspector shows every `@export` as a form to fill in (you can drag a Texture straight onto icon). You get an **item database a designer can edit like filling out a form**, with no need to open the code.

## Use the resource in code

```gdscript
extends Node

# drag sword.tres into this slot in the Inspector
@export var item: ItemData

func _ready() -> void:
	print(item.item_name, " price ", item.price)

# or preload it directly
const SWORD := preload("res://items/sword.tres")

func give_sword() -> void:
	print(SWORD.item_name)
```

## ⚠️ resources are shared by reference — you must duplicate()

A preloaded resource is **the same instance** everywhere it's used, so if you edit one field it affects everywhere. If you need a separate instance (e.g. each item in the inventory has its own durability), you must `duplicate()`:

```gdscript
var my_copy: ItemData = SWORD.duplicate()   # shallow copy
var deep_copy: ItemData = SWORD.duplicate(true)  # copies sub-resources too
my_copy.price = 50  # doesn't affect the original SWORD
```

## Example EnemyStats — spawn enemies from data

```gdscript
class_name EnemyStats
extends Resource

@export var enemy_name: String = "Slime"
@export var max_hp: int = 30
@export var damage: int = 5
@export var move_speed: float = 60.0
@export var scene: PackedScene  # this enemy's prefab
@export var loot: Array[ItemData] = []
```

```gdscript
extends Node2D

@export var spawn_table: Array[EnemyStats] = []

func spawn(stats: EnemyStats) -> void:
	var e := stats.scene.instantiate()
	e.max_hp = stats.max_hp
	e.damage = stats.damage
	add_child(e)
```

Adding a new enemy type = create another `.tres` file and drag it into the array — **no code changes at all**.

## Compared to JSON / Dictionary

| | Custom Resource (.tres) | JSON / Dictionary |
|---|---|---|
| typed | ✅ has types + autocomplete | ❌ untyped, a misspelled key fails silently |
| edit | ✅ the Inspector is a form | ❌ edit the text yourself |
| preload | ✅ `preload()` at compile time | ❌ parsed at runtime |
| drag assets (Texture/Audio) | ✅ yes | ❌ can only store a path string |
| loading external data (save games) | usable but heavy | ✅ better suited |

In short: data a designer crafts at build time → Resource; data the player saves at runtime → JSON/Dictionary is fine.

## See also
- **Autoload singleton** — keep a database of resources in an autoload so every scene can grab them
- **Node & Scene model** — the PackedScene in a resource's scene field is the prefab you instantiate
- **GDScript essentials** — class_name, @export, typed Array[T] that the resource uses
- **Foundation** — the hub gathering Godot 4.x core systems
