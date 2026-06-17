# Game juice in Godot 4 = respond to every action, slightly exaggerated — a full hit-reaction kit (flash + squash + hit stop + screen shake) built with create_tween()

**Game juice / game feel** = making a game "feel good" by responding to every player input with a cascade of effects (shake, bounce, flash, sound, particles) even though the game logic doesn't change. The concept comes from the GDC talk **"Juice It or Lose It"** (Martin Jonasson & Petri Purho, 2012) — "a juicy game feels alive and responds to everything you do · tons of cascading action and response for minimal user input". Three core principles: **(1) feedback for every action** (no action is silent) · **(2) anticipation + follow-through** (wind back slightly before a hit, then swing past the target) · **(3) slightly exaggerated** (overshoot with ease curves like TRANS_BACK/ELASTIC). In Godot 4 you can do almost all of it with `create_tween()` + `Engine.time_scale` + camera shake, no plugins required.

## 1. Screen shake — trauma-based (shakes, then settles)

Don't shake for a flat duration. Use **trauma** (0–1) that accumulates when you get hit and decays over time; the actual intensity = `trauma²` (or ³) so the shake hits hard at the start and fades smoothly. Use `FastNoiseLite` instead of `randf()` because continuous noise = smooth, non-jittery shake.

```gdscript
# ShakeCamera2D.gd — attach to a Camera2D
extends Camera2D

@export var decay: float = 0.8           # trauma lost per second
@export var max_offset := Vector2(28, 20)
@export var max_roll: float = 0.08

var trauma: float = 0.0
var _trauma_power: int = 2               # 2 or 3 — higher = sharper kick at the start
var _noise := FastNoiseLite.new()
var _t: float = 0.0

func _ready() -> void:
	_noise.seed = randi()
	_noise.frequency = 0.5

func add_trauma(amount: float) -> void:
	trauma = minf(trauma + amount, 1.0)

func _process(delta: float) -> void:
	if trauma > 0.0:
		trauma = maxf(trauma - decay * delta, 0.0)
		_t += delta * 60.0
		var amount := pow(trauma, _trauma_power)
		rotation = max_roll * amount * _noise.get_noise_2d(0.0, _t)
		offset.x = max_offset.x * amount * _noise.get_noise_2d(100.0, _t)
		offset.y = max_offset.y * amount * _noise.get_noise_2d(200.0, _t)
	else:
		offset = Vector2.ZERO
		rotation = 0.0
```

Call `camera.add_trauma(0.5)` when hit, `0.9` on an explosion.

## 2. Hit stop / freeze frame — pause time for a split second

