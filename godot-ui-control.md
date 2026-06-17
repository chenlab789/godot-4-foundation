# UI in Godot 4 Uses Control Nodes Placed with anchor/offset, Not position — Containers Lay Out Automatically, Don't Position by Hand

All UI in Godot is built from **Control nodes** (Label, Button, ProgressBar, Panel...). They differ from **Node2D** in that a Control is **not placed with `position` directly** — it uses an **anchor + offset** system to stay responsive across different screen sizes/aspect ratios. There are three pieces to understand: **anchors**, **containers**, and **theme** — get these and you can build everything from a health bar to a full-screen main menu.

> The key idea: a 2D game world uses Node2D (world coordinates). UI/HUD stuck to the screen uses Control (screen coordinates, responsive). Don't use a Sprite2D for a HUD.

## How Control differs from Node2D

| | Node2D | Control |
|---|---|---|
| Positioning | `position` (world coordinates directly) | **anchor** (anchor point 0–1) + **offset** (pixels from the anchor) |
| Size | no concept of size | has `size`, `custom_minimum_size` |
| Responsive | no — can't reposition itself with the screen | yes — anchors make it stretch/stick to corners with the screen |
| Used for | characters/world | UI, HUD, menus |

## Anchors & offsets — responsive layout

An **anchor** is a reference point within the parent's area, valued `0.0`–`1.0` (left/top=0, right/bottom=1, center=0.5). An **offset** (formerly called margin) is the pixel distance from that anchor.

Properties: `anchor_left/top/right/bottom` + `offset_left/top/right/bottom`.

- anchor left=0, right=0 → stuck to the left edge, fixed size
- anchor left=0, right=1 → **stretches the full width** of the parent (responsive)
- all anchors=0.5 + offset of minus-half/plus-half → **centered on screen**

### Anchor presets — don't calculate by hand

Use `set_anchors_preset()` (or the Layout button on the toolbar) to apply a ready-made preset:

```gdscript
# Stretch to fill the parent (e.g. a menu's root)
panel.set_anchors_preset(Control.PRESET_FULL_RECT)

# Stick to the top-right corner (e.g. a settings button)
btn.set_anchors_preset(Control.PRESET_TOP_RIGHT)

# Center
label.set_anchors_preset(Control.PRESET_CENTER)
```

> ⚠️ **Pitfall (seen in practice — building UI in code): `set_anchors_preset()` only sets the anchor, it doesn't touch the offset** → if the existing offset isn't 0 the rect comes out wrong (not full-screen / drifting off the edge, even though the anchor is correct). In code you almost always want **`set_anchors_and_offsets_preset(PRESET_FULL_RECT)`**, which sets both to match the preset. To center, don't compute the offset yourself either — drop the node into a **`CenterContainer`** (full rect) and let it do the work (much harder to get wrong than setting anchor 0.5 + a minus-half offset by hand).

## Container nodes — automatic layout (don't position by hand)

A **Container** is a Control that **positions and sizes its children for you**. The iron rule: a child inside a container **loses** the right to set its own anchor/offset — edit them by hand and they get overridden when the parent resizes. Let the container handle it.

| Container | What it does |
|---|---|
| **VBoxContainer** | Arranges children in a **column** (top to bottom) |
| **HBoxContainer** | Arranges children in a **row** (left to right) |
| **GridContainer** | Arranges a **grid** (set `columns`) |
| **MarginContainer** | Adds **padding/margins** around children (set via the theme override `margin_*`) |
| **CenterContainer** | **Centers** children at their minimum size |
| **PanelContainer** | Draws a StyleBox (background/border) and stretches children to fill inside |

**Standard menu pattern:**
```
Control (PRESET_FULL_RECT)
└── MarginContainer (padding)
    └── VBoxContainer (buttons stacked downward)
        ├── Label "PAUSED"
        ├── Button "Resume"
        ├── Button "Settings"
        └── Button "Quit"
```

### size_flags — how children stretch/fill in a container

Controls how much space a child takes inside a container:

- **Fill** (`SIZE_FILL`) — fill the space it's given (on by default)
- **Expand** (`SIZE_EXPAND`) — **grab as much of the leftover space as possible** (e.g. a button stretching full-width). Split according to `stretch_ratio`

```gdscript
button.size_flags_horizontal = Control.SIZE_EXPAND_FILL  # stretch full-width + fill
```

### mouse_filter — block clicks from passing through

`mouse_filter`: `STOP` (receives the event, the default), `PASS` (receives it then passes it on), `IGNORE` (invisible to clicks, they pass through). Background Panels/Labels that shouldn't block clicks should be set to `IGNORE`.

