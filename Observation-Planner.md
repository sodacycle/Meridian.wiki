# Observation Planner

The Observation Planner computes which deep-sky objects are visible from your location on a given night and ranks them by peak altitude. All astronomical math runs in C++ — no external library or network call is needed for the calculations themselves.

![Observation Planner](images/planner.png)

The **Detailed Sky View** is a full 360° interactive dome with a RA/Dec grid and live star positions:

![Detailed Sky View](images/sky-arc.png)

---

## Opening the Planner

Click **Planner** in the toolbar. If your GPS position was obtained automatically at startup it is pre-filled. Otherwise enter latitude and longitude manually.

---

## Page layout

The whole planner page **scrolls as one** (a single vertical scroll below the manual-location bar, which stays pinned at the top). Nothing inside scrolls on its own — instead the sections stack and the page grows:

- **Observable Objects list** (upper left) — the sortable/searchable target table. Its height tracks the upper working area, so it extends as that area grows.
- **Detail column** (upper right) — the selected object's stats, Wikipedia thumbnail, Sky Arc, light-pollution panel, and viewable-area controls. As this column's content grows (e.g. when the Wikipedia thumbnail or light-pollution lookup loads), the upper area grows with it and **pushes the rest of the page downward**.
- **Calendar** (bottom) — drawn at its natural full height (no internal scroll); it sits below the upper area and is pushed down as the detail column grows.

When everything fits, the upper area fills the window and the calendar sits at the bottom; when the detail column grows past that, the page scrolls and the calendar moves below the fold.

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

These same helpers (`toJD`, `lst`, `altitudeDeg`, `azimuthDeg`) are also exposed as `Q_INVOKABLE` methods so the QML Canvas views can plot object positions and paths — the planner's Sky Arc horizon dome and the main-window Observed Sky Paths chart. `azimuthDeg` returns a compass bearing measured from North (0° = N, 90° = E), increasing eastward. A simplified solar position algorithm runs in JavaScript alongside these to compute sun altitude, driving the twilight shading on the Observed Sky Paths chart, the sunset/sunrise markers on the Sky Arc, and the sunset→sunrise window of the Detailed Sky View.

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

Selecting an object opens a sky arc panel below the object's stats and just above the light-pollution panel. It is part of the right-hand detail column, which grows with its content and pushes the rest of the page down (the whole page scrolls — see [Page layout](#page-layout) above); the arc itself is drawn at a fixed 240 px tall.

