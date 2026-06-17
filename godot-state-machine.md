# A Finite State Machine splits character behavior into states (IDLE/RUN/ATTACK/DEAD) to avoid if-else spaghetti — do it either with enum+match or node-based

A **Finite State Machine (FSM)** is a pattern that splits a character's behavior (player/enemy/boss) into "states", where at any given moment it's in exactly one state, with rules for transitioning between them. You use it to keep `_physics_process` from ballooning into 10 layers of nested if-else that you can't read or debug.

## Why an FSM

Without an FSM, character code turns into spaghetti like this: `if is_attacking and not is_hurt and not is_dead and is_on_floor and ...` — flags everywhere, logic colliding. An FSM enforces "you're in exactly one state right now" → each state's logic is cleanly separated, and adding a new state doesn't disturb the old ones.

There are two main styles: **enum + match** (lightweight, good for simple characters) and **node-based** (each state is a separate node/script, good for complex bosses/AI where you can reuse states).

## Style 1: enum + match (lightweight, quick to build)

States are an `enum`, you switch by changing a variable, and the logic lives in a `match` inside `_physics_process`:

```gdscript
extends CharacterBody2D

enum State { IDLE, RUN, JUMP, ATTACK, HURT, DEAD }

@export var speed: float = 300.0
@export var jump_force: float = 600.0
const GRAVITY := 980.0

var state: State = State.IDLE
@onready var anim: AnimationPlayer = $AnimationPlayer

func _physics_process(delta: float) -> void:
    if state != State.DEAD:
        velocity.y += GRAVITY * delta

    match state:
        State.IDLE:
            _state_idle()
        State.RUN:
            _state_run()
        State.JUMP:
            _state_jump()
        State.ATTACK:
            _state_attack()
        State.HURT:
            pass   # wait for the animation to finish, then signal back
        State.DEAD:
            velocity = Vector2.ZERO

    move_and_slide()   # Godot 4: takes no argument

# change state in one place → you can put all the enter logic here
func change_state(new_state: State) -> void:
    if state == new_state:
        return
    state = new_state
    match new_state:               # the "enter" of each state
        State.IDLE:   anim.play("idle")
        State.RUN:    anim.play("run")
        State.JUMP:   velocity.y = -jump_force; anim.play("jump")
        State.ATTACK: anim.play("attack")
        State.HURT:   anim.play("hurt")
        State.DEAD:   anim.play("die")

func _state_idle() -> void:
    var dir := Input.get_axis("ui_left", "ui_right")
    velocity.x = 0
    if dir != 0:
        change_state(State.RUN)
    elif Input.is_action_just_pressed("jump"):
        change_state(State.JUMP)

func _state_run() -> void:
    var dir := Input.get_axis("ui_left", "ui_right")
    velocity.x = dir * speed
    if dir == 0:
        change_state(State.IDLE)

func _state_jump() -> void:
    var dir := Input.get_axis("ui_left", "ui_right")
    velocity.x = dir * speed
    if is_on_floor():
        change_state(State.IDLE)

func _state_attack() -> void:
    velocity.x = 0   # when the attack ends, let an animation signal call change_state(IDLE)

func take_damage(amount: int) -> void:
    if state == State.DEAD:
        return
    hp -= amount
    change_state(State.DEAD if hp <= 0 else State.HURT)
```

> Pattern: separate the "enter logic" (done once when entering a state — play an animation, set velocity) into `change_state()`, and the "update logic" (done every frame) into `_state_xxx()`.

## Style 2: node-based (each state = a node + script)

Good for complex AI/bosses. The tree: a `StateMachine` (parent node) has each state as a child (`Idle`, `Run`, `Attack`...), and each state has `enter()` / `exit()` / `update(delta)`. The StateMachine holds the current state and delegates `_physics_process` down to it.

```gdscript
# State.gd — the base class for every state
class_name State
extends Node

# the owner of the state (the character) — set by the StateMachine
var actor: CharacterBody2D

func enter() -> void: pass
func exit() -> void: pass
func update(delta: float) -> void: pass
func physics_update(delta: float) -> void: pass

# return the name of the next state (String) if transitioning, return "" to stay put
func get_transition() -> String:
    return ""
```

```gdscript
# StateMachine.gd — the parent node, holds the current state and delegates
class_name StateMachine
extends Node

@export var initial_state: String = "Idle"
var states: Dictionary = {}          # name(lower) -> State node
var current: State

func _ready() -> void:
    var actor := get_parent() as CharacterBody2D
    for child in get_children():
        if child is State:
            states[child.name.to_lower()] = child
            child.actor = actor
    current = states[initial_state.to_lower()]
    current.enter()

func _physics_process(delta: float) -> void:
    current.physics_update(delta)
    var next := current.get_transition()
    if next != "":
        transition_to(next)

func transition_to(state_name: String) -> void:
    var key := state_name.to_lower()
    if not states.has(key) or states[key] == current:
        return
    current.exit()
    current = states[key]
    current.enter()
```

```gdscript
# Idle.gd — an example child state (hung as a child of the StateMachine)
extends State

func enter() -> void:
    actor.velocity.x = 0
    actor.get_node("AnimationPlayer").play("idle")

func get_transition() -> String:
    if Input.get_axis("ui_left", "ui_right") != 0:
        return "Run"
    if Input.is_action_just_pressed("jump"):
        return "Jump"
    return ""
```

Advantages of node-based: each state lives in its own file (open one at a time without confusion), you can reuse states across characters, and you can see in the editor tree exactly which states exist.

## Boss phase transitions (swap the "set of states" by HP threshold)

A multi-phase boss = add a "phase" layer on top of the states. When HP crosses a threshold, swap the behavior set (e.g. unlock new moves, speed up, change the state pattern):

```gdscript
extends CharacterBody2D

enum Phase { ONE, TWO, THREE }
var phase: Phase = Phase.ONE
@export var max_hp: int = 1000
var hp: int

@onready var sm: StateMachine = $StateMachine

func _ready() -> void:
    hp = max_hp

func take_damage(amount: int) -> void:
    hp = max(0, hp - amount)
    _check_phase()
    if hp == 0:
        sm.transition_to("Dead")

func _check_phase() -> void:
    var ratio := float(hp) / float(max_hp)
    if ratio <= 0.33 and phase != Phase.THREE:
        _enter_phase(Phase.THREE)
    elif ratio <= 0.66 and phase == Phase.ONE:
        _enter_phase(Phase.TWO)

func _enter_phase(new_phase: Phase) -> void:
    phase = new_phase
    match new_phase:
        Phase.TWO:
            sm.transition_to("Enrage")    # enter a new move when the phase changes
        Phase.THREE:
            sm.transition_to("Desperate")
    phase_changed.emit(new_phase)         # signal up to notify UI/SFX

signal phase_changed(phase: Phase)
```

> Boss pattern: the phase controls "the set of allowed states/moves" and the stats (speed/damage), while the FSM controls "which move it's doing right now" — two separate layers that don't collide.

## See also
- **Node & Scene model** — StateMachine + State are child nodes following the composition principle there; read it first if you don't yet understand the node tree
- **GDScript essentials** — `enum` + `match` are the basis of the enum-style FSM; details on match/enum there
- **Signals** — state/phase changes usually emit a signal (`phase_changed`) to notify the outside; follow it for the signal-up story
- **Input handling** — `get_transition()` reads Input to decide a transition; follow it to read input in the right place
- **2D animation** — each state usually `play()`s its own animation; follow it for the AnimationPlayer story
- **Foundation** — the hub gathering all Godot atoms
