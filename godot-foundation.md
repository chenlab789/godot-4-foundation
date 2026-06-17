# Godot 4.x Foundation (hub)

A broad knowledge base for Godot **4.x (4.3+)** that isn't tied to any single game genre — useful for any project. This is your **recall starting point**: open it and jump to whichever atom you need. Every atom contains real, copy-paste-ready GDScript.

> **Engine version:** This material is genuine Godot 4.x — `@export`/`@onready` (with the @), `move_and_slide()` takes no argument (set the `velocity` property first), Callable-style signals (`sig.connect(callable)` / `sig.emit(args)`), `create_tween()`, `TileMapLayer` (not the old `TileMap`), `CharacterBody2D/3D` (not `KinematicBody`). If you find a tutorial using `export var` / `move_and_slide(velocity)`, that's Godot 3 — abandon it.

## Learning path (read in this order if you're starting from zero)
1. **Structure** → Node & Scene model — understand what Node/Scene/instancing are first; everything else builds on this
2. **Language** → GDScript essentials — typed GDScript + `@export`/`@onready` + match/enum
3. **Communication** → Signals — decouple nodes with the observer pattern (call down / signal up)
4. **Input + movement** → Input handling, then 2D movement
5. **Organizing logic** → State machine — to avoid if-else spaghetti
6. Pick up the rest as the work demands (resource, autoload, tilemap, animation, 3D)

## Core engine (works in both 2D and 3D)
- **Node & Scene model** — everything is a Node, a Scene = a tree saved as a reusable `.tscn`, instancing + lifecycle (`_ready`/`_process`/`_physics_process`) — open this when you want to understand the roots of Godot
- **GDScript essentials** — typed GDScript, `@export`/`@onready`, preload vs load, match/enum, gotchas — open this when you're writing code and unsure about syntax/idioms
- **Signals** — observer pattern, custom signals, connect/emit Callable style — open this when nodes need to talk but you don't want to couple them directly
- **State machine** — FSM for player/enemy/boss (enum+match vs node-based) — open this when behavior starts getting complex / you're building a multi-phase boss
- **Input handling** — Input Map, polling vs `_unhandled_input` events — open this when you need to read keyboard/mouse/joypad
- **Custom resource** — `extends Resource` + .tres for data-driven design (item/enemy/skill database) — open this when you want to separate data from code and edit it in the Inspector
- **Autoload singleton** — global state + Event Bus pattern — open this when you need state/signals accessible from anywhere
- **Groups & scene tree** — group broadcasts, pause, scene switching (`change_scene_to_file`) — open this when you need to command many nodes at once / switch levels

## 2D
- **2D movement** — CharacterBody2D + `move_and_slide()`, top-down/platformer, collision layer vs mask, Area2D hitboxes — open this when building 2D characters that move/collide
- **2D tilemap** — TileSet + TileMapLayer, physics/terrain/custom data layers, set_cell at runtime — open this when building levels from tiles
- **2D animation** — AnimatedSprite2D vs AnimationPlayer vs AnimationTree vs tween — open this when you want to animate but don't know which tool to use
- **Camera & viewport** — Camera2D follow/limit/smoothing/zoom, screen shake, SubViewport (minimap/split-screen), CanvasLayer — open this when setting up a camera that follows the character / building a minimap
- **2D lighting** — CanvasModulate + PointLight2D + LightOccluder2D shadows, normal maps, flickering torches — open this when you want a nighttime atmosphere / 2D light and shadow

## 3D (the author focuses on 2D — this is here so you know how it differs)
- **3D basics** — Z/Y axes point up (different from 2D!), CharacterBody3D third-person, Transform3D/Basis/look_at, SpringArm3D — open this when moving to 3D
- **3D materials & lighting** — StandardMaterial3D PBR, Light3D, WorldEnvironment (glow/fog/SSAO), Forward+/Mobile/Compatibility renderers — open this when you want a 3D scene to look good

## Architecture & best practices (from community/docs research)
- **Project architecture** — folder/scene organization, naming, dependency injection via `@export` instead of `get_node("../..")`, scene inheritance — open this when starting a new project / feeling like the structure is a mess
- **Best-practice decisions** — a decision table for "what to choose when" (signal vs ref vs event bus, Resource vs JSON, Scene vs Script) — open this when you're unsure which design direction to take

## Performance
- **Performance optimization** — profile before you optimize, `_process` discipline, reducing draw calls, MultiMeshInstance2D, typed GDScript is faster — open this when the game starts stuttering / fps drops
- **Object pooling** — reuse instances instead of rapid instantiate/queue_free to avoid stutter (bullet/enemy spawners) — open this when firing bullets / spawning frequently causes hitches

## Systems every real game needs
- **Save/load** — `FileAccess` + `user://`, JSON vs ConfigFile vs Resource, the "persist" group pattern — open this when building save/options systems
- **Navigation & pathfinding** — NavigationAgent2D/3D, navmesh, AStarGrid2D and when to use each — open this when enemies need to walk around obstacles
- **Procedural generation** — RandomNumberGenerator + seed (reproducible), FastNoiseLite generating terrain into a TileMapLayer, weighted loot tables — open this when building random maps / drops

## Visual & UI
- **Shaders intro** — canvas_item vs spatial shaders, fragment/uniform, `set_shader_parameter()`, flash/outline/dissolve examples — open this when you want an effect nodes can't produce
- **UI Control** — Control node, anchor/offset, Container auto-layout, Theme, UI signals — open this when building a HUD/menu/health bar

## In the field (pitfalls + tooling)
- **Common pitfalls** — recurring traps (null nodes, queue_free not deleting immediately, duplicate signals, layer vs mask) + a Godot 3→4 breaking-changes table — open this when your code breaks in confusing ways / you're migrating from Godot 3
- **Tooling & ecosystem** — GUT/GdUnit testing, Profiler/Debugger, notable addons (Dialogue Manager/Beehave/Phantom Camera), gitignore, YouTube channels — open this when you want to know the tools/ecosystem around Godot

## Audio / VFX / game feel
- **Audio** — AudioStreamPlayer/2D/3D, audio buses (Master/Music/SFX), ducking, an AudioManager autoload pool — open this when adding SFX/music
- **Particles** — GPUParticles vs CPUParticles, ParticleProcessMaterial, one-shot explosions that auto-free — open this when building explosion/dust/spark effects
- **Game juice** — screen shake (trauma), hit stop, squash & stretch/flash tweens, damage popups — open this when the game feels "flat" and you want it to feel punchy

## Networking & deployment
- **Multiplayer** — the high-level API: `@rpc`, ENetMultiplayerPeer, MultiplayerSpawner/Synchronizer, authority — open this when building multiplayer games
- **Export & deployment** — export templates, shipping to Windows/Web(HTML5)/Android, CLI export, feature tags — open this when you're ready to build the game out for real play

## See also
- Start with **Node & Scene model**, then **GDScript essentials** and **Signals** — the three pillars everything else builds on.
