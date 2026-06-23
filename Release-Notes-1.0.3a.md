# Release Notes — 1.0.3a

**Meridian 1.0.3a** is a sky-visualisation release. It adds an interactive 360° planetarium dome with a real star field, an all-targets sky-path chart in the main window, three time-span views for the Imaging Calendar, and a more resilient scanner — on top of a full self-documenting-source refactor and a location-correct planner timeframe.

---

## At a Glance

### New Features

- **Sky Arc Detailed View** — a full 360° interactive sky dome (KStars-style) opening from a **Detailed View** button beside the planner's Sky Arc. Live star field for your location, live catalogue positions, per-target imaging-history paths, pan/zoom, and click-to-select mirrored with the planner.
- **Observed Sky Paths** — a new panel under the Catalog Breakdown that plots every observed target's altitude across tonight, each in its own colour, with click-to-highlight.
- **Imaging Calendar views** — a **View** selector switches between **Compact** (month grid), **Normal** (7-day week), and **Detailed** (3-day) layouts, trading breadth for per-night detail (more target rows, total integration, equipment).
- **Planner calendar views** — the Planner's calendar now shares the same month / 7-day / 3-day model and styling as the Imaging Calendar, with moon phase + weather (cloud, temperature, humidity) per night, scheduled targets as pills, and click-to-select of a target (Normal/Detailed) that loads it into the detail panel.
- **Session time-blocking** — in the Detailed (3-day) Planner view, a horizontal 18:00–06:00 timeline fills the lower third of each night; with an object selected, drag across it to block out an observing slot. Blocks persist between sessions.
- **Resilient scanning** — the progress bar now shows each file's path as it is scanned, and pressing **Stop** keeps the data for everything scanned up to that point.

### Bug Fixes

- **Planner timeframe** is now anchored to the observing site's longitude rather than the PC's timezone, so the night window and sky arc are correct even when the computer clock is set elsewhere.
- **Detailed-view object overlay** — catalogue objects and paths failed to render because a bare model has no QML `count`; fixed with an explicit count accessor.
- **Target Summary** now stretches to meet the top of the Imaging Calendar instead of leaving a gap when the adjacent column is taller.

### Code Changes

- **Project-wide self-documenting refactor** — all comments removed from the C++/QML sources (39 files); terse identifiers renamed and magic numbers replaced with named constants.
- **Bundled bright-star catalogue** (`src/bright-stars.json`) loaded through a new `CatalogService::brightStars()` accessor.
- **`VisibleObjectsModel::entryCount()`** invokable added for reliable model iteration from QML.
- **New QML windows/panels** — `SkyArcDetailedWindow.qml`, `ObservedSkyDome.qml`.

---

## In Depth

### Sky Arc Detailed View

