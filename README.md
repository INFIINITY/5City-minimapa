# 🗺️ 5City Minimap

![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![FiveM](https://img.shields.io/badge/FiveM-F40552?style=flat-square&logo=fivem&logoColor=white)
![NUI](https://img.shields.io/badge/UI-HTML%20%2F%20CSS%20%2F%20JS-7aa2f7?style=flat-square)

Circular minimap for **FiveM**, from the 5City server.
It replaces the default square GTA V radar with a round one using streamed textures and a small NUI frame around the map.

## ✨ Features

- Round minimap — custom radar mask streamed from `stream/` (`circlemap.ytd`)
- Repositioned minimap, mask and blur components for a clean bottom-left layout
- Adjustable map zoom
- Radar can be shown only in vehicles or all the time
- Default health / armour bars under the radar hidden for a cleaner look
- NUI frame that opens and closes together with the radar and hides in the pause menu

## 📁 Structure

```
5City-minimapa/
├── fxmanifest.lua
├── config.lua          # settings
├── client/main.lua     # minimap setup, radar visibility, NUI frame
├── html/               # NUI frame (form.html, css, script.js)
└── stream/             # circlemap.ytd, graphics.ytd (custom radar textures)
```

## ⚙️ Configuration

`config.lua`:

```lua
Config = {
    AlwaysDisplayRadar  = false, -- false: radar is hidden when not in a vehicle
    VitalsUpdateInterval = 500,  -- ms between UI / radar state checks (lower = more CPU)
    MapZoom             = 0.24,  -- minimap zoom (lower = more zoomed out)
}
```

## 📦 Installation

1. Copy the folder to your server's `resources` directory.
2. Add to `server.cfg`:
   ```cfg
   ensure 5City-minimapa
   ```
3. Restart the server — the round minimap appears after joining.

## 🧩 Requirements

- [FiveM](https://fivem.net/) server (no framework required)

---

<sub>Part of the 5City script collection by [Patrixon](https://github.com/INFIINITY).</sub>
