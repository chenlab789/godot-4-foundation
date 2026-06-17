# Godot 4.x 3D differs from 2D: a Z axis is added, Y points up, and you move characters with CharacterBody3D/Vector3

3D fundamentals in Godot 4.x for people already comfortable with 2D. The core concepts (node tree, signals, physics layer/mask, `move_and_slide()`) are exactly the same as 2D, but there are **three sticking points** that always trip up people coming from 2D: a Z axis is added, **the Y axis points up** (in 2D it points down), and rotation/orientation has to be thought of as a `Transform3D`/`Basis` rather than a single `rotation` value.

## Differences from 2D you have to memorize first

| Topic | 2D | 3D |
|---|---|---|
| Coordinates | `Vector2(x, y)` | `Vector3(x, y, z)` |
| **Y axis** | **points down** (positive y = downward) | **points up** (positive y = higher) |
| Root node | `Node2D` | `Node3D` (was called Spatial in Godot 3) |
| Visuals | `Sprite2D` | `MeshInstance3D` |
| Walking body | `CharacterBody2D` | `CharacterBody3D` |
| Camera | `Camera2D` | `Camera3D` |
| Rotation | `rotation` (one float) | `Transform3D` / `Basis` (3 axes) |
| The "ground plane" | the XY screen | usually the **XZ** plane (you walk on it), Y is height |

The thing that bites 2D developers the most: in 2D, gravity is `velocity.y += g` and the body falls "down" because Y points down. But **in 3D you have to write `velocity.y -= g`** (subtract) because Y points up. If you add instead, the character floats up into the sky.

## Common 3D nodes (compared to 2D)

- `Node3D` — base for anything with a position in 3D (compare `Node2D`)
- `MeshInstance3D` — displays a mesh/model (compare `Sprite2D`)
- `Camera3D` — the viewpoint; set `current = true` on the one you use
- `DirectionalLight3D` — sunlight (see 3D Materials and Lighting)
- `CharacterBody3D` / `RigidBody3D` / `StaticBody3D` / `Area3D` — physics bodies
- `CollisionShape3D` — collision shape, must be a child of a body
- `RayCast3D` — shoots a line to check what it hits
- `SpringArm3D` — a third-person camera arm that keeps the camera from clipping through walls

## Transform3D / Basis / global_position

Every `Node3D` has a `transform` property (local) and a `global_transform` property (world), both of which are a `Transform3D` = `Basis` (rotation + scale) + `origin` (the position `Vector3`).

```gdscript
extends Node3D

func _ready() -> void:
	global_position = Vector3(0, 1, 0)      # set world position directly
	rotate_y(deg_to_rad(90))                # rotate 90 degrees around the Y axis
	# basis is the orientation: basis.x / basis.y / basis.z are the "right/up/forward" directions
	var forward: Vector3 = -global_transform.basis.z   # forward in Godot is -Z
	look_at(Vector3(10, 1, 5), Vector3.UP)  # face the target point, up = Y axis
```

Important note: **the "forward" direction of a node in Godot is -Z**, not +Z, and `look_at()` aims the node's -Z axis at the target point, where you must specify the `up` vector (normally `Vector3.UP` = `(0,1,0)`).

## CharacterBody3D — walk + gravity + jump (full third-person)

The structure is just like `CharacterBody2D`: set `velocity` (a `Vector3`), then call `move_and_slide()`, which takes **no arguments** (Godot 4 removed all the arguments; you use properties instead, such as `velocity`, `up_direction`, `floor_max_angle`).

