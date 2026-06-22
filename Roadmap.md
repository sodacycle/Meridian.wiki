# Roadmap

## Feature Ledger

The matrix tracks which release each feature shipped in. **1.0b** was the initial beta; **1.0.1a** and **1.0.2a** are the documented stable releases. The **Dev** column reflects the current development state, linked to the most recent commit.

Legend: ✅ present · 🚧 framework only / in progress · — not present.

| Feature | 1.0.1a | 1.0.2a | [Dev](https://github.com/sodacycle/Meridian/commit/70c3397) |
|---|:---:|:---:|:---:|
| FITS Scanner | ✅ | ✅ | ✅ |
| Multi-Folder Scan (add/remove directories, partial results) | ✅ | ✅ | ✅ |
| Metadata Table | ✅ | ✅ | ✅ |
| Target Summary | ✅ | ✅ | ✅ |
| Calibration Summary | ✅ | ✅ | ✅ |
| Imaging Calendar + weather overlay | ✅ | ✅ | ✅ |
| Moon phase calculation | ✅ | ✅ | ✅ |
| Observation Planner (astronomical math) | ✅ | ✅ | ✅ |
| DSO Catalog (13 000+ objects) | ✅ | ✅ | ✅ |
| FITS Image Viewer (stretch, denoise, rejection) | ✅ | ✅ | ✅ |
| JPEG Viewer Support (`.jpg` / `.jpeg` in Image Viewer) | ✅ | ✅ | ✅ |
| Image Rejection Persistence (`.mrj` sidecar files) | ✅ | ✅ | ✅ |
| Thumbnail Strip (viewed images, rejection status) | ✅ | ✅ | ✅ |
| Catalog Breakdown | ✅ | ✅ | ✅ |
| Wikipedia Lookup (thumbnail) | ✅ | ✅ | ✅ |
| File Organiser (move, delete, Siril prep — multi-dir) | ✅ | ✅ | ✅ |
| Seestar USB detection | ✅ | ✅ | ✅ |
| Light Pollution lookup | ✅ | ✅ | ✅ |
| Night Scheduler | ✅ | ✅ | ✅ |
| Linux native build | ✅ | ✅ | ✅ |
| AppImage packaging (KIO workers bundled) | ✅ | ✅ | ✅ |
| Windows build | ✅ | ✅ | ✅ |
| Wayland support | ✅ | ✅ | ✅ |
| Viewable-area compass filter (sectors + min altitude) | — | ✅ | ✅ |
| UTC / AM-PM clock toggle | — | ✅ | ✅ |
| Sky Arc — rise/set bearings, transit label, compass strip | — | ✅ | ✅ |
| Sky Arc — fixed 18:00–06:00 night window | — | ✅ | ✅ |
| `azimuthDeg()` C++ helper | — | ✅ | ✅ |
| Planner timeframe anchored to site longitude (not PC timezone) | — | — | ✅ |
| Comment-free, self-documenting source pass | — | — | ✅ |
| Scan: live file path on progress bar + partial results on Stop | — | — | ✅ |
| Observed Sky Paths (per-target colour altitude arcs, select to highlight) | — | — | ✅ |
| Sky Arc Detailed View (360° dome) | — | — | 🚧 |
| Imaging Calendar month / 7-day / 3-day views | — | — | ✅ |
| Planner calendar density (scheduled-target rows) | — | — | 🚧 |

---

## Planned / In Progress

These are areas being actively considered or worked on. They are not guaranteed or committed to any release timeline.

### Sky Arc Detailed View

A full 360° interactive sky dome, in the style of KStars and other planetarium tools, opening in its own window from a **Detailed View** button beside the Sky Arc in the Observation Planner. The launcher and window framework are already in place (`SkyArcDetailedWindow.qml`); the interactive dome itself is the upcoming work. Planned capabilities:

- Pan and zoom across the whole sky dome
- Live object positions driven by the user's location and timezone
- Horizon, altitude, and azimuth grid overlays with cardinal and meridian reference
- Overlay of previously collected target data from the user's imaging history
- Selectable objects linked back to the planner

### Seestar Integration

`SeestarService` polls for a mounted volume named "Seestar", reports connection status and free space, and automatically adds its `MyWorks/` folder to the scanner's directory list. Planned next steps:

- Cross-platform testing: reliable detection across all Linux desktop environments and Windows
- One-click import / sync of new captures from the Seestar directly into the scan

### Wikipedia Article Extract

The Wikipedia lookup currently shows only the lead image thumbnail alongside the object stats. The API response already includes the first-paragraph text extract (truncated at 600 characters) but it is not yet displayed in the UI. A planned follow-up will render the extract as a short paragraph below the stats panel.

### macOS Support

The codebase is cross-platform Qt 6 and compiles on macOS without code changes. Build instructions with Homebrew and `macdeployqt` are documented in [[Installation]]. macOS is listed as a supported platform in the About dialog. Planned work includes CI validation of the macOS build and a distributable `.dmg` bundle.

### Blink / Browse Feature

A frame blinker for rapid visual comparison of FITS images, similar to the Blink tool in PixInsight. Users would select a set of subs and step through them quickly to spot tracking failures, satellite trails, poor seeing, or focus drift before committing to a rejection decision.

### Tweak Calendar Day Size and Information

Resize the calendar day cells to accommodate more data per night: imaging targets observed, total integration time, and equipment used alongside the existing moon phase and weather overlay. Includes a configurable view setting so users can balance breadth against per-night detail.

- **Imaging Calendar** (main window) — a **View** selector chooses the time span shown within the same month-sized area: **Compact** is the full month grid; **Normal** is a single 7-day week (each day a full weekday-width column); **Detailed** is a 3-day view splitting the width into three. Fewer days means taller cells, so Normal and Detailed add more target rows, a total-integration line, and the equipment (telescope) used. Navigation steps by month / week / 3 days to match.
- **Planner calendar** — a density control (Compact / Normal / Detailed) tunes how many scheduled targets are listed per night before collapsing to a "+N more" summary, and scales the cell height to match.

Remaining work: persist the preference across sessions, broaden the per-night equipment/data aggregation (cameras, filters, sub counts), and align the planner calendar with the same month/week/3-day view model.

### Stacking Integration

A lightweight wrapper around Siril's command-line interface to trigger a preprocessing run directly from within Meridian after the Siril Prep organiser step.

### Export / Reports

Export the Target Summary or session history as CSV or a printable HTML report.

---

## Contributing

Bug reports and feature requests are welcome via [GitHub Issues](https://github.com/sodacycle/Meridian/issues).

If you want to contribute code:

1. Fork the repository
2. Create a feature branch
3. Follow the existing C++17 / Qt 6 conventions in `src/`
4. Keep QML free of business logic — backend changes belong in a service class
5. Open a pull request with a description of what changed and why

The [[Architecture]] page has a full breakdown of the service structure.
