# Edge No Bleed

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue.svg)](https://microsoft.com/windows)
[![Windhawk Mod](https://img.shields.io/badge/Windhawk-Mod%20Available-orange.svg)](https://windhawk.net/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A targeted Windows utility and Windhawk mod designed to eliminate persistent 1-2px edge bleed gaps where desktop wallpaper or taskbar borders leak through behind maximized windows and playing videos.

---

## Overview

On Windows 10 and 11, users running dark-mode themes, IDEs, terminals, and browsers frequently notice razor-thin 1-2px lines of desktop wallpaper or bright seams along screen edges and video playback borders.

### Why This Happens

* **DWM Frame Padding & Fractional DPI Rounding:** Windows calculates maximized client coordinates by converting logical device-independent units into physical screen pixels. At fractional display scaling factors (such as 125%, 150%, or 175%), rounding calculations frequently leave a 1-2 physical pixel deficit against the work area, exposing bright desktop wallpaper pixels.
* **Auto-Hide Taskbar 1-2px Peek Strip & Client Inset:** Even when an auto-hide taskbar is collapsed, Windows keeps a 1-2px topmost strip inside the monitor edge, and Chromium/Electron apps shrink their maximized client area by 2px at the bottom. With transparent or styled taskbars, that 2px gap leaks bright desktop wallpaper below dark windows.
* **Hardware Overlay (MPO) Video Edge Seams:** At fractional DPI scaling, browsers promote playing `<video>` elements and hovered video previews into separate DirectComposition Multi-Plane Overlay (MPO) hardware planes, leaving a 1px misalignment seam along the right and bottom video edges that does not appear in screenshots.

---

## How It Works

`Edge No Bleed` runs as a dedicated tool mod within Windhawk without injecting invasive hooks into third-party processes. It monitors window position and state changes via out-of-context WinEvents on a dedicated message-loop worker thread:

1. **Maximized Window Edge Clamping (Default On):** Measures visible frame bounds using `DwmGetWindowAttribute(DWMWA_EXTENDED_FRAME_BOUNDS)` against `MONITORINFO::rcWork` and expands resizable maximized windows by the exact 1-2px discrepancy while safely skipping non-resizable and DPI-unaware fixed-canvas apps.
2. **Seal Hidden Auto-Hide Taskbar Edge (Optional):** When enabled, tucks a collapsed auto-hide taskbar off-screen by its 1-6px peek strip and seals any 1-4px bottom client inset with a click-through, edge-matched cover strip, restoring it automatically when the cursor approaches that edge.
3. **Disable Hardware Overlays & Intel PSR2 (Optional):** Sets `OverlayTestMode=5` (`HKLM\SOFTWARE\Microsoft\Windows\Dwm`) and/or `PSR2Disable=1` on Intel Iris Xe/UHD adapters in a single one-time admin prompt (requires restart/sign-out) to eliminate hardware MPO video, hovered thumbnail, and bottom-edge seams permanently without needing Windows Energy Saver.
4. **Disable Windows Transparency Effects (Optional):** Instantly sets `EnableTransparency=0` in `HKCU` (no admin or restart required) to match Energy Saver's DWM glass/acrylic suppression and restores your original setting automatically when disabled or unloaded.

---

## Comparison With Other Mods

* **Maximized Window Margins:** That mod intentionally adds large margins (10px to 200px, macOS-style) by shrinking the system work area with AppBars. `Edge No Bleed` does the opposite: it eliminates unwanted 1-2px fractional DPI gaps so maximized windows sit completely flush.
* **Classic Maximized Windows Fix:** That mod is exclusively designed for the legacy Classic 3D Theme on Windows 10/11 using region clipping (`SetWindowRgn`). `Edge No Bleed` targets standard modern DWM themes and dark-mode setups.

---

## Installation & Setup

### Windhawk Mod Manager
1. Open Windhawk and navigate to the **Mods** tab.
2. Search for **Edge No Bleed** or import `edge-no-bleed.wh.cpp` in Developer Mode.
3. Click **Install** to activate immediately.

---

## More Mods by Dev-StudioCode

- [Remove Shortcut Arrow Icons](https://windhawk.net/mods/remove-shortcut-arrows)
- [Safe Audio & Headphone Volume Guard](https://windhawk.net/mods/audio-hardware-volume-preset)
- [Bluetooth Auto Toggle](https://windhawk.net/mods/bluetooth-auto-toggle)
- [Bluetooth No Sleep](https://windhawk.net/mods/bluetooth-no-sleep)
- [Virtual Desktop Wallpaper Switch](https://windhawk.net/mods/virtual-desktop-wallpaper-switch)
- [Voicemeeter Auto Output Select](https://windhawk.net/mods/voicemeeter-auto-output-select)
- [ZoneShift - Per-App Timezone Spoofer](https://windhawk.net/mods/zoneshift)
- [TimeTrack](https://windhawk.net/mods/timetrack)

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
