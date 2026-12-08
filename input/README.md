# Input

A copy of Kris's Hyprland input settings (mouse, touchpad and keyboard), from `~/.config/hypr/input.lua`. Omarchy loads this file after its own defaults, so only the uncommented lines change anything. The commented lines are Omarchy's examples.

This is a copy, not a symlink. When `~/.config/hypr/input.lua` changes, run `input/sync.sh`. It reloads Hyprland, stops if the config has errors, and copies the file here. Then update the table below and commit.

## Settings

| Setting | Value | Omarchy default | Notes |
|---|---|---|---|
| `sensitivity` | `-0.5` | `0` | Slower pointer. Range is -1 to 1. Applies to the mouse and the touchpad |
| `touchpad.natural_scroll` | `true` | `false` | Inverse (natural) scrolling on the touchpad |

Mouse acceleration (`accel_profile`) is left on Omarchy's default adaptive profile.

## Restore

```bash
cp ~/.config/hypr/input.lua ~/.config/hypr/input.lua.bak.$(date +%s)
cp input/input.lua ~/.config/hypr/input.lua
hyprctl reload
hyprctl configerrors
```

`hyprctl configerrors` prints nothing when the config is fine.
