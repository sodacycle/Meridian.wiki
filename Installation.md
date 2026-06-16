# Installation

## Requirements

| Dependency | Minimum version |
|---|---|
| Qt | 6.4 |
| CMake | 3.16 |
| C++ compiler | C++17 (GCC 10 / Clang 13 or later) |
| Qt modules | Core, Widgets, Quick, QuickControls2, Network, Concurrent, Positioning |

---

## Linux

### Arch Linux / CachyOS / Manjaro

```bash
sudo pacman -S qt6-base qt6-declarative qt6-quickcontrols2 qt6-positioning cmake gcc
```

### Ubuntu 24.04+

```bash
sudo apt install qt6-base-dev qt6-declarative-dev qt6-quickcontrols2-dev \
                 qt6-positioning-dev cmake g++
```

### Desktop environment extras

| Desktop | Package | What it provides |
|---|---|---|
| KDE Plasma | *(built-in)* | Full Breeze theming, native file picker |
| GNOME | `qt6-platformtheme-gtk3` (Arch) / `qt6-gtk-platformtheme` (Ubuntu) | GTK colour scheme, native file picker |
| XFCE / Cinnamon / MATE | same as GNOME | GTK colour scheme, native file picker |
| Wayland | `qt6-wayland` | Native Wayland rendering and HiDPI scaling |

---

## Building from Source (Linux)

```bash
git clone https://github.com/sodacycle/Meridian.git
cd Meridian
cmake --preset default        # configures Release build in ./build
cmake --build build --parallel
./build/bin/Meridian
```

A `debug` preset is also available:

```bash
cmake --preset debug
cmake --build build-debug --parallel
```

CMake presets are defined in [`CMakePresets.json`](https://github.com/sodacycle/Meridian/blob/master/CMakePresets.json).

> **In-source builds are blocked.** Always pass an explicit `-B <dir>` or use a preset.

---

## AppImage (portable Linux build)

The `build-appimage.sh` script produces a self-contained AppImage that runs on any x86-64 Linux without Qt installed:

```bash
bash build-appimage.sh
```

On first run the script downloads `linuxdeploy` and `appimagetool` into `tools/` (cached for future runs), compiles a Release binary, bundles all Qt libraries and QML modules, and writes `Meridian-x86_64.AppImage` to the project root.

To repackage without recompiling:

```bash
bash build-appimage.sh --skip-build
```

---

## Windows

Meridian compiles on Windows without code changes. Qt handles all platform differences automatically (native file picker, title bar, networking).

**Prerequisites:** Qt 6.6+ installer (MSVC or MinGW 64-bit), CMake 3.16+.

```powershell
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel --config Release
```

After building, run `windeployqt6` on the output binary to copy all required Qt DLLs and QML modules alongside the executable for distribution.

---

## Settings Location

Persistent settings (last-used directory, temperature unit, etc.) are stored via `QSettings` at:

| Platform | Path |
|---|---|
| Linux | `~/.config/Meridian/Meridian.conf` |
| Windows | Registry: `HKCU\Software\Meridian\Meridian` |
