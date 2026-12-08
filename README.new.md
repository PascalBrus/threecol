<div align="center">

# threecol

![threecol: windows filling the Left, Master and Stack zones, Holes, mouse and keyboard resize, drag-and-drop, then workspaces with two Left Rows, a mirrored shape, two columns and one column](docs/threecol.gif)

**A tiling layout for Hyprland: a fixed shape per workspace and per monitor.**

<!-- Menu option (a): badge buttons -->

[![Shape](https://img.shields.io/badge/Shape-89b4fa?style=for-the-badge)](#the-shape)
[![Filling](https://img.shields.io/badge/Filling-89b4fa?style=for-the-badge)](#how-windows-fill-it)
[![Resizing](https://img.shields.io/badge/Resizing-89b4fa?style=for-the-badge)](#resizing)
[![Shapes](https://img.shields.io/badge/Shapes-89b4fa?style=for-the-badge)](#shapes)
[![Per workspace](https://img.shields.io/badge/Per_workspace-89b4fa?style=for-the-badge)](#per-workspace-and-per-monitor)

[![Install](https://img.shields.io/badge/Install-cba6f7?style=for-the-badge)](#install)
[![Binds](https://img.shields.io/badge/Binds-cba6f7?style=for-the-badge)](#binds)
[![Settings](https://img.shields.io/badge/Settings-cba6f7?style=for-the-badge)](#settings)
[![Details](https://img.shields.io/badge/Details-f5c2e7?style=for-the-badge)](#details)
[![Upkeep](https://img.shields.io/badge/Upkeep-f5c2e7?style=for-the-badge)](#keeping-it-running)

<!-- Menu option (b): centred text line -->

**[Shape](#the-shape) · [Filling](#how-windows-fill-it) · [Resizing](#resizing) · [Shapes](#shapes) · [Per workspace](#per-workspace-and-per-monitor) · [Install](#install) · [Binds](#binds) · [Settings](#settings) · [Details](#details) · [Upkeep](#keeping-it-running)**

</div>

A tiling layout for Hyprland that gives every workspace a fixed shape: **Master** in the middle, a **Zone** on each side. It's built for ultrawide monitors. Each side can hold one window, a few, any number, or nothing at all, set per workspace and per monitor: three columns on the ultrawide, two on the laptop.

## The shape

By default, Left holds one window and Right holds any number, stacked top to bottom:

```
┌──────────┬────────────────────┬──────────┐
│          │                    │ Right 1  │
│   Left   │       Master       ├──────────┤
│          │                    │ Right 2  │
│          │                    ├──────────┤
│          │                    │ Right 3  │
└──────────┴────────────────────┴──────────┘
   ¼ wide          ½ wide          ¼ wide
```

Each window in a side zone has a **Row** of its own. The most Rows a side may hold is its **Row limit**, set with `left_rows` and `right_rows`. A side with no limit is a **Stack**:

```lua
left_rows  = 1            -- up to one window (the default for Left)
right_rows = "unlimited"  -- a Stack: any number (the default for Right)
left_rows  = 0            -- no Left zone: Master takes its width
```

## How windows fill it

The first window goes to Master. The next ones go to the `fill_first` side up to its Row limit, then to the other side up to its own: this is the **Fill order**. A window joins a side at its bottom, and a lone window sits in the middle instead of stretching across the screen. The numbers show the order windows arrive in:

```
 fill_first = "left" (default)          fill_first = "right"
 left_rows = 2, right_rows = 2          left_rows = 2, right_rows = 2
┌──────┬────────────┬──────┐           ┌──────┬────────────┬──────┐
│  2   │            │  4   │           │  4   │            │  2   │
├──────┤     1      ├──────┤           ├──────┤     1      ├──────┤
│  3   │            │  5   │           │  5   │            │  3   │
└──────┴────────────┴──────┘           └──────┴────────────┴──────┘
```

Closing a window never pulls another into its place. Close the Master window and Master stays empty, a **Hole**, until the next new window fills it.

With a Row limit on both sides, a window that finds every place taken floats at its own size, centred. It stays floating when a place frees up.

## Resizing

The vertical boundaries between Master and the side zones are the **Dividers**. Dragging with `window.resize` moves the Dividers and the edges between Rows. The `resize` and `reset` dispatchers do the same in steps, and put them back (see [Binds](#binds)). Each workspace keeps its own Dividers, saved across reboots.

By default Master stays in the middle: every sideways resize moves both Dividers by the same amount, in opposite directions. This is **Centred Master**. It needs both sides and equal side widths, so a shape without them turns it off:

```lua
centre_master = true   -- the default: both Dividers move together
centre_master = false  -- a resize moves one Divider; needed for a missing side or unequal widths
```

## Shapes

Row limits, `fill_first`, `centre_master` and the side widths combine into these. Widths are fractions of the workspace, and Master gets what Left and Right leave.

### Mirrored

```
┌──────────┬────────────────────┬──────────┐
│ Left 1   │                    │          │
├──────────┤       Master       │  Right   │
│ Left 2   │                    │          │
├──────────┤                    │          │
│ Left 3   │                    │          │
└──────────┴────────────────────┴──────────┘
```

```lua
left_rows  = "unlimited"
right_rows = 1
fill_first = "right"
```

New windows go to Master, one to Right, and the rest to the bottom of the Left Stack. Moves and drops are the mirror image of the default.

### Two Stacks

```
┌──────────┬────────────────────┬──────────┐
│ Left 1   │                    │ Right 1  │
├──────────┤       Master       ├──────────┤
│ Left 2   │                    │ Right 2  │
├──────────┤                    │          │
│ Left 3   │                    │          │
└──────────┴────────────────────┴──────────┘
```

```lua
left_rows  = "unlimited"
right_rows = "unlimited"
```

A Stack has no Row limit, so the `fill_first` side takes every window after Master. The other side fills only when you move or drag a window there. The same happens with `fill_first = "right"` on the default shape, or on Mirrored without `fill_first`.

### No Left zone

```
┌──────────────────────────────┬──────────┐
│                              │ Right 1  │
│            Master            ├──────────┤
│                              │ Right 2  │
│                              ├──────────┤
│                              │ Right 3  │
└──────────────────────────────┴──────────┘
              ¾ wide              ¼ wide
```

```lua
left_rows     = 0
centre_master = false
```

Master reaches the screen edge, and a window dropped where Left would be lands on Master. `left_width` is ignored, but the saved Divider is kept, so the side comes back where you left it. `right_rows = 0` does the same on the right.

### Master only

```
┌─────────────────────────────────────────┐
│                                         │
│                 Master                  │
│              ┌──────────┐               │
│              │ floating │               │
│              └──────────┘               │
│                                         │
└─────────────────────────────────────────┘
```

```lua
left_rows     = 0
right_rows    = 0
centre_master = false
```

One tiled window fills the workspace, resizing does nothing, and every other window floats.

### Both sides limited

```
┌──────────┬────────────────────┬──────────┐
│          │                    │ Right 1  │
│   Left   │    ┌──────────┐    │          │
│          │    │ window 5 │    ├──────────┤
│          │    │ floats   │    │ Right 2  │
│          │    └──────────┘    │          │
└──────────┴────────────────────┴──────────┘
```

```lua
left_rows  = 1
right_rows = 2
```

Four places. The fifth window and any later one float. To place a floated window once a place frees up, toggle it back to tiled with `window.float`.

### Different widths

```
┌──────┬─────────────────────┬──────────────┐
│      │                     │ Right 1      │
│ Left │       Master        ├──────────────┤
│      │                     │ Right 2      │
│      │                     ├──────────────┤
│      │                     │ Right 3      │
└──────┴─────────────────────┴──────────────┘
```

```lua
left_width    = 0.15
right_width   = 0.35
centre_master = false
```

## Per workspace and per monitor

Any shape above can be given to one workspace with a workspace rule's `layout_opts`, using the same names and values. Six settings can be set this way: `left_width`, `right_width`, `left_rows`, `right_rows`, `fill_first` and `centre_master`. The rest are global only.

```lua
-- Workspace 2: mirrored
hl.workspace_rule({
    workspace   = "2",
    layout      = "threecol",
    layout_opts = { left_rows = "unlimited", right_rows = 1, fill_first = "right" },
})

-- Workspace 4: two columns, Master and a Right Stack
hl.workspace_rule({
    workspace   = "4",
    layout      = "threecol",
    layout_opts = { left_rows = 0, centre_master = false },
})
```

A Divider you moved by hand wins until you `reset`. After that the `layout_opts` value wins, then the global setting. An unknown key or a bad value is ignored with a warning that names the workspace. Changes apply on reload.

### Per monitor

A workspace that isn't bound to a monitor goes wherever you are. Docked, workspace 1 is on the ultrawide. Undocked, it's on the laptop screen, where three zones are too narrow. Workspace rules with Hyprland's `m[desc:…]` selector give a monitor its own settings. Hyprland merges every matching rule, so threecol has nothing to set. The rules below go from weakest to strongest:

```lua
-- Workspace override: workspace 1, on every monitor, narrow sides
-- (wins over the global setting)
hl.workspace_rule({
    workspace   = "1",
    layout_opts = { left_width = 0.20, right_width = 0.20 },
})

-- Monitor override: every workspace on the laptop, no Left zone
-- (wins over the global setting and every Workspace override)
hl.workspace_rule({
    workspace   = "m[desc:Lenovo Group Limited 0x8AB1]",
    layout_opts = { left_rows = 0, centre_master = false },
})

-- Monitor workspace override: workspace 1 on the laptop, a wider Right zone
-- (wins over everything)
hl.workspace_rule({
    workspace   = "r[1-1] m[desc:Lenovo Group Limited 0x8AB1]",
    layout_opts = { right_width = 0.40 },
})
```

With the default global settings, that gives:

| | On the ultrawide | On the laptop |
|---|---|---|
| Workspace 1 | Left 0.20 \| Master 0.60 \| Right 0.20, from its Workspace override | Master 0.60 \| Right 0.40: no Left zone from the Monitor override, `right_width` from the Monitor workspace override, which beats the Workspace override's 0.20 |
| Workspace 3 (no rule of its own) | Left 0.25 \| Master 0.50 \| Right 0.25, the global settings | Master 0.75 \| Right 0.25: no Left zone from the Monitor override |

**Keep these rules last**, in the order above. Hyprland merges rules key by key, and the later rule wins.

**Naming the monitor.** Use the description from `hyprctl monitors all`, not the connector name (`m[DP-1]`), because the connector name can change with another dock. `desc:` matches by prefix.

## Install

threecol needs **Hyprland 0.57** with the Lua config.

### With hyprpm

1. **Build and enable threecol** (required):

   ```sh
   hyprpm update
   hyprpm add https://github.com/PascalBrus/threecol
   hyprpm enable threecol
   ```

   hyprpm builds the plugin (CMake, a C++23 compiler and `pkg-config`; no GoogleTest needed) and pins the threecol commit that matches your Hyprland.

   `hyprpm update` also builds Hyprland's headers from source, so it needs Hyprland's own build dependencies at the versions your Hyprland release asks for. An outdated one stops it with a CMake error. For example, 0.57.1 needs `hyprland-protocols` 0.8.0 or newer. Update the package it names and run `hyprpm update` again.

2. **Load it at start-up** (required). hyprpm doesn't load plugins on its own. Add this to your `hyprland.lua`:

   ```lua
   hl.on("hyprland.start", function()
       hl.exec_cmd("hyprpm reload")
   end)
   ```

   If you use `hl.permission`, also allow hyprpm to load plugins:

   ```lua
   hl.permission("/usr/(bin|local/bin)/hyprpm", "plugin", "allow")
   ```

3. **Install the Settings app** (optional). `threecol-settings` is a window for the settings, workspace overrides and binds below, with a GIF of each. See [`settings/README.md`](settings/README.md) to install it.

Hyprland reads your config before `hyprpm reload` has loaded threecol, so for about a second at start-up, workspaces that ask for `threecol` use dwindle. Once threecol loads, they switch to it, and any windows already open are placed in Fill order.

### Turn it on

For every workspace:

```lua
hl.config({ general = { layout = "threecol" } })
```

For single workspaces only, with a workspace rule:

```lua
hl.workspace_rule({ workspace = "3", layout = "threecol" })
```

The name is plain `threecol`, without the `lua:` prefix that Lua layouts use. threecol acts only on workspaces that use it; all others behave as before.

> [!IMPORTANT]
> Set `general.layout = "threecol"` **before** any file that calls `hl.layout.register`. On `hyprctl reload`, Hyprland resets `general.layout` to `dwindle` until your config sets it again, and each `hl.layout.register` call makes Hyprland re-check every workspace's layout on the spot. Registered first, every threecol workspace briefly switches to dwindle and back, and the windows may jump.
>
> ```lua
> require("core.general")    -- sets general.layout = "threecol"
> require("custom.mylayout") -- calls hl.layout.register(...)
> ```

### Manual install

```sh
git clone https://github.com/PascalBrus/threecol ~/src/threecol
cd ~/src/threecol
cmake -B build -DCMAKE_BUILD_TYPE=Release -DTHREECOL_TESTS=OFF
cmake --build build -j
```

Then load it from your `hyprland.lua` with an **absolute path**. `hl.plugin.load` does **not** expand `~` or `$HOME`: Hyprland passes the path straight to `dlopen`. Build the path in Lua if you don't want to write out your home directory:

```lua
hl.plugin.load(os.getenv("HOME") .. "/src/threecol/build/threecol.so")
```

## Binds

threecol binds no keys, and the binds you already have keep working. Everything here is a **dispatcher**, as Hyprland calls its bind targets, and works the same from `hyprctl dispatch`, e.g. `hyprctl dispatch "hl.dsp.layout('reset')"`.

On threecol windows, focus, swaps and moves walk the **Chain**: Left top to bottom, then Master, then Right top to bottom, as they sit on screen. A missing zone isn't in it.

- **Hyprland dispatchers** are Hyprland's own. On a window threecol tiles, with nothing fullscreen, some behave the threecol way. Everywhere else (floating windows, fullscreen, other layouts) they behave exactly as in Hyprland.
- **threecol dispatchers** are new, sent with `hl.dsp.layout("…")`. Add the ones you want.

[`examples/binds.lua`](examples/binds.lua) is a ready-made set: it binds the Step resize keys and `reset`, with Chain focus by `focus l` as a commented-out alternative. Pick your keys in its `keys` list at the top. It replaces whatever is on those keys, so read its header first.

Hyprland's behaviour below is cited at Hyprland 0.57.1 ([`acc1aa0b`](https://github.com/hyprwm/Hyprland/tree/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9); the same lines in 0.57.0).

### Hyprland dispatchers threecol changes

| Dispatcher | Hyprland's behaviour | threecol's behaviour | Switch, `true` by default |
|---|---|---|---|
| `hl.dsp.focus({ direction = "left" })`<br>`left` / `right` | Focuses the nearest window in that direction, which can be on another monitor ([`ConfigActions.cpp:465`][moveFocus], [`WindowQuery.cpp:49-257`][inDirection]), else the next monitor ([`:484-485`][monitorFallback]), else wraps: the window nearest the screen's far edge, unless `general:no_focus_fallback` ([`:487-534`][focusWrap]) | One step along the **Chain**, looping from one end to the other. With `wrap.focus = false`, at an end it does nothing ([edges](#edges), [looping](#looping)) | `binds.focus` |
| `hl.dsp.focus({ direction = "up" })`<br>`up` / `down` | The same, up or down | The Row above or below, inside the same side zone, looping from the bottom Row to the top. With `wrap.focus = false`, on the top or bottom Row it does nothing. On Master and on a lone Row it does nothing | `binds.focus` |
| `hl.dsp.window.swap({ direction = "left" })`<br>`left` / `right` / `up` / `down` | Swaps with the window focus would find in that direction, else does nothing ([`ConfigActions.cpp:583-586`][swapInDirection]) | Swaps with the window focus in that direction goes to, looping as focus does. With `wrap.swap = false`, at an end it does nothing. Where there is none, e.g. up or down on Master, it does nothing | `binds.swap` |
| `hl.dsp.window.swap({ next = true })`<br>`next` / `prev` | Swaps with the next or previous window in Hyprland's window order, counted from the window it last swapped with ([`ConfigActions.cpp:747-759`][swapNext]) | Swaps with the next or previous window on the Chain, focus staying on the swapped one. It loops from one end of the Chain to the other; with `wrap.swap_next = false`, at an end it does nothing ([looping](#looping)) | `binds.swap_next` |
| `hl.dsp.window.cycle_next()`<br>`{ next = false }` for previous, optional `tiled` / `floating` ([`LuaBindingsDispatchers.cpp:955-969`][cycleNextArgs]) | Focuses the next window in Hyprland's window order, floating ones too ([`ConfigActions.cpp:1794-1800`][cycleNext], [`WindowQuery.cpp:310-314`][cycleOrder]) | One step along the **Cycle**: the Chain, then the workspace's floating windows in Hyprland's window order, then back to the start of the Chain. From a tile or a floating window. It loops; with `wrap.cycle_next = false`, at either end of the Cycle it does nothing ([looping](#looping)). With only `tiled = true`, the Chain alone, and from a floating window Hyprland's. With only `floating = true`, Hyprland's. With both, the Cycle, as Hyprland reads both as neither ([`ConfigActions.cpp:1789-1792`][cycleNextFilter]) | `binds.cycle_next` |
| `hl.dsp.window.move({ direction = "left" })`<br>`left` / `right` / `up` / `down` | Leaves the move to the layout ([`LayoutManager.cpp:136-147`][moveInDirection]) | Moves between Zones and Rows along the Chain: swaps only where there is no room. It loops: past one end of the Chain it comes in past the other, joining that side zone's far end as a new Row, swapping with the Row there if the zone is full, or with that side missing, going to Master. Up / down at a zone's edge swap with the Row at the other edge. With `wrap.move = false`, at an end it does nothing ([looping](#looping)) | none: Hyprland leaves it to the layout |
| `hl.dsp.window.drag()`, as a mouse bind | Leaves the drop to the layout ([`DragController.cpp:311-314`][dragDrop], [`LayoutManager.cpp:32-43`][floatingMode]) | Drops onto another window to swap, onto the bottom quarter of a zone to add a Row, or into an empty zone. A highlight shows where it will land | none: Hyprland leaves it to the layout |
| `hl.dsp.window.resize()`, as a mouse bind, and `hl.dsp.window.resize({ x = …, y = … })` | Leaves the resize to the layout ([`LayoutManager.cpp:63-82`][resizeTarget]) | **Drag resize** and **One-off resize**: moves the Dividers and Row edges. A One-off resize moves them by the amount, as a drag would: `x > 0` to the right and `y > 0` down, so it narrows a Right window, as the master layout does ([`MasterAlgorithm.cpp:351-353`][masterResize]) | none: Hyprland leaves it to the layout |
| Focus after a window closes (not a dispatcher) | Asks the layout, with `input:focus_on_close = 0` ([`Window.cpp:1690-1697`][closeFocus]) | The window after it on the Chain, or before it if it was last | none: not a dispatcher |
| `hl.dsp.layout("focusmaster")`<br>`auto` (default) / `master` / `previous` | Only the master layout knows it ([`MasterAlgorithm.cpp:594-640`][focusmaster]) | As in the master layout. From any other window, focuses Master. On Master, `auto` focuses the first window after Master in **Fill order**, `master` stays, and `previous` goes back to the window `focusmaster previous` came from (else as `auto`). Works from a floating window too | none |
| `hl.dsp.layout("swapwithmaster")`<br>`auto` (default) / `master` / `child`, and `ignoremaster` | Only the master layout knows it ([`MasterAlgorithm.cpp:546-592`][swapwithmaster]) | As in the master layout. From another window, swaps it with Master (into a Hole, it moves there); focus stays on it, or with `child` goes to the old Master. On Master, swaps with the first window after Master in Fill order; focus stays on the old Master, or with `master` goes to the new one. `ignoremaster` does nothing on Master | none |
| `hl.dsp.layout("cyclenext")`, `"cycleprev"`<br>optional `noloop` | Only the master and monocle layouts know them ([`MasterAlgorithm.cpp:641-654`][cyclenext], [`MonocleAlgorithm.cpp:192-197`][monocleCycle]) | Focuses the next or previous tile on the Chain, looping from one end to the other. With `wrap.cycle_next = false` or `noloop`, at an end it does nothing | none |
| `hl.dsp.layout("swapnext")`, `"swapprev"`<br>optional `noloop` | Only the master layout knows them ([`MasterAlgorithm.cpp:655-688`][swapnextMsg]) | Swaps with the next or previous tile on the Chain, focus staying on the swapped one, looping from one end to the other. With `wrap.swap_next = false` or `noloop`, at an end it does nothing | none |

Set a switch to `false` to get Hyprland's behaviour back for that dispatcher, in every direction. Only dispatchers where Hyprland has a behaviour of its own have a switch: move, drop and resize are always threecol's, since Hyprland leaves them to the layout. The switches are global only and take effect straight away, with no reload; [`examples/bind-settings.lua`](examples/bind-settings.lua) holds the full block.

```lua
binds = {
    focus      = true,  -- focus({ direction })
    swap       = true,  -- window.swap({ direction })
    swap_next  = true,  -- window.swap({ next | prev })
    cycle_next = true,  -- window.cycle_next()
},
```

<a id="looping"></a>**Looping.** threecol's dispatchers loop by default: left / right from one end of the Chain to the other, up / down from a side zone's bottom Row to its top, next / previous from the end of the Chain back to its start, and `cycle_next` from the last floating window back to the start of the Chain. Its direction swap and move loop too, where Hyprland's swap stops. A looping move follows the normal move rules from the far end, so it fills a Hole only when the Hole is the next step. A `wrap` switch set to `false` stops its dispatchers at an end, where they do nothing; `noloop` on a `layout("…")` dispatcher does the same for one bind. The `wrap` switches only change threecol's behaviour: with a `binds` switch `false`, under fullscreen or on another layout, Hyprland's runs unchanged.

```lua
wrap = {
    focus      = true,  -- focus({ direction }), focus l / r / u / d
    swap       = true,  -- window.swap({ direction })
    move       = true,  -- window.move({ direction }), move l / r / u / d
    cycle_next = true,  -- window.cycle_next(), cyclenext / cycleprev
    swap_next  = true,  -- window.swap({ next | prev }), swapnext / swapprev
},
```

- <a id="edges"></a>**Edges.** Where focus, a direction swap or a move can't go further on a threecol tile (up or down on Master, a lone Row, or an end with looping off), it does nothing: threecol never hands over to Hyprland. So on a threecol workspace the direction keys don't reach another monitor; Hyprland's own would ([`WindowQuery.cpp:49-257`][inDirection], [`ConfigActions.cpp:484-485`][monitorFallback]). This is untested with several monitors.
- **Floating windows.** `window.cycle_next()` is the way to reach floating windows on a threecol workspace: it walks the tiles, then the floating windows. Every other next / previous dispatcher stays on the tiles.

### threecol dispatchers

| Dispatcher | What it does |
|---|---|
| `hl.dsp.layout("focus l")`<br>`l` / `r` / `u` / `d` | Chain focus without hooks: `l` / `r` one step along the Chain, `u` / `d` the Row above or below in a side zone, looping as `focus({ direction })` does. With `wrap.focus = false` or `noloop` (`"focus l noloop"`), it stops at the Chain's ends and the zone's edges. On a floating or fullscreen window, it runs Hyprland's direction focus |
| `hl.dsp.layout("move l")`<br>`l` / `r` / `u` / `d` | Moves the focused tile as `window.move({ direction })` does, looping the same way. With `wrap.move = false` or `noloop` (`"move l noloop"`), it stops at the Chain's ends and the zone's edges. On a floating or fullscreen window, it does nothing |
| `hl.dsp.layout("resize wider")`<br>`wider` / `narrower` | **Step resize**: the focused zone one `step` wider or narrower. On a floating window, its width grows or shrinks by one `step` share of the workspace, half on each side, so its centre stays put; it shrinks no smaller than one step, so the last shrink can be less than a step, and a window already smaller is left alone |
| `hl.dsp.layout("resize taller")`<br>`taller` / `shorter` | Step resize of the focused Row; the other Rows give way. On a floating window, its height, the same way |
| `hl.dsp.layout("reset")` | Puts the workspace's Dividers back to the settings and makes the Rows equal, even with a floating or fullscreen window focused |

`hl.dsp.layout("…")` only reaches the layout of the focused monitor's workspace, or of its special workspace when one is open ([`LayoutManager.cpp:91-104`][layoutMsg]), so on a workspace with another layout these do nothing. Resize keys feel best with `{ repeating = true }`, so holding the key keeps resizing.

### Ignored dispatchers

These master and dwindle layout dispatchers do nothing on threecol, with no warning. The comments cite Hyprland 0.57.1:

```lua
-- master layout
hl.dsp.layout("addmaster")        -- also "removemaster"; MasterAlgorithm.cpp:689-751
hl.dsp.layout("orientationleft")  -- and the other "orientation…" ones; MasterAlgorithm.cpp:752-775
hl.dsp.layout("mfact …")          -- MasterAlgorithm.cpp:776-796
hl.dsp.layout("rollnext")         -- also "rollprev"; MasterAlgorithm.cpp:797-876

-- dwindle layout, DwindleAlgorithm.cpp:681-768
hl.dsp.layout("togglesplit")      -- also "swapsplit", "rotatesplit", "movetoroot",
                                  -- "preselect …", "splitratio …"
```

[moveFocus]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/shared/actions/ConfigActions.cpp#L465
[monitorFallback]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/shared/actions/ConfigActions.cpp#L484-L485
[focusWrap]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/shared/actions/ConfigActions.cpp#L487-L534
[inDirection]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/desktop/state/WindowQuery.cpp#L49-L257
[swapInDirection]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/shared/actions/ConfigActions.cpp#L583-L586
[swapNext]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/shared/actions/ConfigActions.cpp#L747-L759
[cycleNext]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/shared/actions/ConfigActions.cpp#L1794-L1800
[cycleNextFilter]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/shared/actions/ConfigActions.cpp#L1789-L1792
[cycleNextLayouts]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/shared/actions/ConfigActions.cpp#L1770-L1784
[cycleNextArgs]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/config/lua/bindings/LuaBindingsDispatchers.cpp#L955-L969
[cycleOrder]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/desktop/state/WindowQuery.cpp#L310-L314
[moveInDirection]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/LayoutManager.cpp#L136-L147
[dragDrop]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/supplementary/DragController.cpp#L311-L314
[floatingMode]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/LayoutManager.cpp#L32-L43
[resizeTarget]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/LayoutManager.cpp#L63-L82
[closeFocus]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/desktop/view/window/Window.cpp#L1690-L1697
[focusmaster]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/algorithm/tiled/master/MasterAlgorithm.cpp#L594-L640
[swapwithmaster]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/algorithm/tiled/master/MasterAlgorithm.cpp#L546-L592
[cyclenext]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/algorithm/tiled/master/MasterAlgorithm.cpp#L641-L654
[swapnextMsg]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/algorithm/tiled/master/MasterAlgorithm.cpp#L655-L688
[masterResize]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/algorithm/tiled/master/MasterAlgorithm.cpp#L351-L353
[monocleCycle]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/algorithm/tiled/monocle/MonocleAlgorithm.cpp#L192-L197
[layoutMsg]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/layout/LayoutManager.cpp#L91-L104

## Settings

Set them like any plugin setting. Sizes are fractions of the workspace area (0 to 1); Master gets whatever Left and Right leave.

![threecol settings: zone widths, the min_width, min_master_width and min_row_height limits, step, persist and reset, per-workspace widths, fill_first, a window floating when both sides are full, Two Stacks and no Right zone](docs/threecol-settings.gif)

Every setting, drawn on the screen it shapes:

```
  ◄── left_width ──► ◄────── Master: the rest ──────► ◄─ right_width ──►
 ┌──────────────────┬────────────────────────────────┬──────────────────┐
 │                  │                                │ Right 1          │
 │  Left 1          │                                ├──────────────────┤ ▲
 │                  │                                │ Right 2          │ │ each Row is at least
 ├──────────────────┤             Master             ├──────────────────┤ ▼ min_row_height tall
 │                  │                                │ Right 3          │
 │  Left 2          │                                ├──────────────────┤
 │                  │                                │ Right 4 …        │
 └──────────────────┴────────────────────────────────┴──────────────────┘
   left_rows = 2      at least                         right_rows = "unlimited"
   at least           min_master_width wide            at least
   min_width wide                                      min_width wide
                    ▲                                ▲
                    └── Dividers: mouse resize ──────┘
                       or keyboard resize by `step`; saved if `persist`;
                       with `centre_master`, they move together
```

### Full example

Every global setting, at its default. Copy it and delete what you don't change:

```lua
hl.config({
    general = { layout = "threecol" },
    plugin = {
        threecol = {
            -- Zone widths (Master gets the rest)
            left_width       = 0.25,
            right_width      = 0.25,

            -- Row limits: a number, "unlimited" (a Stack) or 0 (no zone)
            left_rows        = 1,
            right_rows       = "unlimited",

            -- Side new windows go to after Master
            fill_first       = "left",

            -- Keep Master in the middle; resizing moves both Dividers
            centre_master    = true,

            -- Limits (global only)
            min_width        = 0.10,
            min_master_width = 0.20,
            min_row_height   = 0.10,

            -- Keyboard resize step (global only)
            step             = 0.05,

            -- Save Divider positions across reloads and reboots (global only)
            persist          = true,

            -- Looping and Hyprland's dispatchers (global only): see Binds
            wrap = { focus = true, swap = true, move = true },
            binds = { focus = true, swap = true },
        },
    },
})
```

### All settings

| Setting | Type | Default | Per workspace | With Centred Master | Meaning |
|---|---|---|---|---|---|
| `left_width` | float | 0.25 | yes | yes, must equal `right_width` ([how](#centred-master)) | Left zone width |
| `right_width` | float | 0.25 | yes | yes, must equal `left_width` ([how](#centred-master)) | Right zone width (was `stack_width`) |
| `left_rows` | int or `"unlimited"` | 1 | yes | yes, but not `0` | **Row limit**: most windows the Left zone holds, `0` for no Left zone, or `"unlimited"` for a Stack |
| `right_rows` | int or `"unlimited"` | `"unlimited"` | yes | yes, but not `0` | **Row limit** of the Right zone, the same way |
| `fill_first` | `"left"` or `"right"` | `"left"` | yes | yes | The side new windows go to after Master, before the other side |
| `centre_master` | bool | true | yes | – | **Centred Master**: keep Master in the middle, resizing both sides together (see [below](#centred-master)) |
| `min_width` | float | 0.10 | no | yes, acts differently ([how](#centred-master)) | Smallest Left / Right width |
| `min_master_width` | float | 0.20 | no | yes, acts differently ([how](#centred-master)) | Smallest Master width |
| `min_row_height` | float | 0.10 | no | yes | Smallest Row height (Left and Right); also caps both Row limits |
| `step` | float | 0.05 | no | yes, acts differently ([how](#centred-master)) | Keyboard resize step |
| `persist` | bool | true | no | yes | Save Divider positions across reloads and reboots |
| `wrap.focus` | bool | true | no | yes | `hl.dsp.focus({ direction })` and `focus l` / `r` / `u` / `d` loop along the Chain and inside a side zone (see [looping](#looping)) |
| `wrap.swap` | bool | true | no | yes | `hl.dsp.window.swap({ direction })` loops the same way |
| `wrap.move` | bool | true | no | yes | `hl.dsp.window.move({ direction })` and `move l` / `r` / `u` / `d` loop the same way: past one end, a window comes in past the other (see [looping](#looping)) |
| `wrap.swap_next` | bool | true | no | yes | `hl.dsp.window.swap({ next \| prev })` and `swapnext` / `swapprev` loop from the Chain's end back to its start (see [looping](#looping)) |
| `wrap.cycle_next` | bool | true | no | yes | `hl.dsp.window.cycle_next()` loops along the Cycle, and `cyclenext` / `cycleprev` along the Chain |
| `binds.focus` | bool | true | no | yes | `hl.dsp.focus({ direction })` behaves the threecol way, in every direction ([Binds](#hyprland-dispatchers-threecol-changes)) |
| `binds.swap` | bool | true | no | yes | `hl.dsp.window.swap({ direction })` behaves the threecol way, in every direction |
| `binds.swap_next` | bool | true | no | yes | `hl.dsp.window.swap({ next \| prev })` follows the Chain |
| `binds.cycle_next` | bool | true | no | yes | `hl.dsp.window.cycle_next()` walks the Cycle |

## Details

### Centred Master

**Not supported: a missing side.** Centred Master needs both sides. With `left_rows = 0` or `right_rows = 0` and `centre_master` on (the default), the settings notice warns, for example `workspace 3: centre_master needs both side zones, but right_rows is 0; using centre_master = false`, and that workspace runs with it off. Set `centre_master = false` for two- or one-column workspaces to silence it.

What changes when Centred Master is on. Settings not listed (`fill_first`, `min_row_height`, Row limits other than `0`, Row edge resizes) work the same either way. The examples use a 1000 px screen at 250 | 500 | 250:

| Setting or dispatcher | Centred Master on | Centred Master off |
|---|---|---|
| Mouse resize (`window.resize`) | The grabbed Divider follows the cursor and the other mirrors it, whichever window or half of Master is grabbed. Master's left half dragged 100 px left: 150 \| 700 \| 150. A Left window dragged 100 px right: 350 \| 300 \| 350 | Only the grabbed Divider moves (on Master, the one nearer the grabbed half). Master's left half dragged 100 px left: 150 \| 600 \| 250 |
| Keyboard resize and `step` (`resize wider` / `narrower`) | On Left or Right, both sides change by `step`, so Master changes by twice that: `resize wider` on Left gives 300 \| 400 \| 300. On Master, each Divider moves half a step: 225 \| 550 \| 225 | On Left or Right, only that side's Divider moves: 300 \| 450 \| 250. On Master, each Divider moves half a step too, as Master has no side to grow towards |
| `left_width`, `right_width` | Must be equal. If not, the settings notice warns (`centre_master needs equal side widths, but left_width is 0.2 and right_width is 0.3; using 0.25 each`), Master keeps its width, and each side gets half of the rest: `0.20` / `0.30` gives 0.25 \| 0.50 \| 0.25 | Used as set: 0.20 \| 0.50 \| 0.30 |
| `min_width`, `min_master_width` | Both Dividers stop together when either side reaches `min_width` or Master reaches `min_master_width`. Settings that can't all fit still shrink both sides in proportion, so they stay equal | Each Divider stops on its own. Widening Master with one side at `min_width` still moves the other side |
| `persist` | Both Dividers are saved; they are always equal | Both Dividers are saved as they are |
| Reset (`reset`) | Back to the settings widths, centred by the `left_width` / `right_width` rule above (no new warning) | Back to the settings widths |

**Turning Centred Master on** centres what you had: unequal widths kept from resizing, or saved by `persist`, become equal, with Master keeping its width. The centred widths replace the kept and saved ones straight away, so turning it off again doesn't bring the old ones back. This happens on a config reload and at runtime with `hl.config`. A workspace that isn't open is centred, and its saved entry rewritten, the first time threecol lays it out.

### Missing zones

A Row limit of `0` makes a side a **Missing zone**: it has no width, no Divider and no place in the Chain. Resizing Master moves only the other Divider, and `move l` from Master on a workspace without Left loops round to the bottom of the Right Stack (with `wrap.move = false` it does nothing). The missing side's width setting isn't raised to `min_width`, counted against `min_master_width` or warned about.

### Mistakes are forgiven

- An unknown or bad `layout_opts` key or value is ignored; that workspace uses the global value.
- A global value out of range (a size outside 0 to 1, or a negative Row limit) is ignored; the default is used.
- A global value of the wrong type, such as text where a number belongs (`min_width = "abc"`), is dropped by Hyprland before threecol sees it. Neither Hyprland nor threecol warns about it; the default is used. `hyprctl getoption plugin:threecol:<name>` shows `set: false` for it.
- Settings that contradict Centred Master (a missing side, or unequal side widths) are resolved as [Centred Master](#centred-master) says, with a warning.
- Settings that can't all fit are made to fit: Master keeps its minimum, and Left and Right shrink in proportion. A side with a Row limit uses only as many Rows as fit `min_row_height`.
- Each config load shows one notification listing what was ignored or adjusted.

### Changing settings

Changes to `plugin:threecol:*` apply as soon as the config reloads.

- Lowering a Row limit, setting it to `0`, or switching a side from `"unlimited"` to a number, pushes that side's extra bottom windows out to the other side, at its end nearest Master (the top of Right, the bottom of Left), keeping their order. A Stack takes them all; a side with a Row limit takes as many as it has free Rows, first in Chain order; the rest float. Raising a limit moves nothing.
- Tighter limits clamp the saved Dividers in use but don't rewrite the saved file, so loosening them again brings the old sizes back.

### Saved Dividers

With `persist = true`, each workspace's Dividers are saved after every finished resize to `$XDG_STATE_HOME/threecol/dividers` (or `~/.local/state/threecol/dividers`), keyed by workspace name, and come back after a reboot. Row heights are not saved; they go back to equal after a reboot. `reset` always goes back to the workspace's `layout_opts`, or the global settings, and removes its saved entry.

With `persist = false` the file is hidden, renamed to `dividers.off` (replacing an older one), so nothing is lost; it is neither read nor written while off. Turning `persist` back on renames it to `dividers` again, unless a `dividers` file is already there, which then wins and `dividers.off` is left alone. To bring it back by hand, rename `dividers.off` to `dividers`. How the change shows depends on where it's made:

- In the config file, applied on reload: turning it off resets every workspace to its settings straight away; turning it on loads the saved Dividers.
- At runtime with `hl.config`: nothing moves. Turned off, Dividers you resize still last for the session (closing and reopening windows keeps them), but after a reboot or reload every workspace starts from its settings. Turned on, what is on screen is saved, along with the saved entries for workspaces that aren't open.

A state file threecol can't fully read (from a newer threecol, or hand-edited into something it doesn't understand) counts as nothing saved, or loses just the lines it can't read. The next save moves it aside to `dividers.bak` first (replacing an older `dividers.bak`), so nothing in it is lost; Windows (CRLF) line endings are fine. The file is replaced in one step, so a crash never leaves half a file, but it isn't forced to disk: after a power cut some filesystems may lose it, and threecol then starts with nothing saved. Two Hyprland sessions with the same `XDG_STATE_HOME` (or `HOME`), such as a nested one, share the file: the last one to save wins, and one starting with `persist = false` hides it from the other.

### Moving between monitors

**Named workspaces.** A named workspace can have a Workspace override (`"name:web"`) and gets its monitor's Monitor overrides like any other. It can't have a Monitor workspace override: `r[N-N]` takes workspace numbers, and `name:` can't be combined with `m[…]`.

**A workspace that moves to another monitor**, on a dock or undock, takes the new monitor's settings at its next layout pass, or on a reload. Hyprland 0.57 lays a workspace out again when it moves, so in practice that is straight away. Its Dividers moved by hand come along, and are saved under its name with `persist`, so they win over the new monitor's widths until you `reset` it. If the new monitor's Row limit is lower, the windows pushed out go where a lowered Row limit sends them: into a Stack on the other side, else into the other side's free Rows, else they float. Moving the workspace back doesn't put them back.

**Warnings name the workspace, not the monitor.** threecol sees only the merged settings, so a mistake in a Monitor override is reported as, for example, `workspace 1: centre_master needs both side zones, but left_rows is 0; using centre_master = false`, for each workspace on that monitor that lays out. Look for the cause in all the rules that match that workspace on the monitor it's on.

### Hooks

Hyprland never asks threecol about direction focus, the swap partner or `cycle_next`: it picks the window itself ([`ConfigActions.cpp:465`][moveFocus], [`:583-586`][swapInDirection], [`:747-759`][swapNext], [`:1794-1800`][cycleNext]), and only the master and monocle layouts get `cycle_next({ tiled = true })` as `layout("cyclenext")` ([`:1770-1784`][cycleNextLayouts]). So threecol hooks four Hyprland functions to change them (see [ADR 0001](docs/adr/0001-hook-hyprland-dispatchers.md)). Hooks work on x86_64 only ([`HookSystem.cpp:147-149`][hookArch]), and only one plugin can hook a function ([`:151-155`][hookOnce]). If a hook can't be installed, threecol shows one notification at load and that dispatcher keeps Hyprland's behaviour. The threecol dispatchers work without hooks.

[hookArch]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/plugins/HookSystem.cpp#L147-L149
[hookOnce]: https://github.com/hyprwm/Hyprland/blob/acc1aa0bfd4bd575dcb0f76c35ccf12b660a1ab9/src/plugins/HookSystem.cpp#L151-L155

## Keeping it running

### Updating

```sh
hyprpm update
hyprpm reload
```

`hyprpm update` rebuilds threecol when there is a new commit for your Hyprland, and also updates the Settings app if you installed it (see [`settings/README.md`](settings/README.md#updating)). After a Hyprland update, see [After a Hyprland update](#after-a-hyprland-update). With a manual install, pull and rebuild.

### After a Hyprland update

A plugin must be built for the exact Hyprland it runs in. After a Hyprland update, threecol refuses to start and shows a notification that stays until dismissed:

> [threecol] built for Hyprland abc1234, running def5678; run \`hyprpm update\` (or rebuild threecol), then reload. Using dwindle until then.

Your threecol workspaces use dwindle until you rebuild. Nothing crashes, and your saved Dividers are kept.

**With hyprpm:**

```sh
hyprpm update
hyprpm reload
```

`hyprpm update` picks the threecol commit pinned for your Hyprland. If there is no pin for it yet, it builds the latest commit, which may not compile; see [`CONTRIBUTING.md`](CONTRIBUTING.md).

**Manual install:** pull, rebuild (`cmake --build build -j`), then restart Hyprland. A config reload doesn't retry a plugin path that is already in the config, so log out and back in, or load it once by hand:

```sh
hyprctl plugin load /home/you/src/threecol/build/threecol.so
```

### Renamed settings

> **`stack_width` is now `right_width`.** If your config or a `layout_opts` sets `stack_width`, rename it to `right_width` once. The old name is no longer read: globally Hyprland reports it as an unknown setting, and in `layout_opts` threecol warns about an unknown key. Saved Divider positions carry over unchanged.

### Uninstalling

```sh
threecol-settings --uninstall
hyprpm remove threecol
```

Uninstall the Settings app first, if you installed it: it offers to remove the line that loads its Settings file (see [`settings/README.md`](settings/README.md#uninstall)). Then remove the `hyprpm reload` lines from your `hyprland.lua`, and any threecol settings and binds you wrote there.

## Contributing

Building from source, the unit tests, the pre-commit hook and the release checklist are in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

BSD-3-Clause. See [`LICENSE`](LICENSE).
