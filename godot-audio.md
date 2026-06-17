# Audio in Godot 4.x: AudioStreamPlayer + Volume via Audio Buses + an AudioManager Autoload Pool to Keep SFX From Cutting Each Other Off

Godot 4.x's audio system revolves around the **AudioStreamPlayer** family of nodes (which send sound into a **bus**) plus the **Audio** panel that groups volume/effects. You drop a sound file into `stream`, call `play()`/`stop()`, and adjust volume in **dB** through the `AudioServer`. In real projects you usually build an **AudioManager autoload** that pools several players to keep SFX from cutting each other off during rapid fire.

## Choosing the right node

- **AudioStreamPlayer** — non-positional sound. Use it for **BGM/music**, UI sounds (button clicks), and global SFX where it doesn't matter where in the world they come from.
- **AudioStreamPlayer2D** — positional 2D. The sound pans left/right and fades with distance from the camera (attenuation). Use it for in-world 2D sounds like footsteps, bullets, an enemy attacking.
- **AudioStreamPlayer3D** — fully positional 3D + **attenuation** by distance + Doppler. Use it in 3D games so a sound's volume reflects whether the source is near/far and which direction it is from the listener (Camera3D / AudioListener3D).

> Rule of thumb: music/UI use the plain player; anything that "originates somewhere in the world" uses 2D/3D so the engine handles panning + distance for you.

## Key properties + signals

```gdscript
@onready var sfx: AudioStreamPlayer = $SFX

func _ready() -> void:
    sfx.stream = preload("res://sfx/hit.ogg")  # the sound file (.ogg / .wav / .mp3)
    sfx.bus = "SFX"                             # send into the bus named "SFX"
    # sfx.autoplay = true                       # play immediately on entering the tree
    sfx.finished.connect(_on_finished)          # signal is a Callable (Godot 4)

func _on_finished() -> void:
    print("the sound finished playing")

func bang() -> void:
    sfx.play()        # start playing (can take a from_position argument in seconds)
    # sfx.stop()      # stop midway
    # sfx.playing     # bool, is it currently playing
```

- The `finished` signal fires when a sound finishes on its own (it does not fire if you set looping in the import).
- `stream` is the audio resource — you can swap it at runtime and then `play()`.

## Audio Bus — grouping volume

Open the **Audio** panel at the bottom of the editor (or Project Settings > Audio) and add buses: typically keep **Master** (it's there by default), then add **Music** and **SFX** routed into Master. Set each player's `bus` to match → control a whole group's volume at once, and you can attach **effects** (Reverb, Compressor, Limiter, EQ) per bus.

Adjust at runtime through the `AudioServer` — volume is in **dB** (0 dB = full volume, -80 = nearly silent):

```gdscript
# slider 0.0–1.0 → dB (use linear_to_db because human hearing is logarithmic)
func set_bus_volume(bus_name: String, linear: float) -> void:
    var idx := AudioServer.get_bus_index(bus_name)
    AudioServer.set_bus_volume_db(idx, linear_to_db(linear))

func get_bus_volume(bus_name: String) -> float:
    var idx := AudioServer.get_bus_index(bus_name)
    return db_to_linear(AudioServer.get_bus_volume_db(idx))

func mute(bus_name: String, on: bool) -> void:
    var idx := AudioServer.get_bus_index(bus_name)
    AudioServer.set_bus_mute(idx, on)
```

- Wire the volume sliders in your options menu to `set_bus_volume("Music", value)` / `("SFX", value)`.
- `linear_to_db()` / `db_to_linear()` convert back and forth — store the linear value in the save file, it's easier to read.

### Ducking (lowering the music while someone speaks)

Done purely through a bus effect: put an **AudioEffectCompressor** on the **Music** bus and set its `Sidechain` to point at the **Voice** bus. When voice plays loudly on the Voice bus, the compressor ducks the music automatically — no code needed, just configured in the Audio panel.

## AudioStreamRandomizer — avoiding repetitive sounds

`AudioStreamRandomizer` is a special stream that **randomly picks a sound from a list** + randomizes pitch/volume slightly on each play. It's great for frequently-played sounds (footsteps, sword swings, gunshots) so they don't sound identical every time. Drop an `AudioStreamRandomizer` into a player's `stream` and add multiple sounds to it.

## Pattern: AudioManager autoload (a pool to keep SFX from cutting each other off)

The classic problem: if a sound is tied to an enemy's node, then when the enemy dies and is `queue_free()`'d the sound gets cut off mid-play. Fix it with an **autoload singleton** that pools players centrally — anyone who wants to play a sound calls in, and a free player gets picked up to handle it:

```gdscript
# AudioManager.gd  →  set as an Autoload named "AudioManager"
extends Node

const NUM_PLAYERS := 8

var _available: Array[AudioStreamPlayer] = []  # free players
var _queue: Array[AudioStream] = []            # queue of sounds waiting to play

func _ready() -> void:
    for i in NUM_PLAYERS:
        var p := AudioStreamPlayer.new()
        p.bus = "SFX"
        add_child(p)
        p.finished.connect(_on_finished.bind(p))  # bind the player back in
        _available.append(p)

func _on_finished(p: AudioStreamPlayer) -> void:
    _available.append(p)  # finished playing, return it to the pool

func play_sfx(stream: AudioStream) -> void:
    _queue.append(stream)

func _process(_delta: float) -> void:
    if _queue.is_empty() or _available.is_empty():
        return
    var p := _available.pop_front()
    p.stream = _queue.pop_front()
    p.play()
```

Call it from anywhere: `AudioManager.play_sfx(preload("res://sfx/coin.ogg"))`. Fire off 10 sounds at once and they won't cut each other off (until you exceed the 8 players, after which they queue).

### BGM as a separate player (with cross-fade)

Background music should be a standalone `AudioStreamPlayer` inside the AudioManager (bus = "Music"), changed by assigning a new `stream` and calling `play()`. To fade, use a `Tween` to ramp `volume_db`, or `AudioServer.set_bus_volume_db`.

## Sources

- https://docs.godotengine.org/en/stable/tutorials/audio/audio_streams.html — official: how AudioStreamPlayer 2D/3D differ + AudioStreamRandomizer + reverb/Doppler bus
- https://kidscancode.org/godot_recipes/4.x/audio/audio_manager/index.html — Godot 4 Recipes: the full AudioManager autoload pool (the source of this pattern)
- https://docs.godotengine.org/en/stable/tutorials/audio/audio_buses.html — official: Audio buses, effects, sidechain compressor (ducking)
- https://gamedevartisan.com/tutorials/godot-fundamentals/audio-and-ui-controls — wiring a UI slider to bus volume (Master/Music/SFX)
- https://uhiyama-lab.com/en/notes/godot/godot-audio-management-basics-audiostreamplayer-audiobus/ — basic AudioStreamPlayer + bus + linear_to_db

## See also

- **Autoload Singleton** — AudioManager is an autoload singleton; the lifecycle/global-access pattern lives there
- **Signals** — `finished` is a Callable signal; `.connect()` / `.bind()` are used inside the pool
- **Object Pooling** — pooling players to keep SFX from cutting off is the same principle as pooling objects in general
- **Saving and Loading** — store each bus's volume (linear) in the save file from the options menu
- **UI Control** — the audio sliders in options are Control nodes wired into set_bus_volume
