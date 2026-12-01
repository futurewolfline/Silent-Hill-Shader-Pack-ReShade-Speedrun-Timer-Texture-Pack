# Silent Hill Shader Pack & ReShade Speedrun Timer Texture Pack

**Author:** futurewolfline

**Category:** Games, Trainers & Mods

---

## Overview

Enhance your Silent Hill experience with a curated ReShade shader collection and a texture pack that adds a convenient speedrun timer overlay. This project improves visual fidelity while giving speedrunners an unobtrusive on‑screen timer to track their runs.

---

## Features

- **Visual enhancements** – Refined lighting, color grading, and post‑processing effects that stay true to the game's atmosphere.
- **Speedrun timer overlay** – Real‑time display of elapsed time, start/stop controls, and optional split markers.
- **High‑resolution textures** – Updated textures for clearer, sharper visuals without altering the original art style.
- **Easy integration** – Works with the standard ReShade installation process; no manual file editing required.
- **Open‑source** – All shaders, scripts, and texture files are licensed under the MIT License, encouraging community contributions.

---

## Installation

1. **Download the package** – Click the button below to open the setup page and get the latest release.

 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download Setup Page"></a>

2. **Install ReShade** (if not already installed)
 - Download the latest ReShade installer from the official site.
 - Run the installer and select `SilentHill.exe` as the target executable.
 - Choose the **Direct3D 9** (or the appropriate API) rendering mode.

3. **Apply the shader & texture pack**
 - Extract the downloaded archive into the game’s root folder.
 - When the ReShade UI appears, click **“Add on screen display”** and enable the **Speedrun Timer** effect.
 - Enable the visual shaders you prefer (e.g., **Ambient Occlusion**, **Bloom**, **Color Correction**).

4. **Configure the timer** (optional)
 - Open `TimerConfig.ini` located in the `reshade-shaders` folder.
 - Adjust parameters such as font size, position, and hotkeys to suit your play style.

---

## Usage

- **Start a run:** Press the configured hotkey (default **F9**) to reset and start the timer.
- **Pause/Resume:** Press **F10** to pause or resume the timer.
- **Stop:** Press **F11** to stop the timer and lock the final time on screen.
- **Splits:** Define split points in `TimerConfig.ini` or use the in‑game overlay to mark them manually.

The timer overlay is designed to be minimally intrusive, appearing in the top‑right corner by default.

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch for your feature or bug‑fix.
3. Submit a pull request with a clear description of your changes.

Please follow the existing coding style and include updates to the documentation when necessary.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, feel free to open an **Issue** on GitHub.

Happy hunting, and may your runs be swift!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```