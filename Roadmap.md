# Roadmap

## Feature Ledger

The matrix tracks which release each feature shipped in. **1.0b** was the initial beta; **1.0.1a**, **1.0.2a**, and **1.0.3a** are earlier releases (the latest released build is **1.0.3.1**), and **1.0.4a** is the current **in-development** build — its column links to a zip of the latest `master`, so you can try the newest work before it is released.

Legend: ✅ present · 🚧 framework only / in progress · — not present.

<details>
<summary><b>Feature matrix</b> — click to expand (it's a long list)</summary>

| Feature | 1.0.1a | 1.0.2a | 1.0.3a | [1.0.4a](https://github.com/sodacycle/Meridian/archive/refs/heads/master.zip) |
|---|:---:|:---:|:---:|:---:|
| Multi-Folder FITS Scanner | ✅ | ✅ | ✅ | ✅ |
| Metadata Table | ✅ | ✅ | ✅ | ✅ |
| Target Summary | ✅ | ✅ | ✅ | ✅ |
| Calibration Summary | ✅ | ✅ | ✅ | ✅ |
| Catalog Breakdown | ✅ | ✅ | ✅ | ✅ |
| Imaging Calendar (weather + moon overlay) | ✅ | ✅ | ✅ | ✅ |
| Image Viewer (stretch, denoise, rejection, JPEG) | ✅ | ✅ | ✅ | ✅ |
| DSO Catalog (13 000+ objects) | ✅ | ✅ | ✅ | ✅ |
| Observation Planner | ✅ | ✅ | ✅ | ✅ |
| Night Scheduler | ✅ | ✅ | ✅ | ✅ |
| Seestar Integration | ✅ | ✅ | ✅ | ✅ |
| Light Pollution lookup | ✅ | ✅ | ✅ | ✅ |
| Wikipedia Lookup | ✅ | ✅ | ✅ | ✅ |
| File Organiser (multi-directory batch tools) | ✅ | ✅ | ✅ | ✅ |
| Cross-platform builds (Linux, Windows, Wayland, AppImage) | ✅ | ✅ | ✅ | ✅ |
| Planner Sky Arc visualisation | — | ✅ | ✅ | ✅ |
| Viewable-area compass filter | — | ✅ | ✅ | ✅ |
| Observed Sky Paths | — | — | ✅ | ✅ |
| Imaging Calendar month / 7-day / 3-day views | — | — | ✅ | ✅ |
| Planner calendar month / 7-day / 3-day views + per-object selection | — | — | ✅ | ✅ |
| Session time-blocking timeline (Detailed planner view) | — | — | ✅ | ✅ |
| Sky Arc Detailed View (360° dome) | — | — | ✅ | ✅ |
| Sky Arc as horizontally-locked horizon dome (zoom + degree marks) | — | — | ✅ | ✅ |
| Sky Arc panning locked to viewable-area sectors | — | — | ✅ | ✅ |
| Planner single-scroll page layout | — | — | ✅ | ✅ |
| Overnight-focused weather + wind & sunset/sunrise times | — | — | ✅ | ✅ |
| Detailed Sky View night window (sunset–sunrise, date-aware live sky) | — | — | ✅ | ✅ |
| Detailed Sky View RA/Dec coordinate grid | — | — | ✅ | ✅ |
| Image Viewer redesigned as a tabbed workspace (Viewer / Files / Culling) | — | — | — | ✅ |
| Image Viewer Files browser (.fit list from the scan folders) | — | — | — | ✅ |
| Image Viewer Settings tab (auto-sort defaults + stretch limits, persisted) | — | — | — | ✅ |
| Frame Culling: control-image quality analyzer | — | — | — | ✅ |
| Frame Culling: control-image recommender (scores compatible frames) | — | — | — | ✅ |
| Frame Culling: batch analysis + PASS/BORDERLINE/REJECT decision engine | — | — | — | ✅ |
| Frame Culling: sensitivity presets, custom thresholds + per-metric toggles | — | — | — | ✅ |
| Frame Culling: per-frame review with Keep/Reject overrides | — | — | — | ✅ |
| Frame Culling: apply approved rejections (.mrj) | — | — | — | ✅ |
| Frame Culling: auto mosaic detection + per-panel culling (RA/DEC) | — | — | — | ✅ |
| Export / Reports (Target Summary + session history → CSV / printable HTML) | — | — | — | ✅ |
| Session database & resume (SQLite persistence, resume vs. start-fresh) | — | — | — | ✅ |
| Incremental re-scanning (skip unchanged files by mtime + size) | — | — | — | ✅ |
| Image Viewer Stacking (star-based alignment + Average / sigma-clip, FITS output) | — | — | — | ✅ |
| Image Viewer Stacking output modes (Mono / Colour RGB / per-channel, superpixel debayer) | — | — | — | ✅ |
| Stacking: rotation / affine registration | — | — | — | 🚧 |
| Stacking: full-resolution colour (demosaic + auto colour balance) | — | — | — | 🚧 |
| Stacking: calibration frames (darks / flats / bias) | — | — | — | 🚧 |
| Stacking: sub-pixel resampling & drizzle | — | — | — | 🚧 |
| Stacking: Siril command-line hand-off | — | — | — | 🚧 |

</details>

---

## Planned / In Progress

These are areas being actively considered or worked on. They are not guaranteed or committed to any release timeline. (The tabbed Image Viewer workspace and the full Frame Culling pipeline — including custom per-metric thresholds and Keep/unreject on apply — shipped in 1.0.4a; see [[Image Viewer]] and [[Auto-Sort]].)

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

### Calendar Refinements

Both the Imaging Calendar and the Planner calendar now offer Compact (month) / Normal (7-day) / Detailed (3-day) views with richer per-night cells (see the [[Getting Started]] and [[Observation Planner]] pages). Remaining follow-ups:

- Persist the selected view across sessions.
- Broaden the per-night equipment/data aggregation (cameras, filters, sub counts) shown in the wider views.
- Extend the Detailed-view time-blocking (drag-to-resize/move existing blocks, conflict highlighting).

### Stacking

A first, native stacker shipped in 1.0.4a: the Image Viewer's **Stacking** tab integrates the frames compatible with the open image (rejected frames excluded) with star-based translation alignment, a choice of Average or sigma-clipped combination, and an Output mode — Mono, Colour (RGB via superpixel debayer), or a single Red/Green/Blue channel — writing a 32-bit float FITS result (see [[Image Viewer#Stacking|Image Viewer]]). It is deliberately a foundation — the register → combine → write pipeline is built so later phases slot in. Planned extensions:

- **Rotation / affine registration** — the current aligner corrects X/Y translation only; alt-az rigs with field rotation need rotation (and eventually distortion) correction.
- **Full-resolution colour** — a proper demosaic (bilinear/VNG) instead of the half-resolution superpixel debayer, and optional automatic colour balance so raw OSC stacks aren't green-heavy.
- **Calibration frames** — apply darks/flats/bias before integration, reusing the File Organiser's calibration grouping.
- **Sub-pixel resampling & drizzle** — bilinear/Lanczos resampling and a drizzle option for dithered sets.
- **Siril hand-off** — optionally pass the compatible, culled set to Siril's command-line interface for a full preprocessing run after the Siril Prep organiser step.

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
