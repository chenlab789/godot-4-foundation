# Procedural Generation in Godot 4.x with FastNoiseLite + RandomNumberGenerator, Made Reproducible (same seed, same map)

Procedural generation in Godot 4.x revolves around two main classes: **RandomNumberGenerator** (controllable, seedable randomness → reproducible) and **FastNoiseLite** (continuous noise for terrain/heightmaps/caves). The key idea: set the same `seed` → you get the same map every time (debuggable, shareable); don't set one → it's randomized on every run.

## RandomNumberGenerator — randomness with a controllable seed

Godot has a global RNG (you can call `randi()`/`randf()` directly anywhere) and an **instance RNG** (`RandomNumberGenerator.new()`) with its own separate state — the latter is better for procgen because its seed is independent of the global stream and won't get disturbed by other code.

```gdscript
var rng := RandomNumberGenerator.new()

func _ready() -> void:
    # Set a fixed seed → reproducible (same seed = exactly the same random sequence)
    rng.seed = 12345
    # Or re-randomize the seed every run:  rng.randomize()

    var i: int = rng.randi()                 # full-range uint32
    var i2: int = rng.randi_range(1, 6)      # int, inclusive on both ends (a die roll)
    var f: float = rng.randf()               # float 0.0..1.0
    var f2: float = rng.randf_range(-10.0, 10.0)  # float within a range
```

- **Global RNG**: `randomize()` (re-seed), `seed = ...`, `randi()`, `randf()`, `randi_range()`, `randf_range()` — callable anywhere, no object needed
- **Instance RNG**: keeps its own `seed` / `state` → ideal for procgen that needs to be reproducible
- The engine uses the **PCG32** algorithm. Caveat: the RNG has no avalanche effect — nearby seeds (e.g. 100 and 101) can produce similar streams. If the seed comes from user input, `hash()` it before assigning.

**Pitfall:** if you want the map to be reproducible (debugging / sharing a seed with a friend) you **must** set the `seed` yourself — if you use `randomize()` or never set a seed, it draws from the time on every run and can't be reproduced.

## FastNoiseLite — continuous noise for terrain

Godot 4 uses **FastNoiseLite** (it replaces Godot 3's old, now-deprecated `OpenSimplexNoise`). `get_noise_2d(x, y)` returns a value in roughly `[-1.0, 1.0]` that's "smooth" — nearby coordinates produce nearby values, which makes it perfect for heightmaps.

```gdscript
var noise := FastNoiseLite.new()

func _ready() -> void:
    noise.seed = 12345                                  # reproducible
    noise.noise_type = FastNoiseLite.TYPE_PERLIN        # or TYPE_SIMPLEX, TYPE_CELLULAR
    noise.frequency = 0.02                              # low = large/smooth features, high = coarse/dense
    noise.fractal_type = FastNoiseLite.FRACTAL_FBM      # stack octaves in a fractal
    noise.fractal_octaves = 4                           # more = more detail

    var h: float = noise.get_noise_2d(10.0, 25.0)       # ~ -1.0..1.0
```

Key properties:
- **noise_type**: `TYPE_PERLIN`, `TYPE_SIMPLEX`, `TYPE_SIMPLEX_SMOOTH`, `TYPE_CELLULAR`, `TYPE_VALUE`, `TYPE_VALUE_CUBIC` (some cellular modes can return values > 1.0)
- **frequency**: controls feature size — low = big smooth mountains, high = dense and jagged
- **fractal_type** + **fractal_octaves**: layer several noise passes (FBM = soft, RIDGED = sharp ridges)
- **seed**: same seed + same params = the same noise field

## Generating terrain into a TileMapLayer by threshold

Tying into TileMap (2D) — map noise values onto tiles: low = water, mid = grass, high = mountain. Use `set_cell()` on a **TileMapLayer** (Godot 4.3+, which replaces the old TileMap layer).

```gdscript
extends TileMapLayer

const WIDTH := 128
const HEIGHT := 128
const SOURCE := 0  # tileset source id

func _ready() -> void:
    var noise := FastNoiseLite.new()
    noise.seed = 12345
    noise.noise_type = FastNoiseLite.TYPE_PERLIN
    noise.frequency = 0.03
    noise.fractal_octaves = 4

    for x in WIDTH:
        for y in HEIGHT:
            var n: float = noise.get_noise_2d(x, y)   # -1..1
            var atlas: Vector2i
            if n < -0.2:
                atlas = Vector2i(0, 0)   # water
            elif n < 0.3:
                atlas = Vector2i(1, 0)   # grass
            else:
                atlas = Vector2i(2, 0)   # mountain
            set_cell(Vector2i(x, y), SOURCE, atlas)
```

You can build a **2D biome system** by using two noise instances with different seeds (temperature + moisture), then mapping the pair of values to a biome — layering differently-seeded noise is the standard pattern.

## Weighted random — drop / loot tables

To roll with weights (rare items come up rarely): accumulate the weights, then compare against `randf_range(0, total)`.

```gdscript
# Higher weight = more frequent
var loot := {"common": 70.0, "rare": 25.0, "legendary": 5.0}

func roll_loot(rng: RandomNumberGenerator) -> String:
    var total: float = 0.0
    for w in loot.values():
        total += w
    var pick: float = rng.randf_range(0.0, total)
    var acc: float = 0.0
    for key in loot:
        acc += loot[key]
        if pick <= acc:
            return key
    return loot.keys()[0]  # fallback
```

## Extra techniques

- **shuffle**: `var deck := [1,2,3,4,5]; deck.shuffle()` (uses the global RNG), or swap manually with `rng.randi_range()` if you need it reproducible
- **pick_random**: `[Vector2i.UP, Vector2i.DOWN, Vector2i.LEFT, Vector2i.RIGHT].pick_random()` — randomly grab an element (useful for a drunkard's walk placing corridors)
- **grid / Poisson placement** (intro): scatter objects evenly rather than clumped — split the area into grid cells, then randomly pick a position within each cell (a jittered grid). This is a simple approximation of Poisson-disk sampling without implementing the full algorithm.
- **cellular automata**: generate caves — randomly open/close cells, then smooth with the rule "if ≥4 neighbors are walls → become a wall," repeated 4–5 times.

**Pitfall, in short:** good procgen has to be reproducible — always set the `seed` on both the RNG and FastNoiseLite if you want to debug or let players enter a seed to share maps. And don't mix global `randi()` with an instance RNG, because it gets hard to control.

## Sources
- https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html
- https://docs.godotengine.org/en/stable/classes/class_randomnumbergenerator.html
- https://ziva.sh/blogs/godot-procedural-generation
- https://gamedevacademy.org/godot-procedural-generation-tutorial/
- https://github.com/alpapaydin/Godot4-3D-Procedural-World-Generation

## See also
- **TileMap (2D)** — feeding noise values into `set_cell()` on a TileMapLayer is the main use case for 2D procgen
- **GDScript Essentials** — the Dictionary / Array / typed vars used to build loot tables and grids
- **Custom Resource** — store noise config / biome rules as a Resource in a separate file, tweakable in the inspector
- **Saving and Loading** — save the seed of a generated map so you can reproduce it on load
- **Performance Optimization** — generate a large map one chunk at a time / use a thread so the game doesn't freeze during a heavy loop