Freezing the game for a brief instant on impact makes hits "feel heavy". Use `Engine.time_scale`, drop it near 0, then restore it. **Important: count the restore time using real time**, because `await get_tree().create_timer()` gets divided by time_scale — so you must enable real-time counting (the timer's `ignore_time_scale` parameter).

```gdscript
# put this in an autoload "Juice" so you can call it from anywhere
func hit_stop(duration: float = 0.08, scale: float = 0.05) -> void:
	Engine.time_scale = scale
	# 2nd param (process_always)=true, 3rd param (ignore_time_scale)=true
	# makes the timer count in real time, not divided by time_scale
	await get_tree().create_timer(duration, true, false, true).timeout
	Engine.time_scale = 1.0
```

(Alternative: `get_tree().paused = true` then unpause — but time_scale feels softer because everything still moves slowly instead of stopping dead.)

## 3. Tween juice — squash & stretch / pop / flash

The heart of it is `create_tween()` + `set_ease()` + `set_trans()`. The curves that give "juiciness":
- **TRANS_BACK + EASE_OUT** — overshoots past the target then pulls back (a prominent pop)
- **TRANS_ELASTIC + EASE_OUT** — spring wobble (the most exaggerated)
- **TRANS_SINE / TRANS_CUBIC** — generally soft

```gdscript
# pop on spawn/pickup — bounce from 0, overshoot big, settle back to 1.0
func pop_in(node: Node2D) -> void:
	node.scale = Vector2.ZERO
	var t := node.create_tween()
	t.tween_property(node, "scale", Vector2.ONE, 0.35) \
		.set_ease(Tween.EASE_OUT).set_trans(Tween.TRANS_BACK)

# squash & stretch on jump/land (parallel = squash one axis, stretch the other)
func squash(node: Node2D, amount: float = 0.3, dur: float = 0.12) -> void:
	var t := node.create_tween().set_parallel(true)
	t.tween_property(node, "scale:x", 1.0 + amount, dur) \
		.set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_OUT)
	t.tween_property(node, "scale:y", 1.0 - amount, dur) \
		.set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_OUT)
	# return to original shape (chained after the parallel block closes)
	t.chain().tween_property(node, "scale", Vector2.ONE, dur * 1.5) \
		.set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)

# white flash on hit — modulate to white then fade back (simplest, no shader needed)
func flash_white(node: CanvasItem, dur: float = 0.08) -> void:
	node.modulate = Color(6, 6, 6)        # >1 = blown-out white (HDR-ish)
	node.create_tween().tween_property(node, "modulate", Color.WHITE, dur)
```

> Shader-based flash (nicer): apply a `ShaderMaterial` and tween a `flash_amount` uniform from 1.0→0.0 via `material.set_shader_parameter()` — it keeps the original colors and lerps toward white, which is better than modulate, which swallows the original color. See Shaders Intro.

## 4. Combined hit-reaction kit — fire every effect in one call

This is the "juiciness" that cascades: get hit → flash + squash + hit stop + screen shake + particles + sound, all at once.

```gdscript
# Enemy.gd — call take_hit(dmg, knock_dir) when hit
extends CharacterBody2D

@export var shake_camera: NodePath
@onready var sprite: Sprite2D = $Sprite2D
@onready var hit_particles: GPUParticles2D = $HitParticles
@onready var hit_sfx: AudioStreamPlayer2D = $HitSFX

func take_hit(dmg: int, knock_dir: Vector2) -> void:
	# 1) white flash
	sprite.modulate = Color(6, 6, 6)
	create_tween().tween_property(sprite, "modulate", Color.WHITE, 0.1)

	# 2) squash (bounce on hit)
	var st := create_tween().set_parallel(true)
	st.tween_property(sprite, "scale:x", 1.3, 0.06).set_ease(Tween.EASE_OUT)
	st.tween_property(sprite, "scale:y", 0.7, 0.06).set_ease(Tween.EASE_OUT)
	st.chain().tween_property(sprite, "scale", Vector2.ONE, 0.18) \
		.set_trans(Tween.TRANS_ELASTIC).set_ease(Tween.EASE_OUT)

	# 3) knockback
	velocity = knock_dir.normalized() * 320.0

	# 4) particles + sound
	hit_particles.restart()
	hit_sfx.pitch_scale = randf_range(0.9, 1.1)   # randomize pitch so the sound doesn't get repetitive
	hit_sfx.play()

	# 5) screen shake (scales with dmg)
	var cam := get_node_or_null(shake_camera)
	if cam and cam.has_method("add_trauma"):
		cam.add_trauma(clampf(0.25 + dmg * 0.03, 0.0, 1.0))

	# 6) hit stop (calls the autoload Juice from section 2)
	Juice.hit_stop(0.06, 0.05)
```

## 5. Damage number popup

A damage number that pops up, floats, and fades = feedback for "you hit it, for this much". Spawn a `Label` that floats up and fades out.

```gdscript
# DamageNumber.gd (root = Label) — call DamageNumber.spawn(parent, pos, 42)
extends Label

static func spawn(parent: Node, world_pos: Vector2, value: int) -> void:
	var lbl := preload("res://ui/DamageNumber.tscn").instantiate()
	parent.add_child(lbl)
	lbl.global_position = world_pos
	lbl.text = str(value)
	lbl._float_away()

func _float_away() -> void:
	var rise := global_position + Vector2(randf_range(-12, 12), -40)
	var t := create_tween().set_parallel(true)
	# float up with ease out (fast at first, slow at the end)
	t.tween_property(self, "global_position", rise, 0.6) \
		.set_trans(Tween.TRANS_QUAD).set_ease(Tween.EASE_OUT)
	# pop the size on spawn
	scale = Vector2.ZERO
	t.tween_property(self, "scale", Vector2.ONE, 0.2) \
		.set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)
	# fade out near the end, then free it
	t.chain().tween_property(self, "modulate:a", 0.0, 0.3)
	t.chain().tween_callback(queue_free)
```

## 6. Camera punch / zoom

Punch the camera zoom in slightly on a big impact (e.g. a boss dies) then ease it back:

```gdscript
func camera_punch(cam: Camera2D, strength: float = 0.08, dur: float = 0.12) -> void:
	var base := cam.zoom
	var t := cam.create_tween()
	t.tween_property(cam, "zoom", base * (1.0 + strength), dur * 0.4) \
		.set_ease(Tween.EASE_OUT)
	t.tween_property(cam, "zoom", base, dur) \
		.set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)
```

It's recommended to bundle hit_stop + add_trauma + flash + punch into an **autoload `Juice`** you can call in a single line from any scene — a pattern the Godot community uses often ("game feel autoload": hit stop + screen flash + camera impulse in one call).

## Sources
- https://www.youtube.com/watch?v=Fy0aCDmgnxg (Juice It or Lose It — Martin Jonasson & Petri Purho, GDC 2012)
- https://kidscancode.org/godot_recipes/4.x/2d/screen_shake/index.html (trauma-based screen shake, Godot 4)
- https://streamline-creations.itch.io/game-feel-pack-hitstopscreenshake-juice-for-godot-4 (Game Feel Pack: hitstop + shake)
- https://moonjump.com/forum/game-dev/wrote-a-game-feel-autoload-for-godot-4-hit-stop-screen-flash-and-camera-impulse-in-one-call-9b2c84 (game feel autoload pattern)
- https://roblog.co.uk/2024/03/juicy-games/ (summary of juiciness principles from the talk)

## See also
- **Camera & Viewport** — the screen shake + camera punch/zoom here all touch Camera2D directly; the camera fundamentals live in that atom
- **Particles** — a particle burst on impact is one part of the section 4 hit-reaction cascade
- **Audio** — sound + randomized pitch_scale to avoid repetition is the audio layer of juice feedback
- **Shaders Intro** — a shader-based white flash (set_shader_parameter) beats modulate because it doesn't swallow the sprite's original color
- **Autoload Singleton** — bundle hit_stop/add_trauma/flash into an autoload "Juice" to call in one line from every scene
- **GDScript Essentials** — create_tween() + set_ease/set_trans are the main tools of juice throughout this file
