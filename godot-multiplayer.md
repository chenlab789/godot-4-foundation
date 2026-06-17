# Multiplayer in Godot 4 with MultiplayerAPI + @rpc + Spawner/Synchronizer — no networking code required

Godot 4.x high-level multiplayer = ENet over UDP + the `@rpc` annotation + two scene-replication nodes (MultiplayerSpawner / MultiplayerSynchronizer), letting you prototype a multiplayer game with almost no low-level socket code of your own. **Drop the old Godot 3 keywords** (`remote`, `master`, `puppet`, `sync`, `rpc_config`) — Godot 4 uses the `@rpc(...)` annotation exclusively.

## Architecture: the authority model

Each peer has a **unique id**. The **server is always id 1**, clients get other ids (random > 1). The `MultiplayerAPI` is reached through the global `multiplayer` available on every Node.

- **Authoritative server** (recommended): the server owns the real state, clients only send input and let the server decide — this prevents cheating. The default `@rpc("authority")` means only the server can call it.
- **P2P / mesh**: ENet also supports a mesh topology, but it's less trustworthy; use it for small/co-op games.

`multiplayer.is_server()` checks whether you're running on the server, and `multiplayer.get_unique_id()` returns your own id.

## Setting up server / client (ENetMultiplayerPeer)

```gdscript
const PORT := 7777
const MAX_CLIENTS := 8

func host_game() -> void:
	var peer := ENetMultiplayerPeer.new()
	var err := peer.create_server(PORT, MAX_CLIENTS)
	if err != OK:
		push_error("create_server failed: %s" % err)
		return
	multiplayer.multiplayer_peer = peer   # attaching a peer = networking is on
	print("server up, id=", multiplayer.get_unique_id())  # = 1

func join_game(ip: String) -> void:
	var peer := ENetMultiplayerPeer.new()
	peer.create_client(ip, PORT)
	multiplayer.multiplayer_peer = peer
```

Key point: as long as `multiplayer.multiplayer_peer` is still `null`, networking is off. To shut networking down, just set it back to `null`.

## Signals: peer connect / disconnect

```gdscript
func _ready() -> void:
	multiplayer.peer_connected.connect(_on_peer_connected)
	multiplayer.peer_disconnected.connect(_on_peer_disconnected)
	multiplayer.connected_to_server.connect(_on_connected_ok)   # client only
	multiplayer.connection_failed.connect(_on_connection_failed)
	multiplayer.server_disconnected.connect(_on_server_left)

func _on_peer_connected(id: int) -> void:
	# runs on every peer; the server typically uses this to spawn a player for the id that just joined
	if multiplayer.is_server():
		add_player(id)

func _on_peer_disconnected(id: int) -> void:
	if multiplayer.is_server():
		var node := $Players.get_node_or_null(str(id))
		if node: node.queue_free()
```

Use the Godot 4 Callable signal style (`signal.connect(method)`), not the old `connect("name", self, ...)`. See Signals — Callable + typed signals.

## RPC: the `@rpc` annotation (Godot 4)

Form: `@rpc(mode, sync, transfer_mode, channel)` — every arg has a default.

- **mode** — `"authority"` (default, only the authority/server can call) or `"any_peer"` (clients can call too)
- **sync** — `"call_remote"` (default, does not run on the caller itself) or `"call_local"` (also runs on the caller)
- **transfer_mode** — `"reliable"` (ack + ordered, slower), `"unreliable"` (fast, can be dropped), `"unreliable_ordered"`
- **channel** — int that separates channels to avoid head-of-line blocking

```gdscript
# client sends input up to the server: must be any_peer (otherwise a client can't call it)
@rpc("any_peer", "call_local", "reliable")
func submit_input(dir: Vector2) -> void:
	var sender := multiplayer.get_remote_sender_id()   # who sent it
	# SECURITY: the server must validate that the sender is actually allowed to move that player
	_apply_input(sender, dir)

# server broadcasts the result down to every client (default authority is enough)
@rpc("authority", "call_local", "unreliable_ordered")
func sync_position(p: Vector2) -> void:
	global_position = p
```

Calling it:

```gdscript
submit_input.rpc(Vector2.RIGHT)     # fire on every peer per the mode
sync_position.rpc_id(1, pos)        # fire only on the server (id 1)
sync_position.rpc_id(peer_id, pos)  # fire only on one specific peer
```

