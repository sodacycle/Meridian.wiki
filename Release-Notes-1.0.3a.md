# Release Notes — 1.0.3a

**Meridian 1.0.3a** is a sky-visualisation release. It adds an interactive 360° planetarium dome with a real star field, an all-targets sky-path chart in the main window, three time-span views for the Imaging Calendar, and a more resilient scanner — on top of a full self-documenting-source refactor and a location-correct planner timeframe. It also lays the groundwork for **frame culling**: a redesigned tabbed Image Viewer whose Culling tab analyzes and can recommend a control image.

---

## At a Glance

### New Features

- **Sky Arc Detailed View** — a full 360° interactive sky dome (KStars-style) opening from a **Detailed View** button beside the planner's Sky Arc. Live star field for your location, live catalogue positions, per-target imaging-history paths, pan/zoom, and click-to-select mirrored with the planner.
- **Detailed Sky View overnight & date-aware sky** — the dome now renders the **selected night** rather than a generic "now" snapshot. It computes that night's **sunset→sunrise** window for the planner's chosen date (Tonight / Tomorrow / a future night, passed live from the planner), draws the star field and catalogue positions at a representative time inside that window, and clips each object's path to the observing hours. Positions track the date (Earth's orientation through the year), so different nights genuinely differ. When you are actually out observing — after sunset at your location on the current night — it switches to the **live current** sky instead of the projected midpoint.
- **Detailed Sky View RA/Dec grid** — an equatorial coordinate graticule overlays the dome: declination parallels and right-ascension meridians drawn through the same projection, with **RA (hours) and Dec (degrees) labels** styled like the compass marks. Labels lock to their line but ride the **outer edges** of the window (and stay **above the horizon**) as you pan and zoom, and the grid (and the compass degree marks between the cardinals) subdivides finer the further you zoom in.
- **Observed Sky Paths** — a new panel under the Catalog Breakdown that plots every observed target's altitude across tonight, each in its own colour, with click-to-highlight.
- **Sky Arc panning bounded by viewable area** — the planner's horizon Sky Arc now clamps its left/right panning to your enabled compass sectors: with all directions on it pans the full 360°, and with some disabled it only swings across the sky you can actually see (locking centred if that band is narrower than the view). It updates live as you toggle directions.
- **Overnight weather, wind & sun times** — the planner calendar's weather now includes **wind speed and direction** and the night's **sunset/sunrise times** (shown in the Normal/Detailed views), and every figure (cloud, humidity, temperature, wind) is averaged over the **20:00–06:00 overnight window** instead of the whole day, so it reflects the hours you'd be observing. Wind direction uses a circular mean.
- **Planner page re-laid-out** — the whole planner page now **scrolls as one** below the pinned location bar. Nothing scrolls internally: the right-hand detail column grows with its content and pushes the calendar (drawn at full height) downward, and the Observable Objects list tracks the upper area's height. When everything fits the calendar sits at the bottom; when the detail grows the page scrolls.
- **Sky Arc redesigned as a horizontally-locked dome** — the planner's Sky Arc now uses the Detailed View's focus-centred azimuthal-equidistant projection, confined to the panel and locked to look at the horizon: drag left/right to rotate around the horizon, scroll to zoom (zoom stretches the view horizontally and subdivides the azimuth grid, revealing degree marks between the cardinal directions). It draws only the skybox degree lines (altitude rings, azimuth spokes, horizon, cardinal/degree labels — no star field), the object's above-horizon path, a transit marker, and sunset/sunrise position markers. (Re-wiring the viewable-area direction filter into it is a pending follow-up.)
- **Imaging Calendar views** — a **View** selector switches between **Compact** (month grid), **Normal** (7-day week), and **Detailed** (3-day) layouts, trading breadth for per-night detail (more target rows, total integration, equipment).
- **Planner calendar views** — the Planner's calendar now shares the same month / 7-day / 3-day model and styling as the Imaging Calendar, with moon phase + weather (cloud, temperature, humidity) per night, scheduled targets as pills, and click-to-select of a target (Normal/Detailed) that loads it into the detail panel.
- **Session time-blocking** — in the Detailed (3-day) Planner view, a horizontal 18:00–06:00 timeline fills the lower third of each night; with an object selected, drag across it to block out an observing slot. Blocks persist between sessions.
- **Resilient scanning** — the progress bar now shows each file's path as it is scanned, and pressing **Stop** keeps the data for everything scanned up to that point.
- **Menu-bar access to the new views** — **Tools → Detailed Sky View… `Ctrl+Shift+P`** opens the planetarium dome directly, and the **View** menu adds an **Imaging Calendar View** submenu (Compact / Normal / Detailed) and a **Show Observed Sky Paths** toggle.
- **Hover tooltips everywhere** — every interactive button and menu item now shows an explanatory tooltip on hover, including the menu bar (via a custom `MenuItem` delegate), the Detailed Sky View controls, and the planner's location, navigation, schedule, and viewable-area controls.
- **Image Viewer workspace** — the FITS Image Viewer is now a **tabbed workspace** with a left rail (Viewer / Files / Culling / Stacking / Settings), opened from a metadata-table row (onto the Viewer) or a new **Image Viewer** button in the controls panel (onto Files). The **Files** tab lists the `.fit` files in your scan folders (`FitsScanner::listFitsFiles`), highlighting the current file and flagging rejected ones; clicking a file opens it in the Viewer.
- **Frame Culling (Auto-Sort)** — the new **Culling** tab provides a complete **Control → Analyze → Review → Apply** frame-culling pipeline, all in C++:
  - **Control** — analyze a chosen control image (star count, median FWHM, eccentricity, flux, background level/noise), or **Recommend for Me** to have Meridian score the frames compatible with the image you opened (same target, filter, exposure, binning, gain, camera and telescope) and pick the sharpest, star-richest.
  - **Analyze** — pick which metrics to weigh and a sensitivity preset (Conservative / Balanced / Aggressive, which drive a live threshold table), then batch-analyze every compatible frame in parallel and classify each **PASS / BORDERLINE / REJECT** (or **INSUFFICIENT DATA**) against the control.
  - **Review** — a Pass/Borderline/Reject summary with rejection-reason breakdown, and per-frame review of the rejected/borderline frames (each shown with your Viewer stretch/denoise and its per-metric deviation) with **Keep / Reject** overrides.
  - **Apply** — writes the approved rejection set to `.mrj` sidecars via the same mechanism as manual rejection, so the marks show immediately in the Viewer/Files tabs and persist on the next scan.
