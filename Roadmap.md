# Roadmap

## Feature Ledger

The matrix tracks which release each feature shipped in. **1.0b** was the initial beta; **1.0.1a** and **1.0.2a** are the documented stable releases. The **Dev** column reflects the current development state, linked to the most recent commit.

Legend: ✅ present · 🚧 framework only / in progress · — not present.

| Feature | 1.0.1a | 1.0.2a | [Dev](https://github.com/sodacycle/Meridian/commit/d87e0cb) |
|---|:---:|:---:|:---:|
| Multi-Folder FITS Scanner | ✅ | ✅ | ✅ |
| Metadata Table | ✅ | ✅ | ✅ |
| Target Summary | ✅ | ✅ | ✅ |
| Calibration Summary | ✅ | ✅ | ✅ |
| Catalog Breakdown | ✅ | ✅ | ✅ |
| Imaging Calendar (weather + moon overlay) | ✅ | ✅ | ✅ |
| FITS Image Viewer (stretch, denoise, rejection, JPEG) | ✅ | ✅ | ✅ |
| DSO Catalog (13 000+ objects) | ✅ | ✅ | ✅ |
| Observation Planner | ✅ | ✅ | ✅ |
| Night Scheduler | ✅ | ✅ | ✅ |
| Seestar Integration | ✅ | ✅ | ✅ |
| Light Pollution lookup | ✅ | ✅ | ✅ |
| Wikipedia Lookup | ✅ | ✅ | ✅ |
| File Organiser (multi-directory batch tools) | ✅ | ✅ | ✅ |
| Cross-platform builds (Linux, Windows, Wayland, AppImage) | ✅ | ✅ | ✅ |
| Planner Sky Arc visualisation | — | ✅ | ✅ |
| Viewable-area compass filter | — | ✅ | ✅ |
| Observed Sky Paths | — | — | ✅ |
| Imaging Calendar month / 7-day / 3-day views | — | — | ✅ |
| Planner calendar month / 7-day / 3-day views + per-object selection | — | — | ✅ |
| Session time-blocking timeline (Detailed planner view) | — | — | ✅ |
| Sky Arc Detailed View (360° dome) | — | — | ✅ |
| Sky Arc as horizontally-locked horizon dome (zoom + degree marks) | — | — | ✅ |
| Sky Arc panning locked to viewable-area sectors | — | — | ✅ |
| Planner single-scroll page layout | — | — | ✅ |
| Overnight-focused weather + wind & sunset/sunrise times | — | — | ✅ |
| Detailed Sky View night window (sunset–sunrise, date-aware live sky) | — | — | ✅ |
| Detailed Sky View RA/Dec coordinate grid | — | — | ✅ |
| Auto-Sort: control-image star analysis (FWHM, eccentricity, flux, noise) | — | — | 🚧 |
| Auto-Sort: batch comparison, decision engine, review workflow | — | — | — |

---

## Planned / In Progress

These are areas being actively considered or worked on. They are not guaranteed or committed to any release timeline.

### Auto-Sort (Automatic Frame Culling)

See [[Auto-Sort]] for user-facing documentation of what's implemented so far. The feature is being built in phases:

- **Phase 1 — Analyzer (done):** select a control image, detect its stars, and compute five baseline metrics (star count, median FWHM, median star flux, median eccentricity, background noise) via a new `StarFinder`/`FrameCullingService` backend. Reachable from the **Auto-Sort** button beside **Open Planner**.
- **Phase 2 — Decision engine (planned):** compatible-frame grouping by target/filter/exposure/binning/gain/camera/telescope, batch analysis across those frames, and PASS / BORDERLINE / REJECT classification against configurable thresholds (with Conservative/Balanced/Aggressive presets) plus an INSUFFICIENT DATA state.
- **Phase 3 — Review UI (planned):** results summary, per-frame rejection reasons, and Keep/Reject overrides before anything is applied.
- **Phase 4 — Integration (planned):** apply the final, user-approved rejection set through the existing `.mrj` sidecar mechanism — no new or parallel rejection system.

The core design principle carries through every phase: Meridian identifies frames that are *measurably* worse than a chosen control image; it does not judge "good astrophotography," and nothing is rejected without the user's final approval.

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