```gdscript
extends CharacterBody3D

@export var speed: float = 5.0
@export var jump_velocity: float = 4.5
@export var rotation_speed: float = 10.0
@export var gravity: float = 9.8

@onready var spring_arm: SpringArm3D = $SpringArm3D
@onready var model: Node3D = $Model

func _physics_process(delta: float) -> void:
	# 1) gravity — Y points up, so "subtract"
	if not is_on_floor():
		velocity.y -= gravity * delta

	# 2) jump
	if Input.is_action_just_pressed("jump") and is_on_floor():
		velocity.y = jump_velocity

	# 3) input is on the XZ plane (the ground) — Y is not involved in walking
	var input_dir: Vector2 = Input.get_vector("move_left", "move_right", "move_forward", "move_back")
	# convert input to be relative to the camera direction (third-person)
	var cam_basis: Basis = spring_arm.global_transform.basis
	var direction: Vector3 = (cam_basis * Vector3(input_dir.x, 0, input_dir.y))
	direction.y = 0.0
	direction = direction.normalized()

	if direction != Vector3.ZERO:
		velocity.x = direction.x * speed
		velocity.z = direction.z * speed
		# rotate the "model" to face the movement direction, smoothly, with lerp_angle
		var target_angle: float = atan2(direction.x, direction.z)
		model.rotation.y = lerp_angle(model.rotation.y, target_angle, rotation_speed * delta)
	else:
		velocity.x = move_toward(velocity.x, 0.0, speed)
		velocity.z = move_toward(velocity.z, 0.0, speed)

	# 4) up_direction tells which way "the floor" is → is_on_floor() works correctly
	up_direction = Vector3.UP
	move_and_slide()
```

Points compared to 2D:
- `Input.get_vector()` returns a `Vector2` the same way, but you have to map it onto the XZ plane (`Vector3(x, 0, y)`) because the 3D ground is XZ.
- To rotate the character toward the movement direction, use `atan2(dir.x, dir.z)` + `lerp_angle()` so it turns gradually (lerp_angle handles wrapping around -PI..PI for you).
- `is_on_floor()` / `is_on_wall()` / `is_on_ceiling()` exist just like in 2D, but they rely on `up_direction`.

## Third-person camera with SpringArm3D

`SpringArm3D` shoots a raycast from the body toward the camera; if it hits a wall it "retracts" the arm, so the camera never clips through walls — place the `Camera3D` as a child of the SpringArm3D.

```gdscript
extends SpringArm3D

@export var mouse_sensitivity: float = 0.005
var pitch: float = 0.0

func _ready() -> void:
	Input.mouse_mode = Input.MOUSE_MODE_CAPTURED
	spring_length = 4.0          # camera distance from the body

func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseMotion:
		rotate_y(-event.relative.x * mouse_sensitivity)            # turn left/right
		pitch = clamp(pitch - event.relative.y * mouse_sensitivity, -1.2, 0.5)
		rotation.x = pitch                                         # look up/down
```

First-person: drop the SpringArm and put the `Camera3D` directly at the character's head level, then rotate the camera (yaw on the body, pitch on the camera).

## Collision: layer / mask (exactly the same concept as 2D)

A `CollisionShape3D` must be a child of a body. `collision_layer` = "which layer am I", `collision_mask` = "which layers do I collide with" — identical to 2D in every way, just with shapes like `BoxShape3D` / `SphereShape3D` / `CapsuleShape3D`.

`Area3D` detects entering/leaving a zone (it does not block movement) — connect the `body_entered` / `area_entered` signals just like `Area2D` (see Signals).

## RayCast3D basics

```gdscript
@onready var ray: RayCast3D = $RayCast3D

func _physics_process(_delta: float) -> void:
	ray.target_position = Vector3(0, -2, 0)   # shoot 2 meters downward (local space)
	if ray.is_colliding():
		var hit: Object = ray.get_collider()
		var point: Vector3 = ray.get_collision_point()
		var normal: Vector3 = ray.get_collision_normal()
		print("hit ", hit, " at ", point)
```

Commonly used for ground checks, detecting objects ahead, and aim lines. Set `enabled = true` in the Inspector and the RayCast3D updates itself every frame.

## See also
- **3D Materials and Lighting** — once you can move around, you need materials and lights before you can actually "see" the 3D scene
- **2D Movement** — compare with the CharacterBody2D you already know to clearly see the Vector2/Vector3 differences
- **Input Handling** — `Input.get_vector()` / the action map are used by both 2D and 3D
- **Signals** — `Area3D.body_entered` connects just like Area2D
- **Node and Scene Model** — the node tree + scene instancing concept is the same in both 2D and 3D
- **Godot Foundation** — the hub gathering all Godot knowledge