- **Image Viewer Settings tab** — a **Settings** tab collects the auto-sort defaults (which metrics, default sensitivity) and the Viewer's stretch / clip / denoise slider limits, saved with `QtCore.Settings` so they persist between sessions.

### Bug Fixes

- **Planner timeframe** is now anchored to the observing site's longitude rather than the PC's timezone, so the night window and sky arc are correct even when the computer clock is set elsewhere. The night anchor now uses the local-noon boundary, so evening hours fall inside the correct night (and the Detailed view can show the live sky after sunset).
- **Imaging Calendar view switch** — switching back to **Compact** now redraws the month grid immediately instead of waiting until you stepped to a previous/next month (the rebuild is deferred until the view-mode binding settles).
- **Sky Arc scroll-to-zoom** — the mouse wheel now zooms both the planner's Sky Arc and the Detailed dome. The wheel events were being swallowed by the surrounding page Flickable and the dome's overlay MouseArea; zoom is now handled directly on the area under the cursor.
- **Detailed dome spoke labels** — azimuth/degree labels are now bold and hover just above the horizon with a short tick mark at each spoke for easier reading and fine zooming.
- **Detailed-view object overlay** — catalogue objects and paths failed to render because a bare model has no QML `count`; fixed with an explicit count accessor.
- **Target Summary** now stretches to meet the top of the Imaging Calendar instead of leaving a gap when the adjacent column is taller.

### Code Changes

- **Project-wide self-documenting refactor** — all comments removed from the C++/QML sources (39 files); terse identifiers renamed and magic numbers replaced with named constants.
- **Bundled bright-star catalogue** (`src/bright-stars.json`) loaded through a new `CatalogService::brightStars()` accessor.
- **`VisibleObjectsModel::entryCount()`** invokable added for reliable model iteration from QML.
- **New QML windows/panels** — `SkyArcDetailedWindow.qml`, `ObservedSkyDome.qml`, and the viewer workspace's `CullingView.qml`, `FileListView.qml`, `PlaceholderSection.qml`.
- **Frame-culling backend** — `FrameCullingService` (`cullingService`) gains the control-image analyzer and a parallel recommender (`QtConcurrent::mapped` over compatible frames), backed by `StarFinder` and the shared `FitsPixelReader`; `FitsScanner::listFitsFiles()` enumerates the scan folders' `.fit` files for the Files tab. (The standalone `AutoSortWindow.qml` is superseded by the Culling tab.)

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

