# Saving and Loading in Godot 4: FileAccess + user:// — Three Options: JSON / ConfigFile / Resource

Godot 4 writes save files to the `user://` path (persistent, OS-specific) through the **`FileAccess`** class — this **replaces the old `File` class from Godot 3**, which has been removed. There are three main ways to store data, each suited to a different job:

| Approach | Best for | Format | Typed? |
|-----|----------|--------|--------|
| **JSON** | General save state, dictionaries, easy to read/debug | Human-readable text | No (everything becomes float/String) |
| **ConfigFile** | Settings / options (audio, keys, graphics) | `.cfg` section/key | Semi (`Variant`) |
| **Resource `.tres`/`.res`** | Typed saves bound to a custom class | text/binary | Yes |
| **`store_var()`** | Native binary serialization | binary | Yes (but mind security) |

## Where `user://` actually lives

`user://` maps to the OS-specific user data folder — not the game's folder (that's `res://`, which is read-only once exported):

- **Windows:** `%APPDATA%\Godot\app_userdata\<ProjectName>\` (or a custom name if you set one)
- **macOS:** `~/Library/Application Support/Godot/app_userdata/<ProjectName>/`
- **Linux:** `~/.local/share/godot/app_userdata/<ProjectName>/`

Open the real path from inside the editor: `Project > Open User Data Folder`.

## 1. JSON — the standard approach for save state

Open with `FileAccess.open(path, mode)` (mode: `WRITE` / `READ` / `READ_WRITE` / `WRITE_READ`). The file closes itself when the `FileAccess` goes out of scope (it's refcounted) — or you can call `.close()` yourself.

```gdscript
const SAVE_PATH := "user://savegame.save"

func save_game() -> void:
	var save_file := FileAccess.open(SAVE_PATH, FileAccess.WRITE)
	# Only save nodes in the "persist" group — each must implement save() returning a Dictionary
	var save_nodes := get_tree().get_nodes_in_group("persist")
	for node in save_nodes:
		if node.scene_file_path.is_empty():
			print("node '%s' is not an instanced scene, skipping" % node.name)
			continue
		if not node.has_method("save"):
			print("node '%s' has no save(), skipping" % node.name)
			continue
		var node_data: Dictionary = node.call("save")
		var json_string := JSON.stringify(node_data)
		save_file.store_line(json_string)   # one node per line

func load_game() -> void:
	if not FileAccess.file_exists(SAVE_PATH):
		return
	# Clear out the old nodes before reconstructing
	for node in get_tree().get_nodes_in_group("persist"):
		node.queue_free()

	var save_file := FileAccess.open(SAVE_PATH, FileAccess.READ)
	while save_file.get_position() < save_file.get_length():
		var json_string := save_file.get_line()
		var json := JSON.new()
		var err := json.parse(json_string)
		if err != OK:
			push_warning("JSON parse error: %s at line %d" % [json.get_error_message(), json.get_error_line()])
			continue
		var node_data: Dictionary = json.data

		# Recreate the node from the saved scene path
		var new_object = load(node_data["filename"]).instantiate()
		get_node(node_data["parent"]).add_child(new_object)
		new_object.position = Vector2(node_data["pos_x"], node_data["pos_y"])
		# Restore the remaining fields
		for key in node_data.keys():
			if key in ["filename", "parent", "pos_x", "pos_y"]:
				continue
			new_object.set(key, node_data[key])
```

### Pattern: each node implements `save()` returning a Dictionary

Put each scene you want to save into the `"persist"` group (Node tab > Groups, or `add_to_group("persist")`) and write a `save()`:

```gdscript
extends CharacterBody2D

@export var max_health: int = 100
var current_health: int = 100

func save() -> Dictionary:
	return {
		"filename": get_scene_file_path(),   # path used to instantiate it back
		"parent": get_parent().get_path(),
		"pos_x": position.x,
		"pos_y": position.y,
		"max_health": max_health,
		"current_health": current_health,
	}
```

> Watch out: `JSON.parse_string()` (and `json.parse()`) returns **every int as a `float`** — `5` becomes `5.0`. If you need an int, you have to cast it yourself with `int(node_data["level"])`. This is exactly why the official docs say JSON is better suited to data exchanged with the outside world than to a typed save game.

`JSON.parse_string()` is the short static version (returns a `Variant`, or `null` on error), handy for parsing a single chunk:

```gdscript
var data = JSON.parse_string(json_string)   # null if it fails
if data == null:
	return
