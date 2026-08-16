# Display + Modes (eyepatch.monitor)

Fork of Omarchy's built-in `omarchy.monitor` Display panel. Installs as the
third-party widget **`eyepatch.monitor`** and replaces the built-in one in the
bar.

## What's different from the built-in Display widget

1. **Per-display toggles work on Hyprland 0.56+.** The built-in widget calls
   `hyprctl keyword monitor <name>,disable`, which the non-legacy parser
   rejects (`keyword can't work with non-legacy parsers. Use eval.`). This fork
   uses `hyprctl eval "hl.monitor({ output = '<name>', disabled = true/false })"`.
   `disabled = false` re-adds the monitor at its last-known position/scale.

2. **Win+P style MODES section.** When an external display is connected the
   panel gains four mode pills — **Laptop only · Duplicate · Extend ·
   Projector only** — driven by Omarchy's own monitor flag scripts plus a
   `hyprctl reload` (the reload is what re-adds the external display, since a
   disabled monitor is removed from `hyprctl monitors` entirely). Each pill
   carries its mode caption below the icon (active one bright/bold) and the
   active mode is highlighted on its pill. The pills
   are wired into the panel's keyboard-cursor model (`h/l` + Enter), not just
   the mouse.

The brightness slider, text-size slider, and scale presets are unchanged.

## Install

```sh
omarchy plugin add https://github.com/zaheen4/omarchy-display-plus.git --enable --yes
omarchy-restart-shell
```

The fork installs as `eyepatch.monitor`. Swap it in for the built-in widget in
`~/.config/omarchy/shell.json` — inside `bar.layout.right`, change
`"id": "omarchy.monitor"` to `"id": "eyepatch.monitor"` — then restart the
shell again:

```sh
omarchy-restart-shell
```

### Repoint the Display keybind (required)

Omarchy's default `SUPER + CTRL + D` opens the Display panel via
`omarchy-shell shell toggle omarchy.monitor` — a dead key once the built-in
widget is disabled. In `~/.config/hypr/bindings.lua` add:

```lua
hl.unbind("SUPER + CTRL + D")
o.bind("SUPER + CTRL + D", "Display", "omarchy-shell shell toggle eyepatch.monitor")
```

Then apply with `hyprctl reload`.

`omarchy plugin update eyepatch.monitor` pulls future fixes from this repo.

## Attribution

Derived from Omarchy's first-party `omarchy.monitor` panel, which is released
under the MIT license. See [LICENSE](LICENSE).
