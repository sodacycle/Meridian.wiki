# Observation Planner

The Observation Planner computes which deep-sky objects are visible from your location on a given night and ranks them by peak altitude. All astronomical math runs in C++ — no external library or network call is needed for the calculations themselves.

---

## Opening the Planner

Click **Planner** in the toolbar. If your GPS position was obtained automatically at startup it is pre-filled. Otherwise enter latitude and longitude manually.

---

## Night Selection

Use the **night offset slider** to shift the computation forward or backward by days. The planner always works from astronomical twilight end to astronomical twilight start.

---

## What the Planner Computes

For each of the 13 000+ objects in the built-in catalog the planner calculates:

| Field | Description |
|---|---|
| `altAtMidnight` | Altitude at local solar midnight |
| `peakAlt` | Maximum altitude reached during the observable window |
| `windowH` | Hours above the configured horizon limit |
| `riseUtcH` / `setUtcH` | UTC hours when the object crosses the horizon |
| `circumpolar` | Whether the object never sets below the horizon |

### Astronomical Math

All calculations are implemented in `PlannerService` (C++):

1. **Julian Date** — converts the selected date to a JD value, used as the time reference for all subsequent calculations
2. **GMST (Greenwich Mean Sidereal Time)** — computed from JD using the standard polynomial formula
3. **LST (Local Sidereal Time)** — `LST = GMST + longitude`
4. **Hour Angle** — `HA = LST − RA`
5. **Altitude** — `sin(alt) = sin(dec)·sin(lat) + cos(dec)·cos(lat)·cos(HA)`
6. **Rise/Set Hour Angle** — solved analytically: `cos(HA₀) = (sin(horizon) − sin(dec)·sin(lat)) / (cos(dec)·cos(lat))`

These same helpers (`toJD`, `lst`, `altitudeDeg`, `azimuthDeg`) are also exposed as `Q_INVOKABLE` methods so QML Canvas can draw altitude- and azimuth-over-time curves for selected objects. `azimuthDeg` returns a compass bearing measured from North (0° = N, 90° = E), increasing eastward. A simplified solar position algorithm runs in JavaScript alongside these to compute sun altitude at each time step, driving the twilight shading on the arc.

---

## Sorting and Filtering

The `VisibleObjectsModel` supports:

- **Sort** by any column (name, magnitude, peak altitude, window, rise/set time) ascending or descending
- **Filter** by free-text search across name, common name, type, and constellation

---

## Clock display (UTC / AM-PM)

A small **UTC / AM-PM** toggle next to the search box switches every time shown in the planner — the Observable Objects "Visible" column, the sky-arc hour axis and rise/set/transit labels, and the recommended-observation panel — between two formats:

- **UTC** — 24-hour `HH:MM` in Coordinated Universal Time.
- **AM-PM** — the observing location's local time as 12-hour `H:MM AM/PM`. Local time is derived from longitude as local *mean solar* time (`UTC + longitude/15`), consistent with the sky-arc reference midnight, so it tracks where you're observing rather than the computer's timezone. (Because it is mean solar time, it can differ from civil clock time by the equation of time and any timezone/DST offset within the zone.)

The column header and the stat label switch between `UTC Visible` and `Local Visible` to match. The setting is session-only.

---

## Sky Arc

Selecting an object opens a sky arc panel below the object's stats and just above the light-pollution panel. The whole detail panel scrolls (like the FITS viewer), so the arc is always drawn at a usable minimum size (240 px tall, 360 px wide) regardless of window size — scrollbars appear when the content is taller or wider than the available space. The graph spans a fixed 12-hour night window — 18:00 to 06:00 local time — centred on the observing location's local midnight. That midnight reference is derived from the site's longitude (UTC = local − longitude/15), not the computer's timezone, so the window is anchored to your observing location rather than the PC clock. The arc shows the object's altitude through the night and includes:

