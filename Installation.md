# Installation

## Requirements

| Dependency | Minimum version |
|---|---|
| Qt | 6.4 |
| CMake | 3.16 |
| C++ compiler | C++17 (GCC 10 / Clang 13 / MSVC 2019 or later) |
| Qt modules | Core, Widgets, Quick, QuickControls2, Network, Concurrent, Positioning |

---

## Linux

### Arch Linux / CachyOS

```bash
sudo pacman -S qt6-base qt6-declarative qt6-quickcontrols2 qt6-positioning cmake gcc
```

### Manjaro

```bash
sudo pamac install qt6-base qt6-declarative qt6-quickcontrols2 qt6-positioning cmake gcc
```

### Ubuntu 24.04+

```bash
sudo apt install qt6-base-dev qt6-declarative-dev qt6-quickcontrols2-dev \
                 qt6-positioning-dev cmake g++
```

### Ubuntu 22.04

Qt 6.4 is not in the default 22.04 repositories. Install from the [Qt online installer](https://www.qt.io/download-qt-installer) (free account required), then build normally. Alternatively, add the `ubuntu-toolchain-r/test` PPA and use the Qt 6 packages from it if available for your system.

### Debian 12 (Bookworm)

```bash
sudo apt install qt6-base-dev qt6-declarative-dev qt6-quickcontrols2-dev \
                 qt6-positioning-dev cmake g++
```

### Debian 11 (Bullseye)

Qt 6.4 is not available in Bullseye's repositories. Use the [Qt online installer](https://www.qt.io/download-qt-installer) to obtain Qt 6.6+ and build from source using CMake directly (skip the `--preset` flag and pass `-DCMAKE_PREFIX_PATH=/path/to/Qt/6.x/gcc_64` instead).

### Linux Mint 21+

Linux Mint 21 is based on Ubuntu 22.04 — see the Ubuntu 22.04 note above. Linux Mint 22 is based on Ubuntu 24.04 and can use the Ubuntu 24.04 instructions directly.

```bash
sudo apt install qt6-base-dev qt6-declarative-dev qt6-quickcontrols2-dev \
                 qt6-positioning-dev cmake g++
```

### Fedora 39+

```bash
sudo dnf install qt6-qtbase-devel qt6-qtdeclarative-devel \
                 qt6-qtquickcontrols2-devel qt6-qtpositioning-devel \
                 cmake gcc-c++
```

### openSUSE Tumbleweed

```bash
sudo zypper install qt6-base-devel qt6-declarative-devel \
                    qt6-quickcontrols2-devel qt6-positioning-devel \
                    cmake gcc-c++
```

### openSUSE Leap 15.5+

```bash
sudo zypper install qt6-base-devel qt6-declarative-devel \
                    qt6-quickcontrols2-devel qt6-positioning-devel \
                    cmake gcc-c++
```

If Qt 6.4+ is not available in your Leap version's repositories, use the [Qt online installer](https://www.qt.io/download-qt-installer).

### Gentoo

```bash
sudo emerge --ask dev-qt/qtbase:6 dev-qt/qtdeclarative:6 \
                  dev-qt/qtpositioning:6 dev-libs/cmake
```

### NixOS

Add the following to your `configuration.nix` or `shell.nix`:

```nix
buildInputs = with pkgs; [
  qt6.qtbase
  qt6.qtdeclarative
  qt6.qtquickcontrols2
  qt6.qtpositioning
  cmake
  gcc
];
```

---

### Desktop Environment Extras (Linux)

| Desktop | Package to install | What it provides |
|---|---|---|
| KDE Plasma | *(built-in)* | Full Breeze theming, native file picker |
| GNOME | `qt6-platformtheme-gtk3` (Arch) / `qt6-gtk-platformtheme` (Ubuntu/Debian/Fedora) | GTK colour scheme, native GNOME file picker |
| XFCE / Cinnamon / MATE | same as GNOME | GTK colour scheme, native file picker |
| Wayland | `qt6-wayland` (Arch) / `qt6-wayland` (Ubuntu/Debian) / `qt6-qtwayland-devel` (Fedora) | Native Wayland rendering and HiDPI scaling |

Meridian detects the running desktop at startup and applies the correct theme plugin automatically.

---

## Building from Source (Linux / macOS)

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

A pre-built AppImage is available on the [Releases page](https://github.com/sodacycle/Meridian/releases/). Download, make executable, and run — no Qt installation required:

```bash
chmod +x Meridian-x86_64.AppImage
./Meridian-x86_64.AppImage
```

### Build your own AppImage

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

## macOS

Meridian compiles on macOS without code changes. Qt handles platform differences (native macOS file picker, title bar integration, and networking) automatically.

### Prerequisites

Install [Homebrew](https://brew.sh/) if not already present, then:

```bash
brew install qt cmake
```

This installs Qt 6 and CMake. Xcode Command Line Tools are also required:

```bash
xcode-select --install
```

### Build

```bash
git clone https://github.com/sodacycle/Meridian.git
cd Meridian
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH="$(brew --prefix qt)"
cmake --build build --parallel
open build/bin/Meridian.app
```

### Creating a distributable .app bundle

After building, use `macdeployqt` to bundle all required Qt frameworks and QML modules:

```bash
$(brew --prefix qt)/bin/macdeployqt build/bin/Meridian.app -qmldir=qml
```

The resulting `Meridian.app` can be copied to `/Applications` or distributed as a `.dmg`.

> **Apple Silicon (M1/M2/M3):** Homebrew installs native ARM64 Qt on Apple Silicon. The build above produces a native ARM64 binary. For a universal binary targeting both architectures, add `-DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"` to the cmake configure step and ensure you have a universal Qt build.

---

## Windows

Meridian compiles on Windows without code changes. Qt handles all platform differences automatically (native file picker, title bar, networking).

### Prerequisites

1. Download and run the [Qt Online Installer](https://www.qt.io/download-qt-installer) (free Qt account required)
2. Select **Qt 6.6+** with the **MSVC 2019 64-bit** or **MinGW 64-bit** component
3. Install [CMake 3.16+](https://cmake.org/download/) and add it to PATH
4. Install [Visual Studio 2019+](https://visualstudio.microsoft.com/) (for MSVC) or use the MinGW toolchain bundled with Qt

### Build (MSVC, PowerShell)

```powershell
git clone https://github.com/sodacycle/Meridian.git
cd Meridian
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release `
      -DCMAKE_PREFIX_PATH="C:\Qt\6.6.0\msvc2019_64"
cmake --build build --parallel --config Release
```

Adjust `CMAKE_PREFIX_PATH` to match your Qt installation directory.

### Build (MinGW, PowerShell)

```powershell
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release `
      -DCMAKE_PREFIX_PATH="C:\Qt\6.6.0\mingw_64" `
      -G "MinGW Makefiles"
cmake --build build --parallel
```

### Deploying for Distribution

After building, run `windeployqt6` to copy all required Qt DLLs and QML modules alongside the executable:

```powershell
C:\Qt\6.6.0\msvc2019_64\bin\windeployqt6.exe --qmldir qml build\bin\Meridian.exe
```

The `build\bin\` folder can then be zipped and distributed, or used as the source for an installer (e.g. NSIS or Inno Setup).

---

## Settings Location

Persistent settings (last-used directory, temperature unit, night schedule, etc.) are stored via `QSettings` at:

| Platform | Path |
|---|---|
| Linux | `~/.config/Meridian/Meridian.conf` |
| macOS | `~/Library/Preferences/meridian.app.Meridian.plist` |
| Windows | Registry: `HKCU\Software\Meridian\Meridian` |
