# Build 2D levels with TileMapLayer + TileSet — Godot 4.3+ drops the old, now-deprecated TileMap

# 2D Levels with TileMapLayer + TileSet

To build a grid-based 2D scene (floors / walls / decoration) in Godot 4.3+, you use two pieces together: **TileSet** (the tile library) + **TileMapLayer** (where you paint tiles onto the grid).

> ⚠️ As of Godot 4.3, the old `TileMap` node is **deprecated** — use `TileMapLayer` instead. The old TileMap packed multiple layers into a single node; the new approach splits each layer into its own TileMapLayer node (siblings of each other), which is easier to manage. Many old projects still use TileMap — if you open one, there's an "Extract TileMap Layers" toolbar button that converts it for you.

## TileSet vs TileMapLayer

- **TileSet** = the *palette* / tile library — built from a texture (an atlas, a single image sliced into cells). It's a `Resource` you can reuse across multiple layers/scenes. You define tile size, the atlas source, physics, terrain, and custom data here.
- **TileMapLayer** = the *canvas* — the node where you paint tiles from the TileSet onto a grid. Its `tile_set` property points at the TileSet resource.

## Multiple TileMapLayers = scene layers

Place several `TileMapLayer` nodes as siblings and order them (by z_index or by their order in the tree) to build layers:

- **Background** — sky, distant mountains (no collision)
- **Ground** — floors/walls you collide with (has a physics layer)
- **Foreground** — grass / things drawn in front of the player

Each layer can use the same TileSet (`tile_set` pointing at the same resource) to share a palette.

## Physics layer in the TileSet → automatic collision

The key trick: go to the TileSet → add a **Physics Layer** → then draw a collision polygon onto each tile in the TileSet editor. After that, **every tile of that type you paint into a TileMapLayer gets collision automatically** — no placing a `StaticBody2D` + `CollisionShape2D` for each block. A CharacterBody2D can walk into them right away, as long as its collision mask matches the layer.

You set that physics layer's collision layer/mask in the TileSet inspector (just like any other body — see 2D Movement for layer/mask).

## Terrain / Autotile — paint, and it stitches the edges for you

**Terrain set + terrain (bitmask)** is the 4.x autotile system. You define a terrain set in the TileSet and specify the "peering bits" — which tile connects to which on each edge (top/bottom/corner). When you paint in Terrain mode in the TileMapLayer editor, it picks the corner/edge/center tile automatically — you don't have to aim and decide "this spot needs the top-right corner tile." It's perfect for grass/cave/water surfaces that need clean edges.

## Other special layers in the TileSet

- **Navigation layer** — draw a navigation polygon onto a tile → use it with `NavigationAgent2D` for pathfinding (enemies walking around obstacles).
- **Custom data layer** — attach metadata per tile, e.g. `tile_type = "lava"`, `damage = 10`, `is_slippery = true`. You can read these values in gameplay logic at runtime (see the code below).

## Reading/writing tiles at runtime + coordinate conversion

There are two coordinate systems: **world (pixels)** and **map (grid cell, a Vector2i)**. Convert back and forth with `local_to_map()` / `map_to_local()`.

```gdscript
extends TileMapLayer

# what kind of tile is the player standing on? read its custom data
func get_tile_type_under(world_pos: Vector2) -> String:
	var cell: Vector2i = local_to_map(to_local(world_pos))
	var data: TileData = get_cell_tile_data(cell)
	if data == null:
		return ""  # no tile there
	return data.get_custom_data("tile_type")  # e.g. "lava", "grass"

# does this cell have any tile? (source id -1 = empty)
func is_solid(cell: Vector2i) -> bool:
	return get_cell_source_id(cell) != -1

# place/remove a tile at runtime (e.g. destructible walls)
func place_tile(cell: Vector2i, source_id: int, atlas_coords: Vector2i) -> void:
	set_cell(cell, source_id, atlas_coords)

func erase_tile(cell: Vector2i) -> void:
	set_cell(cell, -1)  # source_id = -1 = erase
```

Real usage in a character:

```gdscript
# in the player script — check whether we're stepping on lava
@onready var ground: TileMapLayer = $"../GroundLayer"

func _physics_process(_delta: float) -> void:
	var t: String = ground.get_tile_type_under(global_position)
	if t == "lava":
		take_damage(10)
```

Commonly used methods: `set_cell()`, `get_cell_source_id()`, `get_cell_atlas_coords()`, `get_cell_tile_data()`, `local_to_map()`, `map_to_local()`, `to_local()`/`to_global()` (convert a global position to the node's local space before feeding it into `local_to_map`).

## See also

- **2D Movement** — the TileSet's physics layer lets a CharacterBody2D walk into floors/walls; they share collision layer/mask.
- **Custom Resources** — a TileSet is a Resource stored as a file and reused across scenes, like any other custom resource.
- **Node & Scene model** — multiple TileMapLayers are nodes in the scene tree, ordered by tree order / z_index.
- **2D Animation** — scene props that aren't tiles (a flickering light, flowing water) use an AnimatedSprite2D placed over the TileMapLayer.
- **Navigation & Pathfinding** — a TileMapLayer has a built-in navigation layer that generates a navmesh from the tiles for NavigationAgent2D, and you can sync blocked cells into an AStarGrid2D.
- **Godot Foundation** — the hub for all Godot knowledge.
