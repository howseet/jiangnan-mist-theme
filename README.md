# Jiangnan Mist (江南烟雨) Theme Suite

A paired **Dark & Light** Chinese ink-wash (*水墨山水*) theme collection for **Google Antigravity App**, **Antigravity CLI (`agy`)**, **4K Desktop**, and **Poco X6 Pro** (`1220 × 2712`, 20:9 AMOLED).

## Palette Overview

| Mode | Mood | Background | Foreground | Primary | Code / Accent | Link / Jade |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Dark** | Pine-soot ink & antique gold (*黑宣金墨*, no blue shift) | `#1d1d18` | `#f2eee5` | `#e4ba6c` | `#f2a2b4` | `#98cf9e` |
| **Light** | *Xuan* rice paper & celadon ink (*青绿水墨*) | `#f4f0e5` | `#1f2421` | `#2c6e63` | `#a83c58` | `#25665c` |

## What’s Included

```text
jiangnan-mist-theme/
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
Copy the `antigravity-app/` folder into your Antigravity plugins directory as `jiangnan-mist`:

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

Run `/theme` inside `agy` to pick **Jiangnan Mist Dark** or **Jiangnan Mist Light**, or enable adaptive auto-switching in `~/.gemini/antigravity-cli/settings.json`:

```json
{
  "colorScheme": "adaptive",
  "lightColorScheme": "Jiangnan Mist Light",
  "darkColorScheme": "Jiangnan Mist Dark"
}
```

### 3. Desktop & Poco X6 Pro Wallpapers
- **Desktop (4K 16:9):** `wallpapers/desktop/jiangnan-mist-dark-4k.jpg` and `jiangnan-mist-light-4k.jpg`
- **Poco X6 Pro (1220 × 2712, 20:9 portrait):** `wallpapers/poco-x6-pro/poco-x6-pro-jiangnan-mist-dark.png` and `poco-x6-pro-jiangnan-mist-light.png` — composed with open upper sky for the HyperOS lock-screen clock, flying swallows, layered mountains, pavilions, weeping willows, cherry blossoms, and koi swimming in the lower pond.