The headline feature is a standalone planetarium window (`SkyArcDetailedWindow.qml`) launched from the Observation Planner. Its rendering deliberately follows the model used by [KStars](https://invent.kde.org/education/kstars): a **focus-centred projector** rather than a fixed bitmap.

**Projection.** The view holds a *focus* — the altitude/azimuth point at screen centre — and a *zoom scale* (pixels per radian). Every sky point is projected **relative to the focus** using an azimuthal-equidistant projection:

```
cos c = sin(alt₀)·sin(alt) + cos(alt₀)·cos(alt)·cos(az − az₀)
k     = c / sin c
X     = k·cos(alt)·sin(az − az₀)
Y     = k·(cos(alt₀)·sin(alt) − sin(alt₀)·cos(alt)·cos(az − az₀))
screen = (cx + scale·X,  cy − scale·Y)
```

The field angle `c` (angular distance from the focus) is returned alongside the screen point and used to cull anything beyond ~100°, mirroring KStars' `cosMaxFieldAngle` visibility test. With the default focus at the zenith this reduces to the familiar whole-hemisphere dome (altitude maps linearly to radius, horizon at the rim).

**Pan and zoom.** Dragging does not translate pixels — it **moves the focus point across the sky** (the screen-space drag is converted to a change in focus altitude/azimuth via `Δ = pixels / scale`), so you can swing toward any horizon and keep going past it. The wheel and the Zoom buttons change the scale; Reset returns to the zenith at 1×.

**Live star field.** Meridian previously shipped only the deep-sky catalogue, so a bright-star dataset was added: `src/bright-stars.json` (~2,800 stars to magnitude 5.5, derived from a public bright-star catalogue and stored as compact `[raHours, decDeg, mag]` triples). It is embedded as a Qt resource and loaded lazily by `CatalogService::brightStars()`. Each star's altitude/azimuth is computed every frame from its right ascension/declination, the site latitude, and the live local sidereal time; dots are sized and alpha-faded by magnitude on a dark night-sky background.

**Level of detail.** Re-projecting thousands of stars on every pointer-move event would stutter, so the star field is suppressed while you are actively panning or zooming and redrawn once interaction settles (on mouse release, or shortly after the last wheel tick) — the same detail-reduction-while-moving approach KStars uses. Grids and object paths stay live during the drag.

**Objects, history, and the planner link.** The planner's current object list is plotted at its live position. Targets you have already imaged are cross-referenced through `targetSummaryModel`, drawn in their own colour, sized by total integration time, and accompanied by their diurnal **path** across the sky (swept by hour angle and projected through the same projector). The selected object is ringed and its path thickened. Selection is **two-way bound** with the planner's Sky Arc — clicking an object in the dome loads it in the planner detail panel and vice-versa — and a side-panel legend explains every marker. Grid overlays (horizon, 15–75° altitude rings, azimuth spokes with the N–S meridian emphasised, cardinals, zenith) are sampled and drawn through the projector and toggle with the **Grid**/**Labels** buttons.

### Observed Sky Paths

A new main-window panel (`ObservedSkyDome.qml`) sits in the right column beneath the Catalog Breakdown and reuses the planner's Sky Arc styling: an altitude-versus-time chart over tonight's fixed 18:00–06:00 window with twilight shading, the 15° planning limit, an altitude grid, and an hourly UTC axis. Every observed target — parsed from the FITS RA/Dec headers in your imaging history — is drawn as its own coloured altitude curve, with a legend below. Clicking a target highlights its curve and greys the rest. The panel follows the same content-sized layout rules as the neighbouring panels.

### Imaging Calendar View Modes

The calendar was refactored from a month-only grid to a single **anchor-date** model driving three view modes. **Compact** renders the full month; **Normal** shows the 7-day week containing the anchor date (each day a full weekday-width column); **Detailed** shows three days splitting the width into thirds. The grid area keeps a constant month-sized height, so fewer days simply yield taller cells — which the wider views fill with more target rows, a total-integration line, and the equipment used. Navigation steps by month / week / 3 days to match the active mode, and the date-range label adapts accordingly.

### Planner Calendar and Session Time-Blocking

The Planner's calendar was brought onto the same anchor-date / three-view model and restyled to match the Imaging Calendar: selecting a day now highlights only its outer border, and scheduled targets render as coloured pills. Weather (cloud cover, temperature, and humidity) sits next to the moon phase, and the redundant per-cell weekday label is shown only in the 3-day view (the day-name header covers the others). In Normal and Detailed views a pill is clickable — it sets the night and resolves the name against the recomputed object list to load the full `PlannerEntry` into the detail panel.

The **Detailed (3-day)** view adds session time-blocking. Each cell splits into a scheduled-pill list on top and, in the lower third, a horizontal night timeline from 18:00 to 06:00. With an object selected, dragging across the timeline creates a block (snapped to 15 minutes, with a live preview); blocks render as coloured horizontal bars, one lane each, and a click removes them. `SchedulerService` was extended with `addBlock` / `removeBlockAt` / `blocksForDate`, storing each block as date · object · start · end minutes in a `scheduler_blocks` `QSettings` array so the plan survives restarts. A `VisibleObjectsModel::entryCount()` invokable backs the name-to-object resolution (a bare `QAbstractListModel` exposes no `count` to QML).

### Location-Correct Planner Timeframe

The planner's night reference is now derived from the **observing site's longitude** instead of the PC's timezone. Both the C++ `PlannerService::doCompute()` and the QML `localMidnightUTC()` floor the current instant to the start of the local *mean solar* day (`UTC = local − longitude/15`) and then apply the night offset. This keeps the 18:00–06:00 visibility window and the sky arc anchored to where you are observing, even when the computer clock is set to a different zone.

### Scanner Resilience

`FitsScanner` gained a `currentFile` property updated as each FITS file is parsed, surfaced live on the progress bar. More importantly, pressing **Stop** no longer discards work: the cancel paths now aggregate whatever has been collected so far and emit it, and `onScanFinished` delivers those partial results to the metadata table, summaries, and calendar.

### The `count` Fix

While wiring the dome, catalogue objects and their paths silently failed to draw. The cause: a bare `QAbstractListModel` exposes **no `count` property** to QML — it is the surrounding `ListView` that provides one — so iterating `plannerService.objects.count` yielded `undefined` and the loop never ran. A dedicated `Q_INVOKABLE int VisibleObjectsModel::entryCount()` was added and used for iteration, restoring the object overlay.

### Self-Documenting Source Pass

All comments were removed from the C++ and QML sources via a tokenizer-based stripper that respects string literals, character literals, and C++ raw strings (so URLs and regular expressions were preserved). Where code leaned on comments to be legible — chiefly the planner service and its window — terse identifiers were renamed (`jdMid → midnightJD`, `cy → horizonY`, and so on) and magic numbers were promoted to named constants (`kNightHalfHours`, `kSiderealDegPerSolarHour`, `kDeg2Rad`). Behaviour is unchanged and the whole project still builds clean.

---

## Upgrading from 1.0.2a

No configuration or data migration is required. Existing scans, schedules, and settings load normally. The new sky-visualisation views are read-only over your existing imaging history and catalogue data.