> ⚠️ **Pitfall (seen in practice — an overlay panel swallowing input): `_input()` still runs even when a Control has `visible=false`** (visibility doesn't disable the callback). A panel that overrides `_input` to swallow ESC/keys (e.g. a Settings screen where ESC=close), if unguarded, will quietly eat the input of pause/inventory while it's hidden → pressing ESC does nothing / pause hangs. Fix: `func _input(e): if not visible: return` at the top of the function, always (or call `set_process_input(false)` when hiding).

> ⚠️ **Pitfall (seen in practice — buttons eating the Spacebar): a Button/CheckButton/Slider that has keyboard focus gets pressed by `ui_accept` (Space + Enter)** — by default `ui_accept` is bound to Space. If your game uses Space as an action (dash/jump) and there's a UI button lingering on screen (e.g. a DEV/HUD button) → the button grabs focus and every Space press also triggers that button. Fix: for mouse-only buttons, set **`button.focus_mode = Control.FOCUS_NONE`** (you can still mouse-click it, it just won't take keyboard focus → Space no longer hits it).

## Commonly used UI nodes + signals

| Node | Used for | Key signal |
|---|---|---|
| **Label** | Plain text | — |
| **RichTextLabel** | Text with BBCode (color/bold/images), enable `bbcode_enabled` | `meta_clicked` |
| **Button** | A button | `pressed` |
| **TextureRect** | Displays an image (stretch/crop per `stretch_mode`) | — |
| **ProgressBar** | A bar (health/EXP) `min_value`/`max_value`/`value` | `value_changed` |
| **Panel** | A background box (StyleBox) | — |
| **LineEdit** | A single-line input field | `text_submitted` |

## Theme — set styling globally + override per node

A **Theme** resource is a central set of styles (font, colors, the StyleBoxes of buttons/panels, etc.). Set it on the root Control and every child inherits it automatically → change it in one place and the whole game changes. To override just one node, use a **theme override** (Inspector → Theme Overrides) or code:

```gdscript
# Override the color/font for this node only, without affecting the global theme
label.add_theme_color_override("font_color", Color.RED)
label.add_theme_font_size_override("font_size", 32)
panel.add_theme_stylebox_override("panel", my_stylebox)
```

## Real examples

### Health bar (ProgressBar)

```gdscript
extends ProgressBar

func _ready() -> void:
    max_value = 100.0
    value = 100.0

func set_health(hp: float, max_hp: float) -> void:
    max_value = max_hp
    # Tween the bar down smoothly so it doesn't jump
    create_tween().tween_property(self, "value", hp, 0.2)
```

### Button + signal (connected in code)

```gdscript
extends VBoxContainer

func _ready() -> void:
    $ResumeButton.pressed.connect(_on_resume)
    $QuitButton.pressed.connect(get_tree().quit)

func _on_resume() -> void:
    get_tree().paused = false
    hide()
```

### Main menu / pause menu layout (built in code — normally done in the editor)

```gdscript
extends Control

func _ready() -> void:
    set_anchors_preset(Control.PRESET_FULL_RECT)  # full screen
    # A pause menu has to work while the game is paused → set process_mode
    process_mode = Node.PROCESS_MODE_WHEN_PAUSED

    var center := CenterContainer.new()
    center.set_anchors_preset(Control.PRESET_FULL_RECT)
    add_child(center)

    var vbox := VBoxContainer.new()
    vbox.add_theme_constant_override("separation", 12)  # spacing between buttons
    center.add_child(vbox)

    for label in ["Resume", "Settings", "Quit"]:
        var b := Button.new()
        b.text = label
        b.custom_minimum_size = Vector2(200, 48)
        vbox.add_child(b)
```

> Pitfall: a pause menu that must be clickable while the game is stopped **must set `process_mode = PROCESS_MODE_WHEN_PAUSED`** (or `ALWAYS`), otherwise the node gets paused along with everything else and the buttons won't respond. See Groups and the Scene Tree.

## Sources
- https://docs.godotengine.org/en/stable/tutorials/ui/size_and_anchors.html
- https://docs.godotengine.org/en/stable/tutorials/ui/gui_containers.html
- https://school.gdquest.com/courses/learn_2d_gamedev_godot_4/telling_a_story/first_ui_exploration
- https://blog.febucci.com/2024/11/godots-ui-tutorial-part-one/
- https://gamedevartisan.com/tutorials/godot-container-nodes

## See also
- **Signals** — UI works through signals (`pressed`/`value_changed`/`text_submitted`) connecting a button → a function
- **Groups and the Scene Tree** — a pause menu uses `get_tree().paused` + `process_mode` so the Control keeps working while paused
- **Node and Scene Model** — Control is one branch of the node tree; put a CanvasLayer so the HUD floats above the world
- **Shaders Intro** — Control/TextureRect are canvas_item, so you can apply a shader (glow/flash) to UI as well
