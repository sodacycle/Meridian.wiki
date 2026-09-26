# Roadmap

## Feature Ledger

The matrix tracks which release each feature shipped in. **1.0b** was the initial beta; **1.0.1a**, **1.0.2a**, and **1.0.3a** are earlier releases, and **1.0.3.1** is the latest (its column links to the release commit).

Legend: ✅ present · 🚧 framework only / in progress · — not present.

| Feature | 1.0.1a | 1.0.2a | 1.0.3a | [1.0.3.1](https://github.com/sodacycle/Meridian/commit/8532620) |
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
| Frame Culling: sensitivity presets + per-metric toggles | — | — | — | ✅ |
| Frame Culling: per-frame review with Keep/Reject overrides | — | — | — | ✅ |
| Frame Culling: apply approved rejections (.mrj) | — | — | — | ✅ |

---

## Planned / In Progress

These are areas being actively considered or worked on. They are not guaranteed or committed to any release timeline.

### Frame Culling (Auto-Sort)

Frame culling now lives as the **Culling** tab inside the redesigned [[Image Viewer]] workspace, reached from the **Image Viewer** button on the main window. See [[Auto-Sort]] for user-facing documentation. The core principle is unchanged: Meridian surfaces frames *measurably* worse than a control image you choose — it does not judge "good astrophotography," and nothing is rejected without your approval, through the same `.mrj` mechanism the viewer already uses.

The full **Control → Analyze → Review → Apply** pipeline is now functional:

- **Control image** — choose a frame, or use **Recommend for Me** to score the frames compatible with the image you opened (same target, filter, exposure, binning, gain, camera and telescope) and pick the sharpest, star-richest one — analysed in parallel off the UI thread. The `StarFinder` / `FrameCullingService` backend reports five baseline metrics.
- **Analyze** — pick which metrics to weigh and a sensitivity preset (**Conservative / Balanced / Aggressive**, which drive the live threshold table), then run the analyzer across every compatible frame in parallel. Each frame is classified **PASS / BORDERLINE / REJECT** (plus **INSUFFICIENT DATA**) by comparing its metrics to the control.
- **Review** — the Results screen shows the tallies, percentages, and a rejection-reason breakdown; step through the rejected or borderline frames to see each one's image and per-metric deviation from the control, and **Keep / Reject** each (overrides update the running count).
- **Apply** — write the approved rejection set (auto-rejections, minus any you kept, plus any you rejected by hand) through the existing `.mrj` sidecar mechanism — the same one manual rejection in the [[Image Viewer]] uses, so the marks appear immediately in the Viewer/Files tabs and persist on the next scan. No second rejection system.

Possible refinements (not committed): remembering the last metrics/sensitivity choice, editable per-metric thresholds (beyond the three presets), and unrejecting frames from the review screen.

### Image Viewer workspace

The Image Viewer is now a tabbed workspace with a left navigation rail: **Viewer** (image display and processing), **Files** (a browsable list of the `.fit` files in your scan folders), **Culling** (above), **Settings** (auto-sort defaults and the Viewer's stretch/clip/denoise slider limits, persisted between sessions), and a placeholder **Stacking** tab. It opens either from a metadata-table row (onto the Viewer) or from the main-window **Image Viewer** button (onto Files).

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
