# 2D movement in Godot 4.x: set the CharacterBody2D's velocity, then call move_and_slide() with no arguments

# 2D Movement & Physics with CharacterBody2D

The heart of moving a 2D character in Godot 4.x is to **set the `velocity` property first, then call `move_and_slide()` with no arguments** — unlike Godot 3, where you passed velocity as an argument (`move_and_slide(velocity)`). In 4.x, `velocity` is a built-in property of `CharacterBody2D`.

## The three physics body types — which one, when

| Node | Who controls it | Use it for |
|------|-----------------|------------|
| `CharacterBody2D` | **Your own code** (set velocity, call move_and_slide) | player, enemy, NPC — anything you want precise control over |
| `RigidBody2D` | **The real physics engine** (gravity, collision forces, momentum) | a ball, a falling crate, explosion debris — things you let roll on their own |
| `StaticBody2D` | **Never moves** | floors, walls, stationary platforms, permanent obstacles |

Simple rule: want to control it yourself = CharacterBody2D / want the physics to drive it = RigidBody2D / it never moves = StaticBody2D. Don't make a player out of a RigidBody2D and then force `position` on it — you'll fight the physics solver.

## Top-down movement

`Input.get_vector()` returns a normalized `Vector2` (so diagonal movement isn't faster than straight movement) built from 4 actions.

```gdscript
extends CharacterBody2D

@export var speed: float = 200.0

func _physics_process(_delta: float) -> void:
	var direction: Vector2 = Input.get_vector("move_left", "move_right", "move_up", "move_down")
	velocity = direction * speed
	move_and_slide()
```

You don't multiply by `delta` yourself when setting velocity, because `move_and_slide()` multiplies by delta internally (velocity is in pixels per second).

## Platformer movement (gravity + jump)

```gdscript
extends CharacterBody2D

@export var speed: float = 250.0
@export var jump_velocity: float = -400.0
@export var gravity: float = 1000.0

func _physics_process(delta: float) -> void:
	# gravity — you must add it yourself every frame while airborne
	if not is_on_floor():
		velocity.y += gravity * delta

	# jump — only when standing on the floor
	if Input.is_action_just_pressed("jump") and is_on_floor():
		velocity.y = jump_velocity

	# move left/right
	var dir: float = Input.get_axis("move_left", "move_right")
	if dir != 0.0:
		velocity.x = dir * speed
	else:
		velocity.x = move_toward(velocity.x, 0.0, speed)  # soft braking

	move_and_slide()
```

`is_on_floor()`, `is_on_wall()`, and `is_on_ceiling()` are valid **after** `move_and_slide()` (they're computed from the previous collision pass). The CharacterBody2D's `up_direction` defaults to `Vector2.UP`, which tells the engine which way "the floor" is.

## Collision Layers & Masks — the part people get confused about most

These two fields mean different things; read them as sentences and the confusion goes away:

- **Layer = "who am I / which layer do I live on"** — it says which physics layers this body appears on, for others to detect.
- **Mask = "who do I care about colliding with"** — it says which layers this body checks for collisions against.

A collision happens when **A's layer is in B's mask** (and/or vice versa). Example layer assignment:

- player → layer **1**
- enemy → layer **2**
- wall → layer **3**

To make the player collide with walls and enemies, tick **2 and 3** in the player's **mask** (no need to tick 1, since players don't collide with each other). To make an enemy collide only with walls, tick only 3 in the enemy's mask.

Quick mnemonic: **layer = me, mask = the targets I'm watching.** If you set it in the editor, look at the node's Collision section; in code:

```gdscript
set_collision_layer_value(1, true)   # I'm on layer 1
set_collision_mask_value(2, true)    # I collide with layer 2
set_collision_mask_value(3, true)    # I collide with layer 3
```

## CollisionShape2D — a body needs a shape

Every physics body needs a `CollisionShape2D` (or `CollisionPolygon2D`) as a child, otherwise it has no body to collide with. Put a `RectangleShape2D` / `CircleShape2D` / `CapsuleShape2D` into the `shape` property.

## Area2D — detection, not physics (hitbox / hurtbox / pickup)

`Area2D` **doesn't push things and doesn't stop movement** — it just "knows when something enters its region." It's great for:
- **hitboxes** (the region a sword strike covers) / **hurtboxes** (the region where a character can be hit)
- **pickups** (coins, items), scene-transition triggers, danger zones (lava)

Use the `body_entered` signal (catches CharacterBody2D/RigidBody2D/StaticBody2D) and `area_entered` (catches other Area2Ds, e.g. a hitbox meeting a hurtbox):

```gdscript
extends Area2D  # coin pickup

signal collected

func _ready() -> void:
	body_entered.connect(_on_body_entered)

func _on_body_entered(body: Node2D) -> void:
	if body.is_in_group("player"):
		collected.emit()
		queue_free()
```

Hitboxes/hurtboxes use collision layer/mask the same way — set the hitbox's mask to tick the opponent's hurtbox layer, then listen for `area_entered`.

## move_and_collide() vs move_and_slide()

- **`move_and_slide()`** — moves and then automatically **slides along walls**, maintains `is_on_floor()` for you, and uses the internal velocity — **the default choice for typical players/enemies**, because you can hit a wall and keep walking along it.
- **`move_and_collide(motion)`** — moves **once along the vector you pass** and returns a `KinematicCollision2D` (or null) on a hit — **it doesn't slide on its own.** It's good when you want fine collision control, like a bullet that bounces, or raycast-style movement:

```gdscript
var collision: KinematicCollision2D = move_and_collide(velocity * delta)
if collision:
	velocity = velocity.bounce(collision.get_normal())  # bounce back
```

## See also

- **2D TileMap** — walls/floors from a TileMapLayer carry a physics layer, so tiles can collide with a CharacterBody2D without you placing CollisionShapes by hand.
- **Input Handling** — `Input.get_vector()` / the action map feed the direction into your movement.
- **Godot Signals** — `body_entered`/`area_entered` on Area2D are signals; connect them before use.
- **State Machine** — split movement by state (idle/run/jump/attack) instead of cramming every `if` into `_physics_process`.
- **Node & Scene model** — CharacterBody2D/Area2D are nodes in the scene tree and need a CollisionShape2D as a child.
- **Navigation & Pathfinding** — pathfinding (NavigationAgent2D/AStarGrid2D) computes a velocity that you feed into the same `move_and_slide()`.
- **Godot Foundation** — the hub for all Godot knowledge.
