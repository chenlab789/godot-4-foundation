# Pathfinding in Godot 4: NavigationAgent2D on a Baked Navmesh vs AStarGrid2D for Grids

Godot 4 ships two distinctly different pathfinding systems — pick one based on the kind of game you're building:

1. **Navigation system** (`NavigationRegion2D` + `NavigationAgent2D`) — moves over a **navmesh** (a baked polygon walkable area), supports continuous movement, and has built-in obstacle avoidance. Best for games with free movement across a map (top-down, RTS, enemies chasing the player).
2. **`AStarGrid2D` / `AStar2D`** — you write the pathfinding yourself on a grid/graph, and it hands back a list of points for you to follow. Best for tile-based games that move one cell at a time (tactics, roguelikes, tower defense).

## NavigationAgent2D — an enemy that walks toward the player

Scene setup:
- Place a **`NavigationRegion2D`** in the scene → create a `NavigationPolygon` resource in the inspector → draw the walkable area → press **Bake NavigationPolygon** (no bake = empty navmesh = no path).
- Add a **`NavigationAgent2D`** as a child of the `CharacterBody2D` (the thing that will move).

```gdscript
extends CharacterBody2D

@export var movement_speed: float = 200.0
@onready var nav_agent: NavigationAgent2D = $NavigationAgent2D
@onready var player: Node2D = get_tree().get_first_node_in_group("player")

func _ready() -> void:
	nav_agent.path_desired_distance = 4.0
	nav_agent.target_desired_distance = 4.0
	# ⚠️ You must wait one physics frame for the NavigationServer to sync the region before setting a target
	actor_setup.call_deferred()

func actor_setup() -> void:
	await get_tree().physics_frame
	nav_agent.target_position = player.global_position

func _physics_process(_delta: float) -> void:
	# Keep updating the target to follow the player (you don't have to do this every frame — throttle it if it's heavy)
	nav_agent.target_position = player.global_position

	if nav_agent.is_navigation_finished():
		return

	var next_pos: Vector2 = nav_agent.get_next_path_position()
	velocity = global_position.direction_to(next_pos) * movement_speed
	move_and_slide()
```

Key properties/methods of `NavigationAgent2D`:
- `target_position` — sets the destination (global). Setting a new one recomputes the path.
- `get_next_path_position()` — the next point along the path to head toward (not the final destination).
- `is_navigation_finished()` — whether you've reached the destination yet (compared against `target_desired_distance`).
- `path_desired_distance` / `target_desired_distance` — the distance at which a point counts as "reached" so the agent advances to the next waypoint.
- `get_current_navigation_path()` — the full path as an array (you can draw it with `Line2D` for debugging).

### Avoidance — agents dodge each other via velocity_computed

Enable **`avoidance_enabled = true`** (RVO — Reciprocal Velocity Obstacle). This changes the flow: instead of setting `velocity = ...` directly, you call **`set_velocity()`** with the velocity you *want*, then wait for the **`velocity_computed`** signal, which hands back a safe velocity (one that already avoids other agents) for you to pass to `move_and_slide()`:

```gdscript
func _ready() -> void:
	nav_agent.avoidance_enabled = true
	nav_agent.velocity_computed.connect(_on_velocity_computed)  # signal = Callable (Godot 4)

func _physics_process(_delta: float) -> void:
	if nav_agent.is_navigation_finished():
		return
	var next_pos := nav_agent.get_next_path_position()
	var intended := global_position.direction_to(next_pos) * movement_speed
	nav_agent.set_velocity(intended)   # feed it into the avoidance engine — do NOT move_and_slide here

func _on_velocity_computed(safe_velocity: Vector2) -> void:
	velocity = safe_velocity
	move_and_slide()
```

> `max_speed` on the agent caps the speed the avoidance engine uses in its calculations — set it ≥ your actual `movement_speed`.

## NavigationServer — the lower-level API

`NavigationAgent2D` is a nice wrapper around **`NavigationServer2D`** (and the 3D equivalent). If you need to query a bare path with no node (e.g. precomputing, or pooling a huge number of agents), call the server directly:

```gdscript
var path := NavigationServer2D.map_get_path(
	get_world_2d().navigation_map,
	start_pos, end_pos,
	true   # optimize
)
```

Most of the time you won't need to touch this — `NavigationAgent2D` is enough. Just know this layer exists for custom or performance-sensitive work.

## TileMap navigation layer

