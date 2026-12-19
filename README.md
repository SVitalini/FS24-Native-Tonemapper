# FS24 Native Tonemapper

A ReShade add-on that replaces the tone mapping of Microsoft Flight Simulator 2024: the last step that
turns the simulator's HDR image into the picture on your screen. It works inside FS24's own
tone-mapping shader, so there is no extra image pass, and FS24 keeps its lighting, auto exposure and
white balance. Everything is controlled from an app in the in-sim EFB tablet.

**Download:** [latest release](https://github.com/SVitalini/FS24-Native-Tonemapper/releases/latest)
(also on flightsim.to).

This repository holds the official release downloads and their documentation. The source code is not
published here.

## Features

- **Natural eye** (default): modeled on how the eye sees. Colors and contrast follow the real light
  level, skies keep natural colors, whites and greys stay neutral, and highlights keep detail.
- **Film**: a cinema camera on Kodak and Fujifilm film, simulated from the film stocks' spectral data
  (Vision3 250D and 500T, Eterna 250D, on 2383 or 2393 print).
- **HDR10**: with HDR on in FS24, highlights up to the peak brightness of your display. Paper white and
  peak come from FS24's HDR calibration or from two sliders.
- **Custom curve** and **FS24 + adjustments** (FS24's own image with the image adjustments).
- Image adjustments, darker nights, eye simulation, camera effects, 30 named presets, a side-by-side
  comparison with FS24, an exposure check and HDR captures.

## Requirements

- Microsoft Flight Simulator 2024 on Windows 10/11 x64, DirectX 12, SDR or HDR10 output.
- [ReShade](https://reshade.me) 6.8 or newer **with full add-on support**, installed for FS24.
- Microsoft Visual C++ Redistributable x64 (usually already installed).
- No Camera FX Off or other tone-mapping replacement at the same time.

## Installation

1. Close FS24.
2. Download `FS24_Native_Tonemapper_<version>.zip` from the
   [releases](https://github.com/SVitalini/FS24-Native-Tonemapper/releases) and extract it.
3. Double-click `Install FS24 Native Tonemapper.cmd` and confirm the game folder and Community folder
   it finds. It copies the add-on, prepares the shaders and keeps your settings.
4. Start FS24, open "FS24 Native Tonemapper" in the tablet and press **On**.

**With OptiShade:** OptiShade can install the official release for you. It downloads it unchanged
from this repository's releases (see the license).

The README.txt in the download covers updates after a simulator update, troubleshooting and
uninstalling.

## Support

Problems and feedback: [Discord](https://discord.gg/c2h2G5yMQ7). Please include
`FS24NativeTonemapper-diagnostics.txt` from the game folder and `ReShade.log`.

If you like the add-on: [Buy me a coffee](https://buymeacoffee.com/lupo_ch) or
[PayPal](https://paypal.me/SandroVitalini).

## License

Copyright (c) 2026 Sandro Vitalini. All rights reserved.

The FS24 Native Tonemapper is proprietary software, licensed under the PolyForm Strict License 1.0.0
with additional permissions ([LICENSE.md](LICENSE.md)):

- You may install and use it for any noncommercial purpose.
- You may not redistribute it (no re-uploads, mirrors, repacks or bundles) and may not publish changed
  versions.
- Screenshots, videos and live streams, also monetized ones, are allowed.
- OptiShade may install the official release for its users, downloaded unchanged from this
  repository's releases and free of charge.

GitHub lets anyone fork a public repository. A fork contains only these documents, not the add-on,
and gives no further rights.

Third-party parts keep their own licenses; the notices are in the download
(`FS24NativeTonemapper\licenses\NOTICES.txt`). Microsoft Flight Simulator is a trademark of Microsoft
Corporation; Kodak, Vision3 and Vision Premier are trademarks of Eastman Kodak Company; Fujifilm and
Eterna are trademarks of FUJIFILM Corporation. This is an independent project, not affiliated with or
endorsed by Microsoft, Asobo Studio, Eastman Kodak Company, FUJIFILM Corporation or ReShade.