```

## 2. ConfigFile — great for settings / options

`ConfigFile` stores data as `[section] key=value`, which you can read/edit by hand — perfect for volume, keybinds, resolution. `get_value()` takes a **default** for when a key is missing (so you don't have to check yourself):

```gdscript
const CFG_PATH := "user://settings.cfg"

func save_settings() -> void:
	var config := ConfigFile.new()
	config.set_value("audio", "master_volume", 0.8)
	config.set_value("audio", "mute", false)
	config.set_value("video", "fullscreen", true)
	config.set_value("controls", "jump", KEY_SPACE)
	config.save(CFG_PATH)

func load_settings() -> void:
	var config := ConfigFile.new()
	if config.load(CFG_PATH) != OK:
		return   # No file yet → use defaults
	var volume: float = config.get_value("audio", "master_volume", 1.0)  # default 1.0
	var fullscreen: bool = config.get_value("video", "fullscreen", false)
	# Iterate over every section and key
	for section in config.get_sections():
		for key in config.get_section_keys(section):
			print("%s/%s = %s" % [section, key, config.get_value(section, key)])
```

> Section/key names must not contain spaces. `set_value()` only changes things in memory — you have to call `save()` to write to disk.

## 3. Resource (.tres/.res) — typed saves

Create a custom class that extends `Resource`, then `@export` the fields you want to save → `ResourceSaver.save()` / `load()`. You get real types back (an int stays an int, it doesn't become a float):

```gdscript
# player_data.gd
class_name PlayerData
extends Resource

@export var level: int = 1
@export var experience: int = 0
@export var inventory: Array[String] = []
```

```gdscript
func save_player(data: PlayerData) -> void:
	ResourceSaver.save(data, "user://player.tres")

func load_player() -> PlayerData:
	if ResourceLoader.exists("user://player.tres"):
		return load("user://player.tres") as PlayerData
	return PlayerData.new()
```

> ⚠️ **Security:** don't `load()` a resource from a file the player can edit unless you trust it — a `.tres` can embed a script path, which means loading it can pull in an arbitrary resource/exploit. For saves players can share or edit, use `ResourceLoader.load(path, "", ResourceLoader.CACHE_MODE_IGNORE)` and watch out for embedded scripts. JSON is safer in this respect because it never runs code.

## `store_var()` — native binary serialization

Fast and typed for simple jobs (a single high score):

```gdscript
func save_score(score: int) -> void:
	var f := FileAccess.open("user://score.dat", FileAccess.WRITE)
	f.store_var(score)        # binary, preserves the type

func load_score() -> int:
	if not FileAccess.file_exists("user://score.dat"):
		return 0
	var f := FileAccess.open("user://score.dat", FileAccess.READ)
	return f.get_var()
```

> `store_var(value, true)` (full_objects=true) allows serializing objects/scripts → dangerous if you load an untrusted file, just like with Resource. The default `false` is safer.

## Versioning and save migration

A save format changes as the game's version changes — always include a `"version"` field, then migrate on load:

```gdscript
func load_game() -> void:
	# ... parse into node_data ...
	var v: int = int(node_data.get("version", 1))
	if v < 2:
		node_data["mana"] = 50   # new field that old saves don't have → set a default
	# ...
```

## See also
- **Custom Resource** — Resource saves are bound to the same custom class that uses `@export` + `class_name`
- **Autoload Singleton** — `save_game()`/`load_game()` are usually placed in an autoload (e.g. `SaveManager`) so any scene can call them
- **Groups and the Scene Tree** — the pattern of collecting nodes in the `"persist"` group comes from `get_nodes_in_group()`
- **GDScript Essentials** — `FileAccess`/`JSON`/`@export` are core Godot 4 APIs that differ from Godot 3
- **Common Pitfalls** — JSON returning ints as floats, and not being able to write files to `res://` once exported, are pitfalls you'll hit often

## Sources
- Godot docs — Saving games: https://github.com/godotengine/godot-docs/blob/master/tutorials/io/saving_games.rst
- Godot docs — ConfigFile class: https://docs.godotengine.org/en/stable/classes/class_configfile.html
- Godot 4 Recipes (KidsCanCode) — Saving/loading data (FileAccess, store_var, ResourceSaver/Loader): https://kidscancode.org/godot_recipes/4.x/basics/file_io/index.html
- GDQuest — Saving and Loading Games in Godot 4 (with resources): https://www.gdquest.com/library/save_game_godot4/
- GDQuest — Save and Load cheat sheet: https://www.gdquest.com/library/cheatsheet_save_systems/
- Godot Learning — Godot 4 Save System Tutorial JSON & FileAccess: https://godotlearning.com/blog/godot-4-save-system-tutorial
