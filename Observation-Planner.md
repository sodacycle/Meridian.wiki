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

These same helpers (`toJD`, `lst`, `altitudeDeg`) are also exposed as `Q_INVOKABLE` methods so QML Canvas can draw altitude-over-time curves for selected objects.

---

## Sorting and Filtering

The `VisibleObjectsModel` supports:

- **Sort** by any column (name, magnitude, peak altitude, window, rise/set time) ascending or descending
- **Filter** by free-text search across name, common name, type, and constellation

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

## Wikipedia Panel

Select any object in the Planner list to see live data from Wikipedia alongside the stats panel.

When an object is selected, `WikiService` fires a single `action=query` request to the MediaWiki API using `prop=pageimages|extracts` with `redirects=1`. Redirect chains (e.g. "M 31" → Andromeda Galaxy) are resolved automatically server-side.

The panel shows:

- **Thumbnail** — the Wikipedia lead image for the article, displayed to the right of the Magnitude / Size / Peak Altitude stats grid. Sized to fit the height of the stats block.
- **Extract** — first paragraph of the article, shown below the stats if an extract is available. Truncated at 600 characters.

A `BusyIndicator` spins in the thumbnail area while the request is in flight. If the object has no Wikipedia article the thumbnail area is hidden and no error is surfaced to the user.

Catalog name normalisation (e.g. "M31" → "M 31", "NGC224" → "NGC 224") is applied in `WikiService::articleTitle()` before the API call so that standard Wikipedia article titles are matched correctly.
