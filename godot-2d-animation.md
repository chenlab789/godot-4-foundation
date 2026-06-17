# 2D Animation in Godot 4.x — pick the right tool for the job among AnimatedSprite2D / AnimationPlayer / AnimationTree / Tween

# 2D Animation — pick the right tool for the job

Godot 4.x offers several ways to do animation, and the trap is that picking the wrong one bloats your work. Here's the summary first, then the details:

| Job | Use |
|-----|-----|
| frame-by-frame sprite sheet (pixel art character) | **AnimatedSprite2D** |
| keyframe any property / cutscene / call a function on a timeline | **AnimationPlayer** |
| a character with many states that need smooth blending | **AnimationTree** (+ AnimationPlayer) |
| bouncy UI / fade / quick throwaway effects written in code | **`create_tween()`** |

## 1. AnimatedSprite2D + SpriteFrames — frame by frame

Good for pixel art drawn as frames (idle = 4 frames, run = 6 frames). Animations are stored in a `SpriteFrames` resource (name the animation + add the frames + set fps per animation).

```gdscript
extends AnimatedSprite2D

func _ready() -> void:
	play("idle")
	animation_finished.connect(_on_finished)

func _on_finished() -> void:
	if animation == "attack":
		play("idle")  # attack done, go back to idle

# change animation by state + face left/right
func update_visual(velocity: Vector2) -> void:
	if velocity.length() > 0.0:
		play("run")
		flip_h = velocity.x < 0.0   # negative = moving left, so flip the sprite
	else:
		play("idle")
```

Key signals: `animation_finished` (fires when a non-looping animation ends), `frame_changed`. Methods: `play()`, `stop()`, `pause()`; properties `animation`, `frame`, `flip_h`, `speed_scale`.

## 2. AnimationPlayer — keyframe any property + call functions

The most powerful tool, usable for 2D/3D/UI alike. It can keyframe **any property**: `position`, `modulate` (color/alpha), `scale`, `rotation`, even values inside sub-resources. It has special tracks:

- **Call Method track** — call a function at a specific moment in time (e.g. spawn a bullet at the frame where the sword swing peaks).
- **Audio track** — play sounds on the timeline.

Good for cutscenes, a death animation that moves several properties at once, anything where timing must be exact. Control it from code:

```gdscript
@onready var anim: AnimationPlayer = $AnimationPlayer

func play_hurt() -> void:
	anim.play("hurt")          # has keyframes for a red modulate flash + a scale pop
	await anim.animation_finished
	anim.play("idle")

func play_intro_backwards() -> void:
	anim.play_backwards("intro")
```

AnimationPlayer can also **drive an AnimatedSprite2D** (by keyframing the `animation`/`frame` property) — some people control the sprite frame through AnimationPlayer to sync it with a hitbox/sound on the same track.

## 3. AnimationTree + State Machine — blend multiple animations

When a character gets complex (idle→walk→run→jump→attack) and you want **smooth transitions / blending by speed**, wrap the AnimationPlayer with an `AnimationTree`. Set the tree mode to `AnimationNodeStateMachine`, then wire the states up as nodes with transitions between them. Or use `AnimationNodeBlendSpace2D` to blend by direction (8-way top-down) from a Vector2.

```gdscript
@onready var tree: AnimationTree = $AnimationTree

func _ready() -> void:
	tree.active = true

func _physics_process(_delta: float) -> void:
	var sm: AnimationNodeStateMachinePlayback = tree.get("parameters/playback")
	# blend the facing direction from the input vector (BlendSpace2D)
	var dir: Vector2 = Input.get_vector("left", "right", "up", "down")
	if dir != Vector2.ZERO:
		tree.set("parameters/Walk/blend_position", dir)
		sm.travel("Walk")   # transition smoothly to the Walk state
	else:
		sm.travel("Idle")
```

`travel()` finds a path through the transitions you've set up (no raw jumps). Access parameters via a path string `"parameters/.../..."`.

## 4. create_tween() — code-driven, quick, throwaway effects

In 4.x a `Tween` is created from code (`create_tween()`), not a node. It's ideal for **short UI/feedback** where you don't want to author an animation resource: button pops, fade in/out, a popup sliding in, a pop when you collect a coin. The tween is one-shot — use it once and discard it.

```gdscript
# pop the scale + fade out when collecting an item
func pop_and_fade() -> void:
	var tw: Tween = create_tween()
	tw.set_parallel(true)  # run the two tracks simultaneously
	tw.tween_property(self, "scale", Vector2(1.4, 1.4), 0.15)
	tw.tween_property(self, "modulate:a", 0.0, 0.3)
	tw.chain().tween_callback(queue_free)  # when done, delete itself

# springy button pop
func bounce_button(btn: Control) -> void:
	var tw: Tween = create_tween().set_trans(Tween.TRANS_ELASTIC).set_ease(Tween.EASE_OUT)
	tw.tween_property(btn, "scale", Vector2.ONE, 0.4).from(Vector2(0.5, 0.5))
```

Main methods: `tween_property()`, `tween_callback()`, `tween_interval()`, `set_parallel()`, `chain()`, `set_trans()`/`set_ease()` (easing curve), `set_loops()`.

## Choosing, summarized

- **pixel sheet frames** → AnimatedSprite2D
- **keyframe a property / cutscene / timed function call** → AnimationPlayer
- **a character with many states that need blending** → AnimationTree (+ AnimationPlayer)
- **UI / fade / throwaway effects in code** → create_tween()

It's not a one-and-done choice — real projects mix them: AnimatedSprite2D shows the player, AnimationTree picks the clip, AnimationPlayer does the cutscene, and Tween handles the UI.

## See also

- **2D Movement** — `flip_h` / choosing the animation based on the CharacterBody2D's `velocity` (run when moving, idle when stopped).
- **State Machine** — an AnimationTree state machine pairs with the character's gameplay state machine (which state → which clip to play).
- **Godot Signals** — `animation_finished` on AnimatedSprite2D/AnimationPlayer is a signal; connect or await it.
- **2D TileMap** — animated scene props (water/fire) are placed over a TileMapLayer with an AnimatedSprite2D.
- **Godot Foundation** — the hub for all Godot knowledge.