`TileMapLayer` (Godot 4.3+, which replaces the old `TileMap`) has a built-in **navigation layer**: in the TileSet, enable a navigation layer and draw a navigation polygon on each tile → those tiles automatically become navmesh, with no separate `NavigationRegion2D`. This is ideal for maps assembled from tiles — change a tile and the navmesh updates with it. See how this connects to the tilemap in TileMap (2D).

## AStarGrid2D — hand-written grid pathfinding

When the game moves in **fixed cells** (one tile at a time), `AStarGrid2D` is simpler and lighter than a navmesh — define the grid as a Rect2i, mark blocked cells with `set_point_solid()`, and request a path as a list of points:

```gdscript
var astar := AStarGrid2D.new()

func _ready() -> void:
	astar.region = Rect2i(0, 0, 32, 32)     # 32x32 cells
	astar.cell_size = Vector2(16, 16)        # actual tile size (px)
	astar.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_NEVER
	astar.update()                            # must be called after configuring, before use
	astar.set_point_solid(Vector2i(5, 5), true)   # a wall

func find_path(from_cell: Vector2i, to_cell: Vector2i) -> PackedVector2Array:
	# get_point_path returns Vector2 (real coordinates) / get_id_path returns Vector2i (cell coordinates)
	return astar.get_point_path(from_cell, to_cell)
```

- `region` (Rect2i) + `cell_size` → the grid bounds
- `update()` — **must be called after changing region/cell_size**, otherwise the path is wrong
- `set_point_solid(cell, true)` — makes a cell a wall (you sync this with tilemap collision yourself)
- `get_id_path()` returns `Array[Vector2i]` (cell coordinates) · `get_point_path()` returns `Vector2` (pixel coordinates)
- `diagonal_mode` — `NEVER` / `ALWAYS` / `AT_LEAST_ONE_WALKABLE` / `ONLY_IF_NO_OBSTACLES`

## Which one to use

| Situation | Use |
|-----------|-----|
| Free movement across a map, enemies chasing, dodging each other | **NavigationAgent2D** + navmesh |
| Move one cell at a time, tactics/roguelike, want to control the path yourself | **AStarGrid2D** |
| A graph that isn't a grid (waypoints, a network of connected points) | **AStar2D** |
| Raw path query with no node / heavy pooling | **NavigationServer2D** directly |

## Common pitfalls

- **Forgetting to bake the navmesh** → `get_next_path_position()` returns the agent's own position and it stands still. You must Bake NavigationPolygon every time you change the walkable area.
- **Setting target_position before the NavigationServer has synced** → empty path. You must `await get_tree().physics_frame` first (see the code above).
- **Agent radius** — the `NavigationPolygon` has an agent radius that eats a margin off the navmesh edges; set it too large and the navmesh shrinks until narrow passages become impassable. Adjust it in the NavigationPolygon's inspector.
- **Avoidance not working** — forgetting to `connect("velocity_computed", ...)` while still calling `move_and_slide()` from the raw velocity → avoidance gets bypassed.
- **Forgetting to call `update()`** on AStarGrid2D → it uses stale values.

## See also
- **TileMap (2D)** — TileMapLayer has a built-in navigation layer that generates a navmesh from tiles and syncs blocked cells into AStarGrid2D
- **2D Movement** — `move_and_slide()` + `velocity` on `CharacterBody2D` is the final output of both pathfinding approaches
- **State Machine** — enemy AI usually wraps pathfinding inside states like CHASE/PATROL that set different targets
- **Signals** — `velocity_computed` is a signal connected with a Callable in the Godot 4 style (`.connect(method)`)
- **Performance Optimization** — updating target_position every frame with many agents is expensive; throttle it or use the NavigationServer to help

## Sources
- Godot docs — 2D navigation overview (NavigationRegion2D, NavigationAgent2D, bake, await physics_frame): https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_introduction_2d.html
- Godot docs — AStarGrid2D class (region, cell_size, set_point_solid, get_point_path, diagonal_mode): https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html
- UhiyamaLab — NavigationAgent2D enemy pursuit & patrol (RVO max_speed): https://uhiyama-lab.com/en/notes/godot/navigation-agent2d/
- casraf.dev — Pathfinding guide for 2D top-view tiles in Godot 4.3: https://casraf.dev/2024/09/pathfinding-guide-for-2d-top-view-tiles-in-godot-4-3/
- gameidea.org — Path finding using Godot 2D navigation system: https://gameidea.org/2026/01/26/path-finding-using-godot-2d-navigation-system/
