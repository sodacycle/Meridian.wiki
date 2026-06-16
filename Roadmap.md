# Roadmap

## Current Status — v1.0.0

All core features are implemented and working. The table below reflects the state of the codebase as of the initial release.

| Feature | Status |
|---|---|
| FITS Scanner | ✅ Complete |
| Metadata Table (23 columns) | ✅ Complete |
| Target Summary | ✅ Complete |
| Calibration Summary | ✅ Complete |
| Imaging Calendar + weather overlay | ✅ Complete |
| Moon phase calculation | ✅ Complete |
| Observation Planner (astronomical math) | ✅ Complete |
| DSO Catalog (13 000+ objects) | ✅ Complete |
| FITS Image Viewer (stretch, denoise, rejection) | ✅ Complete |
| Catalog Breakdown | ✅ Complete |
| Wikipedia Lookup | ✅ Complete |
| File Organiser (move, delete, Siril prep) | ✅ Complete |
| Seestar S50 Mode (planner filter) | ✅ Complete |
| Seestar USB detection | ✅ Stubbed — detection logic in progress |
| Light Pollution lookup | ✅ Complete |
| Night Scheduler | ✅ Complete |
| Linux native build | ✅ Complete |
| AppImage packaging | ✅ Complete |
| Windows build | ✅ Complete |
| Wayland support | ✅ Complete |

---

## Planned / In Progress

These are areas being actively considered or worked on. They are not guaranteed or committed to any release timeline.

### Seestar S50 Integration

`SeestarService` currently stubs the connection detection. Full integration would include:

- Reliable USB/network mount detection across Linux and Windows
- Free storage display and warnings
- One-click import of new captures from the Seestar directly into the scan

### Blink / Browse Feature

A frame blinker for rapid visual comparison of FITS images, similar to the Blink tool in PixInsight. Users would select a set of subs and step through them quickly to spot tracking failures, satellite trails, poor seeing, or focus drift before committing to a rejection decision.

### Observable Object Arc Visibility Enhancement

Improve the altitude arc display in the Observation Planner to show richer detail per object: a graphical arc over the observable window, annotated rise/set times, twilight boundaries, and meridian crossing. The `PlannerService` already exposes `toJD`, `lst`, and `altitudeDeg` as invokable methods for QML Canvas drawing — this feature builds on that foundation.

### Tweak Calendar Day Size and Information

Resize the calendar day cells to accommodate more data per night: imaging targets observed, total integration time, and equipment used alongside the existing moon phase and weather overlay. Includes a configurable density setting so users can balance information richness against calendar readability.

### Stacking Integration

A lightweight wrapper around Siril's command-line interface to trigger a preprocessing run directly from within Meridian after the Siril Prep organiser step.

### Image Rejection Persistence

Currently the rejection state is in-memory only during a session. Persisting rejection marks (e.g. a sidecar `.rejected` file or embedded FITS keyword) would allow resuming a culling session.

### Multi-Folder Scans

Currently one root folder is scanned at a time. Supporting a list of roots (e.g. different drives or network shares) in a single session.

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