**Security pitfall**: `@rpc("any_peer")` means anyone can call it — on the server side you **must not trust the raw payload**. Always check `get_remote_sender_id()` against the entity's owner, or you'll get spoofed.

## set_multiplayer_authority — who's allowed to move a node

By default every node's authority is the server (id 1). You can change it per node:

```gdscript
# make the player node belong to the peer who owns that character
func setup_player(peer_id: int) -> void:
	set_multiplayer_authority(peer_id)

func _ready() -> void:
	# only process input if we're the authority of this node (it's ours)
	set_process(get_multiplayer_authority() == multiplayer.get_unique_id())
```

`is_multiplayer_authority()` = a shortcut to check whether this node belongs to our peer.

## MultiplayerSpawner — replicating node creation/deletion

Place a `MultiplayerSpawner` in the scene and configure:

- **spawn_path** — the path where spawned nodes get attached (e.g. `$Players`)
- **Auto Spawn List / `_spawnable_scenes`** — the list of PackedScenes to replicate automatically when the **authority** adds a child under spawn_path
- **spawn_function** — (optional) a custom instantiate method that runs on every peer
- **spawn_limit** — a cap on how many nodes can exist at once (e.g. set 1 = one active level at a time)

```gdscript
# runs only on the server; clients get the player node automatically through the spawner
func add_player(id: int) -> void:
	var character := preload("res://player.tscn").instantiate()
	character.name = str(id)            # name it after the peer id
	$Players.add_child(character, true) # true = force a readable name so it matches on every peer
```

Just `add_child` under spawn_path on the authority side — the spawner handles telling clients to instantiate it too.

## MultiplayerSynchronizer — replicating properties automatically

Add a `MultiplayerSynchronizer` as a child and set up the **Replication config**: pick properties (e.g. `position`, `rotation`, custom vars) plus a mode — **Spawn** (sent on creation) / **Sync** (sent continuously). Whoever is the node's authority sets the values → the synchronizer replicates them to every peer for you.

```gdscript
@export var direction := Vector2()

func _ready() -> void:
	# only process input for the peer that owns this node
	set_process(get_multiplayer_authority() == multiplayer.get_unique_id())

func _process(_delta: float) -> void:
	direction = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	# direction is sent to other peers automatically because it's in the replication config
```

Spawner = creation/death, Synchronizer = values while alive. These two are the heart of "scene replication", which means you don't have to write RPC sync for every field yourself.

## Pitfalls + lag/prediction (intro)

- **Forgetting to set authority**: input fires on multiple machines at once because every peer thinks it's in control — gate it with `is_multiplayer_authority()`
- **Trusting the client**: an authoritative server must validate every RPC from `any_peer`
- **Mismatched names**: spawned nodes must have a deterministic name on every peer (use `add_child(node, true)` / set the name to the peer id)
- **Lag**: the network always has latency. Action games favor **client-side prediction** (move immediately, then reconcile with the server) + **interpolation** on remote entities — Godot doesn't give you these out of the box; you build them yourself, and it's an advanced topic

## Sources

- High-level multiplayer (official docs): https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html
- Multiplayer in Godot 4.0: Scene Replication (Spawner/Synchronizer): https://godotengine.org/article/multiplayer-in-godot-4-0-scene-replication/
- MultiplayerAPI class ref (4.4): https://docs.godotengine.org/en/4.4/classes/class_multiplayerapi.html
- Godot 4 Multiplayer Overview (gist): https://gist.github.com/Meshiest/1274c6e2e68960a409698cf75326d4f6
- Quick introduction to Godot 4 Multiplayer (Medium): https://medium.com/@bitr13x/quick-introduction-in-godot-4-multiplayer-ed7e35cbfec5

## See also

- **Signals** — peer_connected/disconnected are Callable signals on MultiplayerAPI and must be connected the Godot 4 way
- **Node & Scene Model** — Spawner/Synchronizer are nodes in the scene tree; replication follows the existing node structure
- **Autoload Singleton** — a NetworkManager is often an autoload holding the peer + host/join + player list
- **2D Movement** — player movement code must be gated with is_multiplayer_authority(), or every machine controls the same character
- **State Machine** — syncing game state (lobby/playing/ended) across peers is usually done via RPC + an authoritative server
- **Save & Load** — multiplayer state is separate from saves, but serializing player data uses the same ideas
