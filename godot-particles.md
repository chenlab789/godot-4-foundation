# Particles in Godot 4.x: GPUParticles (fast, many) vs CPUParticles (fallback), tuned via ParticleProcessMaterial, with one-shot explosions that auto-free

In Godot 4.x, **GPUParticles2D/3D** are the primary particle nodes — they run on the GPU, so you can emit tens of thousands of particles and still stay smooth. **CPUParticles2D/3D** are the fallback for platforms where GPU compute isn't supported (old web targets, low-end mobile) or cases where the GPU is the bottleneck. Both are tuned through a **ParticleProcessMaterial** (emission shape, gravity, velocity, scale/color over lifetime, spread). Explosions are done with `one_shot=true` + `explosiveness=1.0`, and then you let the node free itself once it's finished.

## GPUParticles vs CPUParticles — which one?

- **GPUParticles2D/3D** — the default. Particles are processed in parallel on the GPU, so it stays fast even with a high `amount`. **It requires a ParticleProcessMaterial** to do anything (no material = particles don't move). It also supports **sub-emitters**, where a particle can emit more particles.
- **CPUParticles2D/3D** — nearly identical feature set, but computed on the CPU. Use it when the target has no GPU compute (some HTML5 builds, old GLES2), when you want easier debugging, or for small particle counts where the GPU is the bottleneck. You can **convert back and forth** from the toolbar (`Convert to CPUParticles2D` / `Convert to GPUParticles2D`).

> Default to GPUParticles until you hit a platform where it won't run, then convert to CPU.

## Key properties (node)

- `emitting` (bool) — turns emission on/off. Setting it `false` then `true` restarts emission.
- `one_shot` (bool) — emits once and then stops. **The `finished` signal only fires when `one_shot=true`** → use it for explosions/bursts.
- `amount` (int) — maximum number of particles alive at once (default 8).
- `lifetime` (float) — how many seconds a particle lives before dying (default 1.0).
- `explosiveness` (float 0–1) — 0 = emit steadily over time (streams, smoke), 1 = emit everything in one burst (explosion).
- `restart()` — resets and starts emitting again from the beginning.
- `texture` / draw pass (3D `draw_pass_1`) — the particle image; supports **flipbooks** (spritesheets) for smoke/fire via a CanvasItemMaterial with Particle Animation enabled and the H/V Frames set.

## ParticleProcessMaterial — set up in code

```gdscript
var mat := ParticleProcessMaterial.new()

# direction + spread
mat.direction = Vector3(0, -1, 0)   # shoot upward (negative y = up in 2D)
mat.spread = 45.0                   # spread in degrees around direction (180 = all directions)

# initial velocity (randomized within a range)
mat.initial_velocity_min = 150.0
mat.initial_velocity_max = 300.0

# gravity + damping
mat.gravity = Vector3(0, 200, 0)    # 2D: positive y = falls down
mat.damping_min = 5.0
mat.damping_max = 10.0

# emission shape — emit from a point/box/sphere/ring
mat.emission_shape = ParticleProcessMaterial.EMISSION_SHAPE_SPHERE
mat.emission_sphere_radius = 50.0
```

### scale + color over lifetime

```gdscript
# scale over age: born small, peaks mid-life, shrinks to 0 at death
var curve := Curve.new()
curve.add_point(Vector2(0.0, 0.8))
curve.add_point(Vector2(0.3, 1.0))
curve.add_point(Vector2(1.0, 0.0))
var ct := CurveTexture.new()
ct.curve = curve
mat.scale_curve = ct

# fire color ramp: white -> orange -> faded red -> transparent (fade out)
var grad := Gradient.new()
grad.offsets = PackedFloat32Array([0.0, 0.2, 0.6, 1.0])
grad.colors = PackedColorArray([
    Color(1, 1, 1, 1), Color(1, 0.7, 0.1, 1),
    Color(1, 0.3, 0, 0.5), Color(0.5, 0.1, 0, 0)
])
var gt := GradientTexture1D.new()
gt.gradient = grad
mat.color_ramp = gt
```

## Pattern: a one-shot explosion that frees itself when done

Spawn an explosion particle at a position, then wire `finished` → `queue_free` so it destroys itself automatically (no leftover nodes lingering in the scene):

```gdscript
func spawn_explosion(world_pos: Vector2) -> void:
    var p := GPUParticles2D.new()
    p.amount = 30
    p.lifetime = 0.5
    p.one_shot = true          # emit once → finished will fire
    p.explosiveness = 1.0      # all at once, in a single burst
    p.global_position = world_pos

    var mat := ParticleProcessMaterial.new()
    mat.direction = Vector3(0, -1, 0)
    mat.spread = 180.0         # explode in all directions
    mat.initial_velocity_min = 150.0
    mat.initial_velocity_max = 300.0
    mat.gravity = Vector3(0, 200, 0)
    p.process_material = mat
    # p.texture = preload("res://vfx/spark.png")  # set the particle image

    get_tree().current_scene.add_child(p)
    p.finished.connect(p.queue_free)  # one_shot done → free itself
    p.emitting = true
```

> When things spawn and die frequently (bullet impacts, enemy deaths), calling `new()` + `queue_free()` every time creates garbage. For very frequent explosions, keep a pre-built particle scene in an **object pool** and reuse it with `restart()` + `emitting=true` instead of constructing a new one (see Object Pooling).

## Sub-emitter — particles that emit more particles

Make each parent particle spawn child particles when it dies/collides (e.g. a firework that bursts into sparks):

```gdscript
var sub := GPUParticles2D.new()
sub.amount = 4
sub.lifetime = 0.3
sub.explosiveness = 1.0
sub.emitting = false                 # a sub-emitter must not emit on its own
sub.process_material = ParticleProcessMaterial.new()
add_child(sub)

var pmat: ParticleProcessMaterial = fire.process_material
pmat.sub_emitter_mode = ParticleProcessMaterial.SUB_EMITTER_AT_END  # emit children when the parent dies
fire.sub_emitter = fire.get_path_to(sub)
```

## Sources

- https://docs.godotengine.org/en/stable/tutorials/2d/particle_systems_2d.html — official: GPUParticles2D vs CPUParticles2D, one_shot/explosiveness/lifetime, flipbook texture, convert node
- https://godot-mcp.abyo.net/guides/godot4-particles — full guide: setting up ParticleProcessMaterial in code (emission shape/curve/gradient), one-shot auto-free, sub-emitter
- https://uhiyama-lab.com/en/notes/godot/gpu-particles2d-effects/ — building explosion/smoke/magic with GPUParticles2D
- https://christinec-dev.medium.com/learn-godot-4-by-making-a-2d-platformer-part-23-particle-effects-10473e650aa7 — particle effects in a real 2D platformer game
- https://trinovantes.github.io/godot-docs/tutorials/2d/particle_process_material_2d.html — detailed ParticleProcessMaterial parameters

## See also

- **Object Pooling** — particles that spawn and die often should be pooled and reused with `restart()` instead of `new()`/`queue_free()` to avoid garbage
- **Signals** — `finished` is a Callable signal (fires only on one_shot) → connect it to `queue_free`
- **Custom Resources** — ParticleProcessMaterial / CurveTexture / GradientTexture1D are Resources you can assign
- **Game Juice** — particles are the main tool for juice (explosions, sparks, hit feedback)
- **Shaders Intro** — advanced particles write their own shader (process/draw) instead of the ready-made ParticleProcessMaterial