- **Twilight shading** — vertical color bands across the canvas reflect the sun's position at each moment within the night window: astronomical twilight (−18° to −12°), nautical (−12° to −6°), and civil (−6° to 0°). Computed via a single-formula solar position approximation accurate to ±1°.
- **15° planning limit** — a dashed line marks the minimum altitude threshold below which the arc is not drawn.
- **Altitude grid** — dashed lines at 30° and 60° with labels on the left edge.
- **Meridian crossing** — a vertical dashed line where the object transits (Hour Angle = 0), drawn only when the transit falls within the night window. A label at the peak shows peak altitude and UTC transit time.
- **Rise / set annotations** — UTC times labelled at the left and right endpoints of the arc (▲ rise, ▼ set), each followed by the 16-point compass bearing (e.g. `▲ 21:30 ESE`). Interpolated to sub-step precision. Not shown for circumpolar objects.
- **Midnight dot** — a filled circle on the arc at local midnight.
- **Hourly time axis** — a dashed vertical gridline and UTC label at each whole hour across the night.
- **Compass strip** — a row beneath the time axis showing the object's 16-point compass direction (N / NE / E / … / NW) at each hour it is above the horizon, so you know where to point. Entries are highlighted when the object is inside the viewable area (below) and dimmed otherwise.

### Viewable area

A compact control at the very bottom of the detail panel — below the light-pollution / recommended-observation panels — lets you narrow the planning scope to the sky you can actually see from your site. Along with the light-pollution panel, it stays visible even when no object is selected (unlike the per-object title, stats, and sky arc above), so you can configure your sky first and then browse:

- **Compass-sector toggles** — the sky is divided into 8 directions (N, NE, E, SE, S, SW, W, NW), each a 45° sector. Tap the directions you *can* see to enable them; disabled directions are treated as obstructed. Because each sector toggles independently, non-contiguous views work too — e.g. enable `NE`, `E`, `SE`, `S` for a site that can see north-east through south but has no westerly sky at all, or leave gaps for obstructions on opposite sides.
- **Min altitude** — `Min altitude ≥ [n]°`, a horizon-obstruction floor (trees, buildings, walls).

The object is considered **in view** when its azimuth falls in an enabled sector *and* its altitude is at or above the floor. On the arc, in-view stretches are drawn solid in the highlight colour while out-of-view stretches are dimmed and thinned; times when the object sits in a disabled sector and the altitude band below the floor are lightly shaded, and the compass-strip entries are highlighted only while in view. **All sky** restores every sector and `Min altitude ≥ 15°`. The setting is session-only and resets when the app restarts.

**Show only objects in my sky** — when this box is ticked, the Observable Objects list itself is filtered to objects that actually pass through an enabled sector above the altitude floor during tonight's darkness window; everything that can only be seen in an obstructed direction is dropped from the list. The filter is applied in `PlannerService::setViewFilter()` and re-runs automatically whenever the sectors, altitude floor, location, or night changes. Unticking it (or **All sky**) restores the full list.

---

## Detailed Sky View

A **Detailed View** button beside the Sky Arc label opens a full 360° interactive sky dome in its own window (`SkyArcDetailedWindow.qml`), in the style of KStars and other planetarium tools.

The rendering follows KStars' projector model: a **focus-centred azimuthal-equidistant projection** drawn on a dark night-sky background. Rather than a fixed zenith-up bitmap, the view has a *focus* (the alt/az point at screen centre) and a *zoom scale*; every sky point is projected relative to that focus and then scaled to the viewport. The default focus is the zenith, which gives the familiar whole-hemisphere dome (horizon at the rim).

