# MouseHWheel — Horizontal Mouse Wheel Customizer for Windows

Lightweight standalone Windows C++ Win32 utility (~295 KB, zero runtime dependencies, runs in the system tray) supporting any mouse with a horizontal scroll wheel (UGREEN, Logitech, Razer, etc.).

## Download

- Download the latest **`MouseHWheel-v1.0.2.exe`** from **[Releases (latest)](https://github.com/tba150990/MouseHWheel-Release/releases/tag/latest)**.
- Built-in auto-updater checks `tba150990/MouseHWheel-Release` and updates in place.

## Features

- **EN / VI Language Support** (defaults to **English** on first launch; switchable anytime).
- **Global Enable/Disable**, **Default Sensitivity (10% – 300%)**, **Default Invert**, **Start with Windows**.
- **`Ctrl + Horizontal Wheel`**: instant **2x speed boost**.
- **4-Tier Scroll Engine**:
  - **Browsers / VS Code / UWP**: Native pass-through or smooth DPI scaling.
  - **Microsoft Excel (2007–365)**:
    - Hover worksheet table: COM `SmallScroll`.
    - Hover bottom worksheet tab bar or hold `Shift + Horizontal Wheel`: COM `ScrollWorkbookTabs`.
  - **File Explorer & Win32 Scrollbars**: pixel-calibrated `WM_HSCROLL` (`WS_HSCROLL`, `ScrollBar`, `CtrlNotifySink`).
  - **PDF & EDA/CAD (Altium, OrCAD, Allegro, KiCad, AutoCAD...)**: UI Automation & atomic `Shift + Wheel` (no stuck Shift, no `0xE8`).
- **Per-Application Rules**: Add from `.exe`, running apps, or process name; choose `Auto / Native / WM_HSCROLL / Shift + Wheel / Excel COM / Off`, custom sensitivity, and per-app invert.

## License

MIT License — see [LICENSE](LICENSE). Copyright © 2026 [@tba150990](https://github.com/tba150990).