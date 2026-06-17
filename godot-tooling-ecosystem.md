# The Godot 4.x ecosystem — GUT/GdUnit testing, the editor debugger/profiler, awesome-godot addons (Dialogue Manager/Beehave/Phantom Camera), AssetLib, gitignore, YouTube channels

A reference for the tools/addons/learning channels around **Godot 4.x** worth knowing — unit testing, the built-in editor debugger, standout addons from awesome-godot, version control, and good YouTube channels.

## Unit Testing

**GUT (Godot Unit Test)** — the most popular testing framework; you write tests in GDScript. Install the addon from AssetLib or the GitHub repo `bitwes/Gut`. Tests must `extends GutTest`:

```gdscript
extends GutTest

func test_player_takes_damage():
    var player = Player.new()
    player.hp = 100
    player.take_damage(30)
    assert_eq(player.hp, 70, "HP should drop to 70")

func test_dies_at_zero():
    var p = Player.new()
    p.hp = 10
    p.take_damage(99)
    assert_true(p.is_dead())
```

Commonly used asserts: `assert_eq` / `assert_ne` / `assert_true` / `assert_null` / `assert_almost_eq` (float). Run them from the GUT panel in the editor or the command line (CI). It has `before_each()` / `after_each()` setup/teardown, and doubles/stubs for mocking.

Alternatives: **GdUnit4** (GUI runner + fluent assertions + a scene runner to test UI/input), **Vest** (lightweight).

## Debugging in the editor (no addon needed)

- **Debugger panel** — breakpoints (click beside a line number, or the `breakpoint` keyword in code), step over/into, inspect the stack + local vars
- **Remote scene tree** — while the game runs, open the Remote tab to view/edit the running game's nodes live (see real runtime property values)
- **Profiler** — measures time per frame/function to find bottlenecks (a heavy `_process`)
- **Monitors** — real-time graphs of FPS, memory, draw calls, object count
- **`print_debug()`** — prints with the file:line that called it · **`print_stack()`** — dumps the call stack
- Run headless / `--check-only` for CI

## Standout addons (awesome-godot)

awesome-godot = a curated list of free addons/plugins (`github.com/godotengine/awesome-godot`). The widely-used ones:

- **Dialogue Manager** (nathanhoad) — a branching dialogue editor + runtime; write dialogue script-style and wire it into the game easily
- **Dialogic** — build dialogue/characters/scenes, visual-novel oriented
- **Beehave** — behavior trees for NPC AI / bosses
- **LimboAI** — behavior trees + hierarchical state machines with a visual debugger
- **Phantom Camera** — wraps Camera2D/3D to make follow/transition/shake easy (Cinemachine-like)
- **XSM** — a hierarchical state machine with parallel states
- **GUT / GdUnit4** — unit testing (above)
- **godot-gdscript-toolkit (gdtoolkit)** — CLI: parser + linter (`gdlint`) + formatter (`gdformat`), used in CI/pre-commit
- **Material Maker** — generate PBR materials procedurally (Substance Designer-like)
- **Aseprite Wizard** — import sprite animations from Aseprite automatically

Install addons through **AssetLib** (a tab inside the editor to search/install directly), then enable them under Project Settings → Plugins. Most install to `res://addons/<name>/`.

## Version control (Git)

Scenes/resources are a **text format** (`.tscn` / `.tres`) you can merge/diff — don't use the binary format (`.scn`) with git. A `.gitignore` you'll want:

```gitignore
# Godot 4
.godot/                 # all cache/import, regenerated automatically
*.translation
export_presets.cfg      # contains machine-local paths/credentials (choose to ignore or not)
.import/                # old Godot 3
```

`.godot/` is Godot 4's cache folder (formerly `.import/` in Godot 3) — always regenerated, no need to commit.

## Export / build (intro)

You must download **export templates** (matching your engine version) the first time via Editor → Manage Export Templates. Each platform (Windows/Linux/macOS/Android/iOS/Web) gets its own export preset. Web = HTML5/WASM, Android needs the Android SDK + a debug keystore. Export via the GUI or the CLI `godot --export-release "Windows Desktop" out.exe` for CI.

## YouTube channels worth following

- **GDQuest** — the free "Learn GDScript From Zero" course + detailed production/best-practice content
- **Clear Code** — has a ~11-hour tutorial building a complete game, very detailed for beginners
- **HeartBeast** — a big Godot channel, long-form, walks every step, has a free Action-RPG course
- **Bramwell** — one of the first channels doing Godot 4-specific content
- Extra: Brackeys (moved from Unity to Godot), DevWorm, PlayWithFurcifer (mobile/optimization)

## Sources
- https://github.com/godotengine/awesome-godot
- https://store.godotengine.org/asset/nathanhoad/dialogue-manager/
- https://garciamarquez.dev/posts/godot-popular-assets/
- https://www.gdquest.com/news/2020/08/8-godot-channels-you-should-watch/
- https://selfcademic.com/godot-4-youtube-channels/
- https://github.com/bitwes/Gut

## See also
- **Common Pitfalls** — addons/tools help catch these traps (linter, debugger, profiler)
- **Performance Optimization** — the Profiler/Monitors find the bottlenecks that atom points at
- **State Machine** — XSM/LimboAI = addons that build state machines instead of hand-writing them
- **Project Architecture** — gitignore + the text scene format in laying out the project structure
- **Foundation** — the Godot overview before choosing your tools
- **GDScript Essentials** — the language you write tests (GUT) and addons in
