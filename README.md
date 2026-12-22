# By Ketpesh — Live Wallpapers Collection

A curated collection of **6 interactive, 100% offline Web / WebGL / ASCII live wallpapers** crafted by **Ketpesh** — ready for **Wallpaper Engine**, **Steam Workshop**, **Lively Wallpaper**, and modern web browsers.

---

## Collection

| Preview | Wallpaper | Highlights | Tags | Pack |
| :---: | :--- | :--- | :--- | :---: |
| <img src="wallpapers/ascii_black_hole/preview.jpg" width="140" alt="ASCII Black Hole"> | **[ASCII Black Hole](wallpapers/ascii_black_hole/)** | Relativistic black hole with gravitational lensing rendered in real-time ASCII art, interactive 3D camera, and configurable clock widget. | `Space` `Sci-Fi` | [Download ZIP](packs/01_ASCII_Black_Hole_Ketpesh.zip) |
| <img src="wallpapers/pixel_fauna/preview.jpg" width="140" alt="Pixel Fauna"> | **[Pixel Fauna](wallpapers/pixel_fauna/)** | Luminous ASCII & pixel-art creatures (butterfly, turtle, koi, dragonfly, jellyfish) with shimmering grid trails and a procedural custom creature generator. | `Pixel art` `Animal` `Relaxing` | [Download ZIP](packs/02_Pixel_Fauna_Ketpesh.zip) |
| <img src="wallpapers/starburst_wallpaper/preview.jpg" width="140" alt="Starburst"> | **[Starburst — Minimal Light Streak](wallpapers/starburst_wallpaper/)** | 4-point WebGL starburst & diagonal light streak with 4 style variants, pendulum/spin motion, converging echo rays, click burst, and audio-reactive glow. | `Abstract` `Sci-Fi` | [Download ZIP](packs/03_Starburst_Ketpesh.zip) |
| <img src="wallpapers/stellar_eclipse_halo/preview.jpg" width="140" alt="Eclipse Halo"> | **[Eclipse Halo — Stellar Collection](wallpapers/stellar_eclipse_halo/)** | Total solar eclipse in WebGL with flowing plasma corona, diamond ring flare, 6 color presets, click flare, and adaptive bass reactivity. | `Space` `Abstract` `Sci-Fi` | [Download ZIP](packs/04_Eclipse_Halo_Ketpesh.zip) |
| <img src="wallpapers/stellar_binary_stars/preview.jpg" width="140" alt="Binary Stars"> | **[Binary Stars — Stellar Collection](wallpapers/stellar_binary_stars/)** | 3D tilted orbiting binary star system with curved luminous bridge, orbit trace, dual-tone palettes, and audio-reactive pulse. | `Space` `Abstract` `Sci-Fi` | [Download ZIP](packs/05_Binary_Stars_Ketpesh.zip) |
| <img src="wallpapers/stellar_supernova_prism/preview.jpg" width="140" alt="Supernova Prism"> | **[Supernova Prism — Stellar Collection](wallpapers/stellar_supernova_prism/)** | 6-point crystal star with counter-rotating prismatic rosette rays, volumetric nebula cloud, distant starfield, and audio bass reactivity. | `Space` `Abstract` `Sci-Fi` | [Download ZIP](packs/06_Supernova_Prism_Ketpesh.zip) |

---

## Wallpaper Engine & Steam Workshop Compliance

Every project under [`wallpapers/`](wallpapers/) is self-contained and strictly conforms to Wallpaper Engine & Steam Workshop requirements:

- **100% offline & zero external requests** — single self-contained `index.html` with no CDN dependencies or remote fonts.
- **Full Wallpaper Engine API** — `applyUserProperties`, `applyGeneralProperties` (FPS limit), `setPaused` (zero CPU/GPU usage when paused), and `wallpaperRegisterAudioListener` on audio-reactive wallpapers.
- **Clean Steam Workshop manifests** — valid UTF-8 `project.json` with official genre tags, `Everyone` content rating, and structured user controls.
- **Optimized previews** — square `512×512` JPEG `preview.jpg` (< 100 KB each, well within Steam's 1 MB limit).

---

## How to Install

### Wallpaper Engine
1. Download any `.zip` from [`packs/`](packs/) (or clone this repo) and extract the project folder from `wallpapers/`.
2. Copy the folder into your Wallpaper Engine projects directory:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\wallpaper_engine\projects\myprojects\
   ```
3. Restart Wallpaper Engine — the wallpaper will appear under **Installed** with its `512×512` preview and full customization controls.

> **Tip:** Do not open `index.html` directly via *Open from File*, or Wallpaper Engine will skip `project.json` settings and `preview.jpg`.

### Publishing to Steam Workshop
1. Open **Wallpaper Engine → Wallpaper Editor → File → Open** and select the project's `project.json`.
2. Go to **Steam → Prepare for Publishing**, review the pre-filled metadata, and click **Publish**.

### Lively Wallpaper / Browser
- **Lively Wallpaper:** Drag and drop any wallpaper's `index.html` into Lively Wallpaper.
- **Browser:** Open `index.html` directly in Chrome, Edge, or Firefox (press `H` to toggle on-screen controls in the Stellar Collection & Pixel Fauna, or `F` for HUD in ASCII Black Hole).

---

## License

MIT License © Ketpesh
