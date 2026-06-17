# Signals are Godot's observer pattern — decouple nodes with the rule "call down, signal up" (parents call children directly, children tell parents via signals)

**A signal is Godot's implementation of the observer pattern.** It lets a node "announce that something happened" without needing to know who's listening — the listeners come and `connect` themselves. The result is that nodes are **decoupled**: the node that emits never has to hold a reference to the UI/score/sfx at all.

## Why it beats direct references

If the Player fires and you want to add score + play a sound + update the UI via direct calls, the Player has to hold references to ScoreManager, AudioPlayer, and the HUD all at once → the Player is tightly coupled to those three, and moving/deleting any of them breaks it. Use a signal instead: the Player just does `shot.emit()`, and whoever cares connects to it. The Player knows nobody — you can add/remove listeners freely.

## The golden rule: call down, signal up

The direction of communication on the node tree:

- **Call down (parent → child):** the parent already knows its own children (via `$Child`) and can call their methods directly — no signal needed
- **Signal up (child → parent/outside):** a child **should not know its parent** (otherwise you can't reuse it elsewhere), so the child broadcasts news with a signal and the parent connects to it — the child stays an independent component

```gdscript
# Parent calls child directly (call down) — OK
$AnimationPlayer.play("run")
$HealthComponent.take_damage(10)

# Child tells parent via signal (signal up) — child never references the parent
# (see the declare/emit examples below)
```

## Declare a custom signal

Declare it at the top of the script with the `signal` keyword; you can add typed arguments (Godot 4):

```gdscript
extends Node2D

signal health_changed(new_hp: int, max_hp: int)
signal died
signal item_collected(item_name: String, amount: int)
```

## Emit a signal (Godot 4 style)

Use `.emit()` directly on the signal (not the old `emit_signal("name", ...)`):

```gdscript
var hp: int = 100
var max_hp: int = 100

func take_damage(amount: int) -> void:
    hp = max(0, hp - amount)
    health_changed.emit(hp, max_hp)   # broadcast the news, doesn't care who listens
    if hp == 0:
        died.emit()
```

## Connect (Callable 4.x style)

Use `signal.connect(callable)`, where the callable is a reference to a function (not a string) — autocomplete helps + you get a compile-time error if the name is wrong:

```gdscript
extends CanvasLayer   # HUD

@onready var player := %Player

func _ready() -> void:
    # connect the player's signals to the HUD's methods
    player.health_changed.connect(_on_player_health_changed)
    player.died.connect(_on_player_died)

func _on_player_health_changed(new_hp: int, max_hp: int) -> void:
    %HealthBar.max_value = max_hp
    %HealthBar.value = new_hp

func _on_player_died() -> void:
    %GameOverLabel.show()
```

You can bind extra arguments at connect time with `.bind()` (the bound values are appended after the arguments the signal sends):

```gdscript
# pass the index along when each button is pressed
for i in buttons.size():
    buttons[i].pressed.connect(_on_button_pressed.bind(i))

func _on_button_pressed(index: int) -> void:
    print("pressed button ", index)
```

### Connecting in the editor

Besides code, you can also connect through the editor: select a node → the **Node → Signals** tab → double-click a signal → choose the target node + method name. Godot generates the handler method for you (prefixed `_on_...`). Great for static UI buttons like `pressed`.

## disconnect / is_connected / one-shot

```gdscript
# check before connecting to avoid a duplicate connection
if not player.died.is_connected(_on_player_died):
    player.died.connect(_on_player_died)

# disconnect
player.died.disconnect(_on_player_died)

# one-shot: fires once then auto-disconnects (e.g. an intro that plays once)
boss.entered_arena.connect(_play_intro, CONNECT_ONE_SHOT)

# deferred: run the callback at the end of the frame (safe when modifying the tree during physics)
hurtbox.body_entered.connect(_on_hit, CONNECT_DEFERRED)
```

## When to use a signal vs a direct call

- Use a **direct call** when the caller "owns" the target and definitely knows it (parent calls child, a controller calls its own component) — straightforward and easy to debug
- Use a **signal** when you want decoupling: the sender shouldn't know the receiver, there are multiple/uncertain receivers, or you're communicating upward/across subtrees (events like "died", "item collected", "HP changed")

## See also
- **Node & Scene model** — the node tree + lifecycle that signals operate on (call down/signal up refers to that tree); read it first if the tree still confuses you
- **Autoload singleton** — a global event bus: a single autoload holds central signals that every scene can emit/connect to; follow this when signals travel far across scenes
- **GDScript essentials** — the Callable / lambda you can pass to `.connect()`; first-class functions detailed there
- **State machine** — a state change usually emits a signal to notify the outside (e.g. `state_changed`); follow this when building an FSM
- **Foundation** — the hub gathering all Godot atoms
