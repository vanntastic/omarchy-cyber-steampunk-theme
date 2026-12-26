# Cyber Steampunk (Omarchy Theme)

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/cyber-steampunk)

A dark [Omarchy](https://omarchy.org/) theme forked from **Lumon**, pairing cool slate-cyan colors with moody cyber-steampunk wallpapers — including a looping 1080p animated cityscape with subtly flickering building lights.

![Preview](preview.gif)

## Screenshots

### Desktop & Windows

![Desktop and window preview](screenshots/desktop-preview.png)

### Alternate Wallpapers

| Cyberpunk | Blade Runner |
| :---: | :---: |
| ![Cyberpunk](backgrounds/03-cyberpunk.png) | ![Blade Runner](backgrounds/04-bladerunner.png) |

## Install

```bash
omarchy theme install https://github.com/vanntastic/omarchy-cyber-steampunk-theme
```

## Included

- `colors.toml` — Lumon-based dark slate and cyan palette
- `btop.theme` — Matching btop theme
- `chromium.theme` — Matching Chromium theme color
- `backgrounds/`
  - `01-cybersteampunk.mp4` — Animated rainy cyber-steampunk cityscape (1920×1080, 24fps, 8s loop) with subtle warm window and cyan neon lighting animations
  - `02-cybersteampunk.jpg` — Still version
  - `03-cyberpunk.png`
  - `04-bladerunner.png`

## Optional Hyprland Border & Shadow Tweaks

Omarchy ignores `*.lua` files inside cloned theme repos for security and regenerates them from `colors.toml`. To use the subtle translucent cyan border and soft drop shadow from the original setup, add this to `~/.config/hypr/looknfeel.lua`:

```lua
local active_border_color = "rgba(8fd3f455)"
local active_shadow_color = "rgba(000000aa)"
local inactive_border_color = "rgba(30486044)"
local inactive_shadow_color = "rgba(00000033)"

hl.config({
  general = {
    border_size = 1,
    col = {
      active_border = active_border_color,
      inactive_border = inactive_border_color,
    },
  },
  group = {
    col = {
      border_active = active_border_color,
      border_inactive = inactive_border_color,
    },
  },
  decoration = {
    shadow = {
      enabled = true,
      range = 26,
      render_power = 3,
      offset = { 0, 6 },
      color = active_shadow_color,
      color_inactive = inactive_shadow_color,
    },
  },
})
```
