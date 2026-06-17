# Godot 4.x reads input through Input Map + Actions — polling in _physics_process and events in _unhandled_input have distinct jobs

The core idea: **don't hardcode keycodes in your code** — define an "action name" in the Input Map (Project Settings > Input Map), and have your code reference the action name. The single point maps many buttons (keyboard + joypad + mouse) onto one action, so changing the bindings later requires no code changes.

## Input Map (Project Settings > Input Map)

Go to `Project > Project Settings > Input Map` and set up actions like `"move_left"`, `"move_right"`, `"move_up"`, `"move_down"`, `"jump"`, `"fire"`, then bind events to them (the W key, a joypad axis, a mouse button). Each action can have multiple events bound at once — the player can press whichever one.

The default actions Godot provides (`ui_left`, `ui_accept`, `ui_cancel`, etc.) are usable for UI out of the box, but gameplay should define its own separate actions.

## Two ways to read input

### 1) Polling — ask for the current state, in `_physics_process`

Good for **continuous movement** that needs checking every frame (hold to keep walking).

- `Input.is_action_pressed("move_left")` → `bool`, is it held down right now
- `Input.is_action_just_pressed("jump")` → just pressed this frame (edge)
- `Input.is_action_just_released("fire")` → just released this frame
- `Input.get_axis("move_left", "move_right")` → `float` -1.0..1.0 (right minus left, combined for you)
- `Input.get_vector("move_left", "move_right", "move_up", "move_down")` → `Vector2` **normalized**, great for top-down / 8-direction, prevents diagonal movement from being faster than normal

### 2) Event — respond when it happens, via `_input(event)` / `_unhandled_input(event)`

Good for **one-time actions** (fire one shot, jump, open a menu, switch weapons) without polling every frame.

- `event.is_action_pressed("jump")` → pressed this frame
- `event.is_action_released("fire")` → released this frame

**The key difference:**
- `_input(event)` — receives the event **before** every UI/Control
- `_unhandled_input(event)` — receives it **after** the UI has consumed the event → **use this one for gameplay** so game buttons don't fire while the player is typing in a LineEdit field or pressing a menu button
- Call `get_viewport().set_input_as_handled()` to "consume" an event so it isn't passed on

## Example code — top-down movement (get_vector) + jump (event)

```gdscript
extends CharacterBody2D

@export var speed: float = 220.0
@export var jump_force: float = 400.0

func _physics_process(delta: float) -> void:
	# polling: continuous movement — Vector2 normalized to stop diagonals being too fast
	var dir: Vector2 = Input.get_vector("move_left", "move_right", "move_up", "move_down")
	velocity = dir * speed
	move_and_slide()

func _unhandled_input(event: InputEvent) -> void:
	# event: one-time action — received after the UI so it doesn't clash with menus
	if event.is_action_pressed("jump"):
		velocity.y = -jump_force
		get_viewport().set_input_as_handled()
	elif event.is_action_pressed("fire"):
		_shoot()

func _shoot() -> void:
	pass
```

Platformer example (single-axis + just_pressed):

```gdscript
func _physics_process(delta: float) -> void:
	var x: float = Input.get_axis("move_left", "move_right")
	velocity.x = x * speed
	if Input.is_action_just_pressed("jump") and is_on_floor():
		velocity.y = -jump_force
	velocity.y += gravity * delta
	move_and_slide()
```

## mouse / joypad / touch basics

```gdscript
func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseButton and event.pressed:
		if event.button_index == MOUSE_BUTTON_LEFT:
			print("click at ", event.position)
	elif event is InputEventMouseMotion:
		print("mouse moved ", event.relative)
	elif event is InputEventScreenTouch and event.pressed:
		print("touch ", event.position)  # mobile

# the current mouse position (polling)
var mouse_pos: Vector2 = get_global_mouse_position()
# a joypad analog stick can be read via get_vector if you've mapped the axis to an action
```

A joypad's deadzone is set per action in the Input Map (default 0.5) to prevent stick drift.

## See also
- **2D movement** — input feeds into CharacterBody2D.velocity, then move_and_slide; this is the upstream source
- **GDScript essentials** — typed GDScript, @export, _physics_process used in this code
- **Signals** — input is sometimes converted into a signal and broadcast onward instead of called directly
- **Foundation** — the hub gathering Godot 4.x core systems
