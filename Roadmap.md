# Roadmap

**1.1.1** is out. See [[Release Notes 1.1.1]] for what it brings, and [[Release Notes 1.1.0]] for the big change before it.

## Still to be tried for real

These parts are built and pass their tests, but the tests use made-up photos or stand-ins. If you can try one of them, please [tell us how it went](https://github.com/sodacycle/Meridian/issues).

| What | So far |
|---|---|
| **Windows** | It builds. Testing and some fixes are planned for a future release |
| **macOS** | It builds. Testing and some fixes are planned for a future release |
| **Other Linux systems** | Used on CachyOS. The AppImage for everyone is also built and tested inside AlmaLinux 8 |
| **Automatic builds** | Working for Linux. On Windows and macOS Meridian builds, but some of the automatic tests fail |
| **Siril on Windows and macOS** | Works with Siril 1.4.2 on Linux |
| **Combining photos of comets** | Tested with made-up comets |
| **Planets and comets** | Checked against NASA's positions, not yet at the telescope |
| **A Seestar over the network** | Tested with folders laid out the same way |
| **Translations** | Not read by native speakers |

## Planned for 1.2

- **More on the sky path.** The path of an object also shows when it gets fully dark, and when the object rises and sets.
- **Sharper corners.** Photos are lined up right to the edges, even when the lens bends the stars there a little.
- **Finer colour** from raw photos, as an option.

Small known problems are listed in the [issues](https://github.com/sodacycle/Meridian/issues).

## How Meridian grew

| Version | Main additions |
|---|---|
| **1.1.1** | Looks for new versions and updates itself |
| **1.1.0** | Copy and sort, one window with an Advanced switch, tips for each section, eight languages, planning anywhere in the world, planets and comets, rebuilt mosaics, drizzle, comets, one-press finish, Siril hand-off |
| **1.0.4a** | Check photos, stacking with calibration and mosaics, saved sessions, reports, help, preferences |
| **1.0.3a** | Detailed sky map, sky paths, week and 3-day calendars, planned times |
| **1.0.2a** | Sky arc, choosing the directions you can see, UTC or local time |
| **1.0.1a** | File dialogs that match the desktop in the AppImage |
| **1.0.0** | Scanning, file details, calendar, photo viewer, planner, file tools |

## Contributing

Bug reports, ideas and corrections to the translations are welcome in the [issues](https://github.com/sodacycle/Meridian/issues).

To contribute code:

1. Fork the repository and make a branch.
2. Follow the C++17 and Qt 6 style in `src/`. Keep calculations and file work in a C++ service, not in QML.
3. Add or extend a test in `tests/`, and run them all.
4. Open a pull request that says what changed and why.

[[Architecture]] explains how the parts fit together.
