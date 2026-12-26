# Installation

## Download

The current release is **1.2.2**, for [Windows](#windows) and [Linux](#linux).

### Windows

For Windows 10 (version 1809 or newer) and Windows 11, 64-bit. This is the first Windows version. It was tested on Windows 11, with made-up photos and without a real telescope, so please [tell us how it goes](https://github.com/sodacycle/Meridian/issues).

| Download | What it is |
|---|---|
| [Meridian-1.2.2-Windows-Setup.exe](https://github.com/sodacycle/Meridian/releases/download/1.2.2/Meridian-1.2.2-Windows-Setup.exe) | **The installer.** Adds Meridian to the Start menu |
| [Meridian-1.2.2-Windows.zip](https://github.com/sodacycle/Meridian/releases/download/1.2.2/Meridian-1.2.2-Windows.zip) | Without installing: unpack it and start `Meridian.exe` in the `bin` folder |

Not sure? Take the installer. Nothing else has to be installed, and it does not need an administrator.

**If Windows warns you.** The files are not signed, so Windows may say **Windows protected your PC**. If you downloaded the file from the links above, choose **More info**, then **Run anyway**. Do not do this with a copy from another website.

**Where to keep your photos.** On many computers Windows copies the **Pictures** folder to OneDrive. A night of photos can be several gigabytes, so pick a folder outside it, for example `C:\Astro`, or another drive.

**New versions.** Meridian tells you when there is one and opens the download page. Close Meridian and run the new installer. Your settings and photos stay as they are. With the .zip, unpack the new one and delete the old folder.

**Removing it.** Open **Settings ▸ Apps ▸ Installed apps**, find Meridian and choose **Uninstall**. Your photos and settings stay.

### Linux

There are two files, made from the same code. They look and work the same.

| Download | Your Linux system | Your processor |
|---|---|---|
| [Meridian-x86_64.AppImage](https://github.com/sodacycle/Meridian/releases/download/1.2.2/Meridian-x86_64.AppImage) | **Almost any**, old or new: Ubuntu 20.04, Debian 10, Linux Mint 20, Fedora 29, SteamOS 3.9, and everything newer | Any 64-bit Intel or AMD, old or new |
| [Meridian-CachyOS-x86_64.AppImage](https://github.com/sodacycle/Meridian/releases/download/1.2.2/Meridian-CachyOS-x86_64.AppImage) | **CachyOS.** Should also work on Arch Linux, EndeavourOS, Garuda, Manjaro, openSUSE Tumbleweed, Fedora 45 and Ubuntu 26.10, all fully updated | From about 2013 or newer |

Not sure? Take the first one. It runs on new computers just as well.

Nothing else has to be installed. Make the file executable and start it:

```bash
chmod +x Meridian-x86_64.AppImage
./Meridian-x86_64.AppImage
```

For macOS there is no download yet. Meridian still needs testing and some fixes there. If you want to try it anyway, build it as described below.

---

## Which AppImage to use

`Meridian-x86_64.AppImage` is the safe choice for everyone, on old and new computers alike. It needs glibc 2.28 or newer, which nearly every desktop Linux released since 2019 has.

`Meridian-CachyOS-x86_64.AppImage` is made with the newer Qt and the faster packages of CachyOS. That is why it needs both a very up-to-date Linux system and a processor that is not too old:

- glibc 2.44 or newer
- the C++ library (libstdc++) of GCC 16.1 or newer
- a processor with x86-64-v3: most Intel Core from the 4th generation (2013) on, and all AMD Ryzen. Many Pentium, Celeron and Atom processors do not have it

| Linux system | `Meridian-x86_64` | `Meridian-CachyOS-x86_64` |
|---|---|---|
| CachyOS | Works, tested | Works, tested |
| Arch Linux, EndeavourOS, Garuda, Manjaro, openSUSE Tumbleweed | Should work | Should work when fully updated |
| Fedora | 29 or newer should work | 45 or newer should work |
| Ubuntu | 20.04 or newer should work | 26.10 or newer should work |
| Linux Mint | 20 or newer should work | Up to 22: does not start |
| Debian | 10 or newer should work | Up to 13: does not start |
| SteamOS | 3.9 should work | 3.9: does not start |
| AlmaLinux, Rocky Linux, Red Hat | 8 or newer. Tested inside AlmaLinux 8 | Up to 9: does not start |

"Should work" and "does not start" come from comparing library versions in December 2026, not from trying each system.

To check a computer for the CachyOS file, run these two commands. The first should say 2.44 or higher, the second should print a line with `supported`:

```bash
ldd --version | head -n 1
/lib64/ld-linux-x86-64.so.2 --help | grep x86-64-v3
```

---

## What to expect from your drive

Your photos can be on any drive. An SSD is the most comfortable, but an external hard drive over USB works well too: looking at photos feels nearly the same, and only the jobs that read many whole photos take longer.

Measured with Meridian 1.2.0 and 1,944 photos of about 4 MB each:

| | NVMe SSD | SATA SSD | External hard drive over USB |
|---|---|---|---|
| Opening a photo | 0.3 seconds | 0.3 seconds | 0.3 seconds |
| Opening Meridian again with **Resume** | 1.8 seconds | 1.8 seconds | 1.8 seconds |
| Reading the details of all photos, the first time only | 0.6 seconds | 0.5 seconds | 17 seconds |
| **Check photos** with 200 photos | 1.6 seconds | 1.8 seconds | 19 seconds |
| Combining 200 photos of one object | 8 seconds | 8 seconds | 17 seconds |
| Combining 200 photos of a mosaic | 11 seconds | 12 seconds | 12 seconds |

**Copying from a Seestar** goes at the speed of the telescope, about 27 MB per second. Copying and sorting 1.4 GB took 54 seconds to the NVMe SSD and just over a minute to the SATA SSD, so a faster drive helps little.

- The very first look at a folder on a hard drive takes a few seconds more than the table shows.
- Plug an external drive into a USB 3 port. A USB 2 port or hub makes any drive slow.
- Finished pictures were saved to the NVMe SSD each time, also when the photos were on another drive.

These are single drives in one computer, so yours will differ: a Samsung 970 EVO (NVMe), a Samsung 840 (SATA) and a WD Elements 4 TB hard drive on USB 3, with an AMD Ryzen 5 3600 and 32 GB of memory. Hard drives inside the computer, memory cards, network drives and copying to a hard drive were not measured.

---

## What you need to build it

| | Minimum |
|---|---|
| Qt | 6.6 |
| CMake | 3.16 |
| Compiler | Any with C++17: GCC 10, Clang 13, Visual Studio 2019 |
| Qt parts | Core, Widgets, Quick, Quick Controls, Network, Concurrent, Positioning, SQL with SQLite, and Linguist tools for the translations |

Without the Linguist tools Meridian still builds, but only in English.

### Linux packages

**Arch, CachyOS, Manjaro**

```bash
sudo pacman -S --needed base-devel cmake qt6-base qt6-declarative qt6-positioning qt6-svg qt6-tools
```

**Debian 13, Ubuntu 26.04 and newer**

```bash
sudo apt install build-essential cmake qt6-base-dev qt6-declarative-dev qt6-positioning-dev \
  qt6-l10n-tools qt6-tools-dev libqt6sql6-sqlite qt6-svg-plugins qml6-module-qtcore \
  qml6-module-qtquick-controls qml6-module-qtquick-layouts qml6-module-qtquick-templates \
  qml6-module-qtquick-window qml6-module-qtqml-workerscript
```

**Fedora**

```bash
sudo dnf install gcc-c++ cmake qt6-qtbase-devel qt6-qtdeclarative-devel qt6-qtpositioning-devel \
  qt6-qtsvg qt6-qttools-devel
```

**openSUSE Tumbleweed**

```bash
sudo zypper install gcc-c++ cmake qt6-base-devel qt6-declarative-devel qt6-quickcontrols2-devel \
  qt6-positioning-devel qt6-linguist-devel qt6-sql-sqlite
```

**Older systems.** Debian 12, Ubuntu 24.04, Linux Mint 22 and openSUSE Leap 15 come with a Qt that is too old. Get Qt 6.6 or newer from the [Qt installer](https://www.qt.io/download-qt-installer) and add `-DCMAKE_PREFIX_PATH=/path/to/Qt/6.x/gcc_64` to the first `cmake` command.

---

## Build on Linux

```bash
git clone https://github.com/sodacycle/Meridian.git
cd Meridian
cmake --preset default
cmake --build build --parallel
./build/bin/Meridian
```

For a build with debugging information, use `cmake --preset debug` and then `cmake --build build-debug --parallel`.

### Make an AppImage

| Script | Makes | Runs on |
|---|---|---|
| `./build-universal-appimage.sh` | `Meridian-x86_64.AppImage` | Almost any Linux system released since 2019 |
| `./build-appimage.sh` | On CachyOS, `Meridian-CachyOS-x86_64.AppImage` | CachyOS and [similar up-to-date systems](#which-appimage-to-use) |

The second script packs the Qt and KDE parts of the system it runs on, and names the file after that system. Made on another system, the file has other needs than the ones listed here.

The universal script builds inside a small copy of AlmaLinux 8, with the Qt that qt.io publishes. It needs no administrator rights and installs nothing: everything stays in `tools/universal/`. The first run downloads about 600 MB. Add `--test` to run Meridian's tests in there instead.

Both scripts take `--skip-build` to package again without compiling, and say at the end which version of glibc the file needs.

### Following your desktop's look

**Settings ▸ Use my desktop's colours and controls** follows KDE Plasma or a GTK desktop such as GNOME. In a build of your own this uses the parts installed on your system. On Debian and Ubuntu the GTK part is a package of its own, `qt6-gtk-platformtheme`. On Wayland, install `qt6-wayland` if your system does not have it yet.

---

## Build on Windows

1. Install Qt 6.6 or newer with the [Qt installer](https://www.qt.io/download-qt-installer). Choose the **MSVC 64-bit** kit and tick **Qt Positioning**.
2. Install [Visual Studio](https://visualstudio.microsoft.com/) with **Desktop development with C++**. CMake comes with it.
3. In PowerShell:

```powershell
git clone https://github.com/sodacycle/Meridian.git
cd Meridian
.\build-windows.ps1
```

The finished program is in `dist\Meridian`, with everything it needs. If the script does not find Qt, add `-QtPath "C:\Qt\6.8.0\msvc2022_64"` with your own folder.

---

## Build on macOS

> Still needs testing and some fixes, planned for a future release. If you try it, please [report](https://github.com/sodacycle/Meridian/issues) how it goes.

```bash
xcode-select --install
brew install qt cmake
git clone https://github.com/sodacycle/Meridian.git
cd Meridian
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$(brew --prefix qt)"
cmake --build build --parallel
open build/bin/Meridian.app
```

To give the app to someone else, bundle Qt with it first:

```bash
$(brew --prefix qt)/bin/macdeployqt build/bin/Meridian.app -qmldir=qml
```

---

## Run the tests

```bash
cmake -S . -B build-tests -DMERIDIAN_BUILD_TESTS=ON
cmake --build build-tests --parallel
ctest --test-dir build-tests --output-on-failure
```

The tests make their own star fields. Two settings are optional: `MERIDIAN_SAMPLE_DIR` names a folder of real photos to check as well (they are only read), and `MERIDIAN_ROUNDS=20` repeats the feature tests 20 times.

---

## Updating and removing

Your settings, plans and last session are kept in your user folder, not in the program. A new version carries on where the old one left off.

### Updates

From 1.1.1 on, Meridian looks on GitHub for a new version each time it opens. It only tells you, and changes nothing until you press **Update now**.

![Meridian asks whether you want the new version](images/update-available.webp)

- **Update now** downloads the file for your system, checks that it arrived intact and that it starts on your computer, and then puts it in place of the old one, under the same name. You can carry on working, and stop it at any point.
- **Meridian is never updated while it is busy** copying, counting, sorting, reading, checking, combining or saving. The question waits until that is finished, also when another Meridian window is the busy one. An update you have started stops for that time and then carries on where it was.
- The old version stays next to it as a file ending in `.previous` until the new one has started properly. Then Meridian removes it. If the new one does not open, delete it, take `.previous` off the end of the old file's name and start that.
- **Later** asks again the next time you open Meridian. **Skip this version** waits for the one after it.
- **Settings ▸ Updates** has **All updates**, **Only big updates** (such as 1.2 or 2.0, but not 1.1.2) and **Don't check**. **Check now** works with each of them, and so does **Help ▸ Check for Updates**.

![Updates in Settings](images/settings-updates.webp)

If the file is in a folder you cannot write to, or you built Meridian yourself, it opens the download page instead.

**From 1.1.0 or older**, download the new file yourself once. After that Meridian can do it for you.

### Removing

To remove Meridian, delete the program and the [[files listed here|Privacy and Data#where-your-settings-and-session-are]].
