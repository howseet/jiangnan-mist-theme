# Jiangnan Mist (江南烟雨) Theme Suite

A paired **Dark & Light** Chinese ink-wash (*水墨山水*) theme collection for **Google Antigravity App**, **Antigravity CLI (`agy`)**, **4K Desktop**, and **Poco X6 Pro** (`1220 × 2712`, 20:9 AMOLED).

Composed with multi-layered ongoing mountains (*层峦叠嶂*), waterside pavilions, a 5-tier pagoda, stone arch bridge, weeping willows (*柳树*), cherry blossoms, flying swallows, and koi fish swimming in the misty pond — framed along both edges so the center reading column, lock-screen clock, and composer stay calm and unobstructed.

---

## Theme Showcase

### Dark Mode — Pine-Soot Ink & Antique Gold (*黑宣金墨*, no blue shift)
![Jiangnan Mist Dark Showcase](docs/showcase-dark.png)

### Light Mode — *Xuan* Rice Paper & Celadon Ink (*青绿水墨*)
![Jiangnan Mist Light Showcase](docs/showcase-light.png)

---

## 4K Desktop Wallpapers (16:9)

<table>
  <tr>
    <th align="center">Dark (4K)</th>
    <th align="center">Light (4K)</th>
  </tr>
  <tr>
    <td><img src="wallpapers/desktop/jiangnan-mist-dark-4k.jpg" alt="Jiangnan Mist Dark 4K Desktop Wallpaper" /></td>
    <td><img src="wallpapers/desktop/jiangnan-mist-light-4k.jpg" alt="Jiangnan Mist Light 4K Desktop Wallpaper" /></td>
  </tr>
</table>

---

## Poco X6 Pro Portrait Wallpapers (`1220 × 2712`, 20:9)

Composed with open upper sky for the HyperOS lock-screen clock, soaring swallows, multi-layered mountains, pavilions, weeping willows, cherry blossoms, and Kohaku & golden koi swimming in the lower pond.

<table>
  <tr>
    <th align="center">Dark (1220 × 2712)</th>
    <th align="center">Light (1220 × 2712)</th>
  </tr>
  <tr>
    <td align="center"><img src="wallpapers/poco-x6-pro/poco-x6-pro-jiangnan-mist-dark.png" alt="Jiangnan Mist Dark Poco X6 Pro Wallpaper" width="300" /></td>
    <td align="center"><img src="wallpapers/poco-x6-pro/poco-x6-pro-jiangnan-mist-light.png" alt="Jiangnan Mist Light Poco X6 Pro Wallpaper" width="300" /></td>
  </tr>
</table>

---

## Palette Overview

| Mode | Mood | Background | Card | Foreground | Primary | Code / Blossom | Link / Willow |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Dark** | Pine-soot ink & antique gold | `#1d1d18` | `#26251f` | `#f2eee5` | `#e4ba6c` | `#f2a2b4` | `#98cf9e` |
| **Light** | *Xuan* rice paper & celadon ink | `#f4f0e5` | `#fbf8f0` | `#1f2421` | `#2c6e63` | `#a83c58` | `#25665c` |

All foreground, accent, diff, and syntax pairings pass WCAG AA contrast checks.

---

## Repository Structure

```text
jiangnan-mist-theme/
├── docs/
│   ├── showcase-dark.png     # Dark theme App + CLI preview
│   └── showcase-light.png    # Light theme App + CLI preview
├── antigravity-app/          # Antigravity Desktop App theme plugin (animated SVGs + palettes)
│   ├── plugin.json
│   ├── themes/
│   │   ├── jiangnan-mist-dark.json
│   │   └── jiangnan-mist-light.json
│   └── assets/
│       ├── jiangnan-mist-dark.svg      # 2560x1440 animated: swallows, koi, ripples, petals, lantern glow
│       ├── jiangnan-mist-light.svg     # 2560x1440 animated: swallows, koi, ripples, petals, willow leaves
│       ├── veil-jiangnan-dark.svg      # Feathered chatColumn reading veil
│       └── veil-jiangnan-light.svg     # Feathered chatColumn reading veil
├── antigravity-cli/          # Antigravity CLI (`agy`) native JSON color schemes
│   ├── jiangnan-mist-dark.json
│   └── jiangnan-mist-light.json
└── wallpapers/
    ├── desktop/              # 4K 16:9 static wallpapers (Dark & Light)
    └── poco-x6-pro/          # 1220x2712 20:9 portrait wallpapers with swallows & koi (Dark & Light)
```

---

## Installation

### 1. Antigravity App (Desktop)
Copy `antigravity-app/` into your Antigravity plugins directory as `jiangnan-mist`:

- **Windows (PowerShell):**
  ```powershell
  Copy-Item -Recurse -Force .\antigravity-app "$env:USERPROFILE\.gemini\config\plugins\jiangnan-mist"
  ```
- **macOS / Linux:**
  ```bash
  cp -r ./antigravity-app ~/.gemini/config/plugins/jiangnan-mist
  ```

Then open **Settings > Appearance > Preset** (or **Plugins > Installed > Jiangnan Mist**) and click **Apply** on **Jiangnan Mist** (Dark or Light).

### 2. Antigravity CLI (`agy`)
Copy the JSON files in `antigravity-cli/` into `~/.gemini/antigravity-cli/themes/`:

- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\antigravity-cli\themes" | Out-Null
  Copy-Item .\antigravity-cli\*.json "$env:USERPROFILE\.gemini\antigravity-cli\themes\" -Force
  ```
- **macOS / Linux:**
  ```bash
  mkdir -p ~/.gemini/antigravity-cli/themes
  cp ./antigravity-cli/*.json ~/.gemini/antigravity-cli/themes/
  ```

Run `/theme` inside `agy` to pick **Jiangnan Mist Dark** or **Jiangnan Mist Light**, or enable adaptive Dark/Light switching in `~/.gemini/antigravity-cli/settings.json`:

```json
{
  "colorScheme": "adaptive",
  "lightColorScheme": "Jiangnan Mist Light",
  "darkColorScheme": "Jiangnan Mist Dark"
}
```
