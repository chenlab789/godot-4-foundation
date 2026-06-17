# Godot 4.x Autoload (Singleton) — set it in Project Settings, access it anywhere by its global name. Use it to hold game state and to build an Event Bus (an autoload that only declares signals) so distant nodes can talk without knowing each other

An **Autoload** is a scene or script that Godot loads automatically when the game starts. There's exactly one instance (a singleton) and you can reach it from anywhere by the name you assign. Use it to hold **global state** (score, save data) and to build an **Event Bus** that lets nodes which don't know about each other communicate.

## Setting up an Autoload

Go to `Project > Project Settings > Autoload`, pick a `.gd` or `.tscn` file, give it a Node Name like `GameState`, `Events`, or `Audio`, and hit Add. That name immediately becomes **global** and callable everywhere — no `get_node()`, no `preload`.

An autoload always loads **before** the main scene and lives for the entire lifetime of the game (it doesn't get destroyed on `change_scene`).

## Using it for global game state

```gdscript
# game_state.gd — Autoload named "GameState"
extends Node

var score: int = 0
var coins: int = 0
var current_level: int = 1
var player_name: String = ""

func add_score(amount: int) -> void:
	score += amount

func reset() -> void:
	score = 0
	coins = 0
	current_level = 1
```

Call it from anywhere:

```gdscript
GameState.add_score(100)
print(GameState.score)
GameState.current_level = 2
```

## ⭐ The Event Bus / Signal Bus pattern

The problem: when an enemy dies you want the score UI, the audio system, and the quest system to know — but the enemy shouldn't have to know about any of those nodes. An **Event Bus** is an autoload that contains only `signal` declarations. Anyone can emit or connect to them, which cuts the coupling completely.

```gdscript
# events.gd — Autoload named "Events"
extends Node

signal enemy_died(enemy_position: Vector2, points: int)
signal player_damaged(amount: int)
signal coin_collected(value: int)
signal level_completed
```

The **emit** side (the enemy knows nothing about the UI — it just shouts onto the bus):

```gdscript
# in the enemy script
func die() -> void:
	Events.enemy_died.emit(global_position, 50)
	queue_free()
```

The **listen** side (the UI / Audio connect themselves to the bus):

```gdscript
# in the HUD script
func _ready() -> void:
	Events.enemy_died.connect(_on_enemy_died)

func _on_enemy_died(pos: Vector2, points: int) -> void:
	GameState.add_score(points)
	_update_score_label()
```

The two nodes never reference each other — they talk through `Events` as a middleman. You can keep adding new listeners without ever touching the emitting side.

## Audio and scene-transition managers also work great as autoloads

```gdscript
# audio.gd — Autoload named "Audio"
extends Node

@onready var sfx := AudioStreamPlayer.new()

func _ready() -> void:
	add_child(sfx)

func play_sfx(stream: AudioStream) -> void:
	sfx.stream = stream
	sfx.play()
```

## ⚠️ Things to watch out for

- **Don't overuse them.** Lots of autoloads means lots of global state, which means hidden coupling (every node can touch the globals, making it hard to debug who changed a value). Reserve them for things that are *genuinely* global (state, event bus, audio, save).
- Autoloads load before the scene, so inside an autoload's `_ready()` don't assume that nodes in the scene already exist.
- The Event Bus is great for reducing coupling, but the flow is harder to follow than a direct call. If two nodes are close together in the tree, a regular signal or an `@export` reference is the better choice.

## See also
- **Godot Signals** — the Event Bus is just the signal pattern promoted to global scope; connect/emit work exactly the same way.
- **SceneTree + Groups** — autoload state survives `change_scene`, whereas groups/nodes are destroyed when the scene changes.
- **Custom Resources** — store a database resource inside an autoload so every scene can grab it.
- **Godot Foundation** — the hub that ties together the core systems of Godot 4.x.