- **Real star field** — a built-in bright-star catalogue (`src/bright-stars.json`, ~2,800 stars to magnitude 5.5, loaded via `CatalogService::brightStars()`) is plotted at each star's live altitude/azimuth for your location and time, sized and brightness-faded by magnitude. The field refreshes with the live clock so the sky stays current.
- **Pan re-centres the sky** — dragging moves the focus point across the sky (changing the centre's altitude and azimuth), exactly as KStars pans, so you can swing the view toward any horizon and keep panning past it. Scroll or **Zoom In/Out** changes the scale; **Reset View** returns to the zenith at 1×. The side panel shows the current focus alt/az and zoom. (To keep panning smooth, the star field is redrawn when you stop moving rather than on every frame.)
- **Live catalogue positions** — every object the planner currently lists is plotted at its real-time altitude/azimuth, recomputed from the site longitude and refreshed every 30 seconds. Objects below the horizon are hidden.
- **Imaging-history overlay** — objects you have already imaged are drawn in their own colour, sized by total integration time (cross-referenced through `targetSummaryModel`), each with its diurnal **path** across the sky; catalogue objects you have not imaged appear as small faint dots.
- **Selected object highlighted** — the selected object is ringed and its path drawn thicker in its colour; the selection is mirrored two-way with the planner's Sky Arc, so picking an object in the dome loads it in the planner detail panel (and vice-versa).
- **Grid overlays** — horizon circle, altitude rings (15°–75°), azimuth spokes with the meridian (N–S) emphasised, cardinal/intercardinal labels, and the zenith point, all sampled and drawn through the same projector. Toggle with the **Grid** button; object labels toggle with **Labels**.

A legend in the side panel explains each marker (star, catalogue object, imaged target, selected). The window opens with the planner's current location; it needs a site location and a computed object list.

---

## Horizon Limit

A configurable minimum altitude (default 15°) excludes objects that never rise high enough for useful imaging. Objects below this threshold are omitted from results entirely.

---

## Seestar S50 Mode

When **Seestar mode** is enabled the catalog is pre-filtered to objects that the Seestar S50 smart telescope can reasonably image. This takes into account the telescope's aperture, focal length, and tracking limits. Useful for planning a night with the Seestar without wading through objects that require a larger instrument.

The `SeestarService` additionally polls for a physically connected Seestar S50 via USB and reports connection status, mount path, and free storage.

---

## Night Scheduler

Objects can be toggled in/out of a per-night plan directly from the Planner. The schedule is managed by `SchedulerService` and persisted via `QSettings`, so it survives between app restarts.

- `schedulerService.toggleObject(date, name)` — add or remove an object from a night's plan
- `schedulerService.objectsForDate(date)` — retrieve the list for a given night
- `schedulerService.countForDate(date)` — quick count for UI badges

---

## Planner Calendar

The calendar at the bottom of the Planner doubles as a session planner. It uses the same look and the same **month / 7-day / 3-day** view model as the [[Getting Started|Imaging Calendar]], selectable from the **View** control:

- **Compact** — full month grid.
- **Normal** — the 7-day week containing the selected night, each day a full weekday-width column.
- **Detailed** — a 3-day view splitting the width into thirds, with the most room per night.

Navigation (`‹ ›`) steps by month / week / 3 days to match, and the calendar follows the planned night (set with the header arrows or by clicking a day). Each cell shows the day number, moon phase, and weather (cloud cover, temperature, and humidity together), and the scheduled targets as coloured pills. Selecting a day highlights just its **outer box**.

**Selecting objects** — in Normal and Detailed views, clicking a scheduled target pill switches the planner to that night and loads the object into the detail panel (stats, Sky Arc, etc.), matching it against the recomputed object list.

### Time-blocking (Detailed view)

In **Detailed (3-day)** view each cell is split: the scheduled-target pills list in the upper area, and the bottom third is a **horizontal night timeline** running 18:00 → 06:00. With an object selected, **drag across the timeline** to block out an observing slot for it — drags snap to 15-minute steps and show a live coloured preview. Each block is a coloured horizontal bar (one lane per block) labelled with the object and its time range; **click a bar to remove it**.

Time blocks are stored by `SchedulerService` independently of the object list and persist via `QSettings`:

- `schedulerService.addBlock(date, name, startMin, endMin)` — add a block (minutes measured from 18:00)
- `schedulerService.removeBlockAt(date, index)` — remove a block
- `schedulerService.blocksForDate(date)` — list a night's blocks as `{ object, start, end, index }`

---

## Wikipedia Panel

Select any object in the Planner list to see live data from Wikipedia alongside the stats panel.

When an object is selected, `WikiService` fires a single `action=query` request to the MediaWiki API using `prop=pageimages|extracts` with `redirects=1`. Redirect chains (e.g. "M 31" → Andromeda Galaxy) are resolved automatically server-side.

The panel shows:

- **Thumbnail** — the Wikipedia lead image for the article, displayed to the right of the Magnitude / Size / Peak Altitude stats grid. Sized to fit the height of the stats block.

A `BusyIndicator` spins in the thumbnail area while the request is in flight. If the object has no Wikipedia article the thumbnail area is hidden and no error is surfaced to the user.

Catalog name normalisation (e.g. "M31" → "M 31", "NGC224" → "NGC 224") is applied in `WikiService::articleTitle()` before the API call so that standard Wikipedia article titles are matched correctly.