The Sky Arc is a **horizontally-locked sky dome** — the same focus-centred azimuthal-equidistant projection as the [Detailed View](#detailed-sky-view) dome, but confined to the panel and locked so it can only rotate around the horizon. The view always looks **at the horizon** (the curved horizon line runs across the bottom, the zenith is at the top), with the cardinal/intercardinal labels (N · NE · E · SE · S · SW · W · NW) sitting on the horizon. Only the **degree lines of the skybox** are drawn — there is no background star field.

- **Horizontally locked** — you can drag left/right (or horizontally scroll) to spin the dome around the horizon; the altitude/vertical aim never changes. The view auto-centres on the object's meridian (transit) direction when you select a new object or change the night.
- **Panning is bounded by your viewable area** — when you have enabled all directions, the dome pans freely through the full 360°. When you have disabled some, panning is **clamped to the enabled compass sectors** (the [viewable-area](#viewable-area) band), so you can only swing across the sky you can actually observe; if that band is narrower than the current field of view the dome simply locks centred on it. The bound updates live as you toggle directions and tightens/loosens with zoom.
- **Zoom the horizon** — use the **+ / −** buttons in the panel header, or scroll the wheel up/down while hovering the arc. Zoom **stretches the view horizontally** (a narrower slice of horizon fills the panel), and as you zoom in the azimuth grid and labels subdivide automatically — extra **degree marks appear between the cardinal directions** (45° → 30° → 15° → 10° → 5° → 2° → 1° as space allows), with their azimuth value printed on the horizon.
- **Skybox grid** — altitude rings at 15°/30°/45°/60°/75° (labelled up the centre), azimuth spokes (cardinals at the base zoom, subdividing as you zoom in) with the N–S meridian emphasised, and a bright horizon line.
- **Object path** — the selected object's full above-horizon track is projected through the same dome as a curve.
- **Markers** — a dot at the object's transit (peak altitude + UTC time), and dots where the object sits at **sunset (▲)** and **sunrise (▼)** so you can see the night window on its path.
- **Below-horizon notice** — if the object never rises during the night, the panel says so instead of drawing an empty graph.


### Viewable area

A compact control at the very bottom of the detail panel — below the light-pollution / recommended-observation panels — lets you narrow the planning scope to the sky you can actually see from your site. Along with the light-pollution panel, it stays visible even when no object is selected (unlike the per-object title, stats, and sky arc above), so you can configure your sky first and then browse:

- **Compass-sector toggles** — the sky is divided into 8 directions (N, NE, E, SE, S, SW, W, NW), each a 45° sector. Tap the directions you *can* see to enable them; disabled directions are treated as obstructed. Because each sector toggles independently, non-contiguous views work too — e.g. enable `NE`, `E`, `SE`, `S` for a site that can see north-east through south but has no westerly sky at all, or leave gaps for obstructions on opposite sides.
- **Min altitude** — `Min altitude ≥ [n]°`, a horizon-obstruction floor (trees, buildings, walls).

The object is considered **in view** when its azimuth falls in an enabled sector *and* its altitude is at or above the floor. The enabled sectors set the **Sky Arc** panning bounds (above) and the **Detailed View** dome's opening direction, and — with **Show only objects in my sky** — filter the Observable Objects list. **All sky** restores every sector and `Min altitude ≥ 15°`. The setting is session-only and resets when the app restarts.

**Show only objects in my sky** — when this box is ticked, the Observable Objects list itself is filtered to objects that actually pass through an enabled sector above the altitude floor during tonight's darkness window; everything that can only be seen in an obstructed direction is dropped from the list. The filter is applied in `PlannerService::setViewFilter()` and re-runs automatically whenever the sectors, altitude floor, location, or night changes. Unticking it (or **All sky**) restores the full list.

---

## Detailed Sky View

A **Detailed View** button beside the Sky Arc label opens a full 360° interactive sky dome in its own window (`SkyArcDetailedWindow.qml`), in the style of KStars and other planetarium tools.

The rendering follows KStars' projector model: a **focus-centred azimuthal-equidistant projection** drawn on a dark night-sky background. Rather than a fixed zenith-up bitmap, the view has a *focus* (the alt/az point at screen centre) and a *zoom scale*; every sky point is projected relative to that focus and then scaled to the viewport.

The window **opens looking at the horizon**, centred on the direction you can actually observe: the start azimuth is the circular mean of the [viewable-area](#viewable-area) directions you have enabled. With all directions enabled (the default) the view starts looking due **north** along the horizon. The level horizon line rests in the **bottom third** of the window so the sky fills the space above it; as you tilt the view upward the centre eases back toward the middle, and **Reset View** returns to the zenith for the familiar whole-hemisphere dome (horizon at the rim). The dome grows and shrinks with the window as you resize it.

**Which night, and when.** The dome renders the night selected in the planner — passed live from the night offset, so *Tonight*, *Tomorrow*, or any future night each show their own sky. For the chosen date it computes that night's **sunset→sunrise** window and draws the sky at a representative time inside it (the night's midpoint), with object paths clipped to those observing hours; star and object positions follow the date through the year (the sky rotates as the seasons turn). The one exception is the current night while you are actually out: **after sunset at your location**, the view tracks the **live current** sky instead of the midpoint, refreshing as the clock advances. The side-panel header names the night and whether it is showing *Live now* or the *Night midpoint*.

- **Star field** — a built-in bright-star catalogue (`src/bright-stars.json`, ~2,800 stars to magnitude 5.5, loaded via `CatalogService::brightStars()`) is plotted at each star's altitude/azimuth for the night being shown (see above), sized and brightness-faded by magnitude.
- **Pan re-centres the sky** — dragging moves the focus point across the sky (changing the centre's altitude and azimuth), exactly as KStars pans, so you can swing the view toward any horizon and keep panning past it. Scroll or **Zoom In/Out** changes the scale; **Reset View** returns to the zenith at 1×. The side panel shows the current focus alt/az and zoom. (To keep panning smooth, the star field is redrawn when you stop moving rather than on every frame.)
- **Catalogue positions** — every object the planner currently lists is plotted at its altitude/azimuth for the shown night time, computed from the site longitude. Objects below the horizon are hidden; on the live current night the positions refresh every 30 seconds.
- **Imaging-history overlay** — objects you have already imaged are drawn in their own colour, sized by total integration time (cross-referenced through `targetSummaryModel`), each with its **path** across the night's sunset→sunrise window; catalogue objects you have not imaged appear as small faint dots.
- **Selected object highlighted** — the selected object is ringed and its path drawn thicker in its colour; the selection is mirrored two-way with the planner's Sky Arc, so picking an object in the dome loads it in the planner detail panel (and vice-versa).
- **Grid overlays** — horizon circle, altitude rings (15°–75°), azimuth spokes with the meridian (N–S) emphasised, cardinal/intercardinal labels, and the zenith point, all sampled and drawn through the same projector. Toggle with the **Grid** button; object labels toggle with **Labels**.
- **RA/Dec coordinate grid** — an equatorial graticule of declination parallels and right-ascension meridians is drawn through the same projector, labelled in **RA (hours)** and **Dec (degrees)** in the style of the compass marks. Each label locks to its line but rides the **outer edge** of the window and stays **above the horizon**, so the numbers stay readable as you pan and zoom; the grid — like the azimuth degree marks between the cardinals — subdivides finer the further you zoom in.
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

Navigation (`‹ ›`) steps by month / week / 3 days to match, and the calendar follows the planned night (set with the header arrows or by clicking a day). Each cell shows the day number and a single weather/moon line, with the scheduled targets as coloured pills below. In **Detailed** view the line reads **cloud chance | temperature | 💨 wind speed & direction | 🌇 sunset – 🌅 sunrise | moon phase** (e.g. `☀️ 20% | 🌡 12°C | 💨 12 km/h NE | 🌇 21:45 – 🌅 06:12 | 🌕`). **Normal** view is more compact — it drops the sunset/sunrise times and the wind emoji (`☀️ 20% | 🌡 12°C | 12 km/h NE | 🌕`). Both are drawn ~20 % larger; the **month** view keeps `cloud | temperature | humidity | moon`. Selecting a day highlights just its **outer box**.

All weather figures are **focused on the overnight window** (20:00–06:00) rather than averaged across the whole day, so cloud, humidity, temperature, and wind reflect the hours you would actually be observing. Wind direction is a circular (vector) mean of the overnight hours.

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