**Opening orientation.** The window opens **looking at the horizon** in the direction you can actually observe: the start azimuth is the circular mean of the viewable-area directions enabled in the planner, so a site that sees only NE→S opens facing roughly ESE. With all directions enabled (the default) the opposing vectors cancel and the view starts due **north**. The projection centre is biased downward as the focus nears the horizon, so the level horizon line settles in the **bottom third** of the window (sky filling the upper two-thirds) and eases back to centre as you tilt up; **Reset View** still recentres on the zenith for the whole-hemisphere dome. The dome resizes with the window.

**Objects, history, and the planner link.** The planner's current object list is plotted at its live position. Targets you have already imaged are cross-referenced through `targetSummaryModel`, drawn in their own colour, sized by total integration time, and accompanied by their diurnal **path** across the sky (swept by hour angle and projected through the same projector). The selected object is ringed and its path thickened. Selection is **two-way bound** with the planner's Sky Arc — clicking an object in the dome loads it in the planner detail panel and vice-versa — and a side-panel legend explains every marker. Grid overlays (horizon, 15–75° altitude rings, azimuth spokes with the N–S meridian emphasised, cardinals, zenith) are sampled and drawn through the projector and toggle with the **Grid**/**Labels** buttons.

### Observed Sky Paths

A new main-window panel (`ObservedSkyDome.qml`) sits in the right column beneath the Catalog Breakdown: an altitude-versus-time chart over tonight's fixed 18:00–06:00 window with twilight shading, the 15° planning limit, an altitude grid, and an hourly UTC axis. Every observed target — parsed from the FITS RA/Dec headers in your imaging history — is drawn as its own coloured altitude curve, with a legend below. Clicking a target highlights its curve and greys the rest. The panel follows the same content-sized layout rules as the neighbouring panels.

### Imaging Calendar View Modes

The calendar was refactored from a month-only grid to a single **anchor-date** model driving three view modes. **Compact** renders the full month; **Normal** shows the 7-day week containing the anchor date (each day a full weekday-width column); **Detailed** shows three days splitting the width into thirds. The grid area keeps a constant month-sized height, so fewer days simply yield taller cells — which the wider views fill with more target rows, a total-integration line, and the equipment used. Navigation steps by month / week / 3 days to match the active mode, and the date-range label adapts accordingly.

### Planner Calendar and Session Time-Blocking

The Planner's calendar was brought onto the same anchor-date / three-view model and restyled to match the Imaging Calendar: selecting a day now highlights only its outer border, and scheduled targets render as coloured pills. Weather (cloud cover, temperature, and humidity) sits next to the moon phase, and the redundant per-cell weekday label is shown only in the 3-day view (the day-name header covers the others). In Normal and Detailed views a pill is clickable — it sets the night and resolves the name against the recomputed object list to load the full `PlannerEntry` into the detail panel.

The **Detailed (3-day)** view adds session time-blocking. Each cell splits into a scheduled-pill list on top and, in the lower third, a horizontal night timeline from 18:00 to 06:00. With an object selected, dragging across the timeline creates a block (snapped to 15 minutes, with a live preview); blocks render as coloured horizontal bars, one lane each, and a click removes them. `SchedulerService` was extended with `addBlock` / `removeBlockAt` / `blocksForDate`, storing each block as date · object · start · end minutes in a `scheduler_blocks` `QSettings` array so the plan survives restarts. A `VisibleObjectsModel::entryCount()` invokable backs the name-to-object resolution (a bare `QAbstractListModel` exposes no `count` to QML).

### Menu-Bar Integration

The new sky-visualisation features are now reachable from the menu bar, not only from in-panel controls. **Tools** gains **Detailed Sky View… (`Ctrl+Shift+P`)**, which pushes the current site location into the planner and opens the 360° dome directly via the planner's `openSkyArcDetailed()` entry point — setting the latitude/longitude triggers a recompute, so the dome opens with live objects even if the planner window was never opened. The **View** menu gains an **Imaging Calendar View** submenu — an exclusive `ActionGroup` of Compact / Normal / Detailed whose checks stay bound to the calendar's `density`, so it tracks the in-calendar selector both ways — and a checkable **Show Observed Sky Paths** that collapses the panel to zero height when hidden.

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
