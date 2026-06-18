# Roadmap

## Current Status — v1.0.1a

All core features are implemented and working. The table below reflects the state of the codebase as of version 1.0.1a.

| Feature | Status |
|---|---|
| FITS Scanner | ✅ Complete |
| Multi-Folder Scan (add/remove directories, partial results) | ✅ Complete |
| Metadata Table | ✅ Complete |
| Target Summary | ✅ Complete |
| Calibration Summary | ✅ Complete |
| Imaging Calendar + weather overlay | ✅ Complete |
| Moon phase calculation | ✅ Complete |
| Observation Planner (astronomical math) | ✅ Complete |
| DSO Catalog (13 000+ objects) | ✅ Complete |
| FITS Image Viewer (stretch, denoise, rejection) | ✅ Complete |
| JPEG Viewer Support (`.jpg` / `.jpeg` in Image Viewer) | ✅ Complete |
| Image Rejection Persistence (`.mrj` sidecar files) | ✅ Complete |
| Thumbnail Strip (viewed images, rejection status) | ✅ Complete |
| Catalog Breakdown | ✅ Complete |
| Wikipedia Lookup | ✅ Complete |
| File Organiser (move, delete, Siril prep — multi-dir) | ✅ Complete |
| Seestar S50 Mode (planner filter) | ✅ Complete |
| Seestar USB detection | ✅ Complete |
| Light Pollution lookup | ✅ Complete |
| Night Scheduler | ✅ Complete |
| Linux native build | ✅ Complete |
| AppImage packaging (KIO workers bundled) | ✅ Complete |
| Windows build | ✅ Complete |
| Wayland support | ✅ Complete |

---

## Planned / In Progress

These are areas being actively considered or worked on. They are not guaranteed or committed to any release timeline.

### Seestar Integration

`SeestarService` polls for a mounted volume named "Seestar", reports connection status and free space, and automatically adds its `MyWorks/` folder to the scanner's directory list. Planned next steps:

- Cross-platform testing: reliable detection across all Linux desktop environments and Windows
- One-click import / sync of new captures from the Seestar directly into the scan

### Wikipedia Article Extract

The Wikipedia lookup currently shows only the lead image thumbnail alongside the object stats. The API response already includes the first-paragraph text extract (truncated at 600 characters) but it is not yet displayed in the UI. A planned follow-up will render the extract as a short paragraph below the stats panel.

### macOS Support

The codebase is cross-platform Qt 6 and compiles on macOS without code changes, but no macOS build or AppImage equivalent has been tested or distributed. Planned work includes CI validation of the macOS build and a `macdeployqt`-based bundle for distribution.

### Blink / Browse Feature

A frame blinker for rapid visual comparison of FITS images, similar to the Blink tool in PixInsight. Users would select a set of subs and step through them quickly to spot tracking failures, satellite trails, poor seeing, or focus drift before committing to a rejection decision.

### Observable Object Arc Visibility Enhancement

Improve the altitude arc display in the Observation Planner to show richer detail per object: a graphical arc over the observable window, annotated rise/set times, twilight boundaries, and meridian crossing. The `PlannerService` already exposes `toJD`, `lst`, and `altitudeDeg` as invokable methods for QML Canvas drawing — this feature builds on that foundation.

### Tweak Calendar Day Size and Information

Resize the calendar day cells to accommodate more data per night: imaging targets observed, total integration time, and equipment used alongside the existing moon phase and weather overlay. Includes a configurable density setting so users can balance information richness against calendar readability.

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
