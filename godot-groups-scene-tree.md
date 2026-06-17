# Godot 4.x SceneTree + Groups — use add_to_group/get_nodes_in_group/call_group to broadcast to many nodes, pause with get_tree().paused, and switch scenes with change_scene_to_file / change_scene_to_packed

`get_tree()` returns the **SceneTree** — the object that controls the entire game's node tree. You use it to broadcast to groups of nodes, pause the game, and change scenes.

## Groups — tag nodes so you can command the whole group at once

```gdscript
# add a node to a group (usually done in _ready)
func _ready() -> void:
	add_to_group("enemies")

# or add it through the editor: Node dock > Groups tab
```

```gdscript
# fetch every node in a group and act on each one
for e in get_tree().get_nodes_in_group("enemies"):
	e.take_damage(10)

# broadcast: call the same method on every node in the group (nodes lacking the method are skipped)
get_tree().call_group("enemies", "take_damage", 10)

# count / check
var count: int = get_tree().get_node_count_in_group("enemies")
if some_node.is_in_group("enemies"):
	pass
```

Groups are ideal for "every enemy / every save_point / every ui_panel" without keeping references yourself.

## Pausing the whole game — get_tree().paused + process_mode

```gdscript
func toggle_pause() -> void:
	get_tree().paused = not get_tree().paused
```

`paused = true` halts `_process` / `_physics_process` on every node — **but that freezes your pause menu too.** Fix it by setting the menu's `process_mode` to `PROCESS_MODE_ALWAYS`:

```gdscript
# at the root of the pause menu
func _ready() -> void:
	process_mode = Node.PROCESS_MODE_ALWAYS  # keeps running even when the tree is paused
```

The process_mode values: `PROCESS_MODE_INHERIT` (default, follows the parent), `PROCESS_MODE_PAUSABLE` (stops when paused), `PROCESS_MODE_WHEN_PAUSED` (runs only while paused), `PROCESS_MODE_ALWAYS` (never stops), `PROCESS_MODE_DISABLED`.

## Changing scenes

```gdscript
# Option A: from a path — Godot loads the file when you call it (convenient, but there's a hitch while it loads)
get_tree().change_scene_to_file("res://levels/level2.tscn")

# Option B: from a preloaded PackedScene — no disk hitch at swap time
const LEVEL2 := preload("res://levels/level2.tscn")
get_tree().change_scene_to_packed(LEVEL2)

# reload the current scene (death / restart the level)
get_tree().reload_current_scene()

# quit the game
get_tree().quit()
```

**The difference:** `change_scene_to_file` takes a path string and loads it at runtime — easy to write, but you get a frame hitch while a large file loads. `change_scene_to_packed` takes a `PackedScene` you've already preloaded/loaded — no disk read at swap time, and you control when the loading happens (e.g. load it in the background first, then swap).

Both run deferred (the swap happens at the end of the frame), so it's safe to call them in the middle of your code.

## ⚠️ change_scene frees the entire old scene → state is lost

When you change scenes, Godot `free`s the entire old scene branch — variables, positions, inventory living in those nodes are **all gone**. Anything that must persist across levels (score, HP, save data) has to live in an **autoload**, which never gets freed:

```gdscript
func go_next_level() -> void:
	GameState.current_level += 1   # autoload — survives
	GameState.player_hp = current_hp
	get_tree().change_scene_to_file("res://levels/level%d.tscn" % GameState.current_level)
```

## Example — damage all enemies + scene transition

```gdscript
extends Node

func nuke_all_enemies() -> void:
	# blast damage onto every enemy in the group at once
	get_tree().call_group("enemies", "take_damage", 9999)

func on_level_clear() -> void:
	GameState.add_score(1000)            # save into the autoload first
	get_tree().change_scene_to_file("res://levels/victory.tscn")

func on_player_death() -> void:
	get_tree().reload_current_scene()    # restart the level
```

## See also
- **Autoload (Singleton)** — the one place where state survives `change_scene`; keep score/HP/save here.
- **Godot Signals** — `call_group` is a poll-style broadcast; a signal bus is an event-style broadcast.
- **Node & Scene model** — the SceneTree is the framework these nodes/scenes hang from.
- **Godot Foundation** — the hub that ties together the core systems of Godot 4.x.
