# Meridian — Astrophotography Session Manager

Meridian is a desktop application for astrophotographers. It scans a folder tree of FITS files, builds a searchable session database, and helps you plan future imaging sessions — all without copying files or requiring Python or external processing tools.

Built with **Qt 6 / QML** and **C++17**, it runs natively on Linux and Windows with full support for KDE Plasma, GNOME, and Wayland.

![Meridian dashboard](images/dashboard.png)

*See the full [[Screenshots]] tour for the Image Viewer, culling, stacking, and planner.*

---

## Features at a Glance

| Feature | Summary |
|---|---|
| **FITS Scanner** | Recursively scans for `.fit`/`.fits` files and parses headers |
| **Multi-Folder Scan** | Add any number of root directories; all are scanned in one pass |
| **Metadata Table** | Sortable, filterable table of all FITS header fields |
| **Target Summary** | Per-object aggregates: total exposure, sub count, filters, equipment |
| **Calibration Summary** | Darks, flats, and bias grouped by temperature/binning |
| **Imaging Calendar** | Month view with moon phase and historical weather overlay |
| **Observation Planner** | Tonight's visible objects ranked by peak altitude (pure C++ math) |
| **DSO Catalog** | Built-in NGC/IC/Messier catalog with 13 000+ objects |
| **Image Viewer** | Tabbed in-app workspace (Viewer / Files / Culling) with asinh stretch, denoising, and rejection workflow |
| **Thumbnail Strip** | Scrollable strip of every image viewed this session with rejection status |
| **Rejection Persistence** | Rejection marks saved as `.mrj` sidecar files; survive app restarts |
| **Catalog Breakdown** | Imaging history grouped by catalog (Messier, NGC, IC, Sharpless, …) |
| **Wikipedia Lookup** | On-demand Wikipedia lead-image thumbnail shown beside the object stats |
| **File Organiser** | Batch move, Siril prep, JPG cleanup, and empty-folder removal |
| **Export / Reports** | Target Summary or session history as CSV, or a printable HTML report (File → Export) |
| **Seestar S50 Mode** | Filters planner to objects the smart telescope can reach |
| **Light Pollution** | Automatic Bortle/SQM lookup by GPS or FITS coordinates |
| **Frame Culling (Auto-Sort)** *(in development)* | The Image Viewer's Culling tab — analyzes a control image (star detection, FWHM, eccentricity, flux, noise) and can **recommend** one by scoring the frames that match your opened image |

---

## Documentation

- [[Screenshots]] — a visual tour of the app
- [[Installation]] — requirements, build instructions, AppImage
- [[Getting Started]] — first launch, scanning directories, UI overview
- [[Architecture]] — C++/QML structure, services, and data flow
- [[Observation Planner]] — session scheduling, astronomical math, Seestar mode
- [[Image Viewer]] — tabbed viewer workspace, image processing controls, rejection workflow, and thumbnail strip
- [[File Organizer]] — batch file tools and Siril prep
- [[Auto-Sort]] — the Culling tab: control-image analysis and control-image recommendation
- [[Roadmap]] — current status and planned features
- [[Release Notes 1.0.4a]] — changelog for version 1.0.4a (latest)
- [[Release Notes 1.0.3a]] — changelog for version 1.0.3a
- [[Release Notes 1.0.2a]] — changelog for version 1.0.2a

---

## Current Status

Version **1.0.4a** — all core features are implemented and working on Linux. Windows builds are supported via the same CMake configuration. See [[Roadmap]] for planned improvements.

---

## Quick Links

- [Source code](https://github.com/sodacycle/Meridian)
- [Report a bug](https://github.com/sodacycle/Meridian/issues)
- [License (MIT)](https://github.com/sodacycle/Meridian/blob/master/LICENSE)
