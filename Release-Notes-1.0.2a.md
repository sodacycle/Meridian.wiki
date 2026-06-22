# Release Notes — 1.0.2a

**Meridian 1.0.2a** adds a viewable-area compass filter to the Observation Planner, a UTC/AM-PM clock toggle, a major sky arc overhaul with rise/set bearings and transit labelling, and fixes the visibility window to a consistent 18:00–06:00.

---

## What's New

### Viewable-Area Compass Filter

The Observation Planner now lets you narrow the planning scope to the sky you can actually see from your site. A compact control at the bottom of the detail panel provides:

- **8 compass-sector toggles** — tap the directions you can see (N, NE, E, SE, S, SW, W, NW), each a 45° sector. Non-contiguous views are supported — e.g. enable NE through S while leaving the westerly sky disabled.
- **Min altitude floor** — a configurable obstruction height (trees, buildings, walls) in degrees.
- **"Show only objects in my sky"** — when ticked, the Observable Objects list is filtered to objects that actually pass through an enabled sector above the altitude floor during the night.

On the sky arc, in-view stretches are drawn solid in the highlight colour while obstructed stretches are dimmed. The compass strip at the bottom reflects viewable status at each hour. **All sky** restores every sector and resets the floor to 15°.

### UTC / AM-PM Clock Toggle

A small toggle next to the search box switches every time in the planner between two formats:

- **UTC** — 24-hour `HH:MM` in Coordinated Universal Time.
- **AM-PM** — the observing location's local time as 12-hour `H:MM AM/PM`, derived from longitude as local mean solar time (UTC + longitude/15).

The column header switches between `UTC Visible` and `Local Visible` to match. The setting is session-only.

### Sky Arc Overhaul

The sky arc has been substantially rebuilt:

- **Rise / set annotations** — UTC times labelled at the arc endpoints (▲ rise, ▼ set), each followed by a 16-point compass bearing (e.g. `▲ 21:30 ESE`). Interpolated to sub-step precision.
- **Transit / peak label** — a vertical dashed line at meridian crossing with peak altitude, UTC time, and compass bearing.
- **Hourly time axis** — dashed vertical gridlines and UTC labels at each whole hour across the night.
- **Compass strip** — a row beneath the time axis showing the object's 16-point compass direction at each hour it is above the horizon. Entries are highlighted inside the viewable area and dimmed otherwise.
- **Twilight shading** — vertical colour bands across the canvas reflecting the sun's position (astronomical, nautical, civil twilight).
- **Midnight dot** — a filled circle on the arc at local midnight.
- **Fixed night window** — the arc now spans exactly 18:00–06:00 local time, matching the planner's visibility filter.
- **Scrollable detail panel** — the entire detail area scrolls (like the FITS viewer), keeping the sky arc at a usable minimum size regardless of window dimensions.

### `azimuthDeg()` C++ Helper

A new `Q_INVOKABLE` method `PlannerService::azimuthDeg()` returns a compass bearing measured from North (0° = N, 90° = E), increasing eastward. It is used by the sky arc for rise/set bearings, the compass strip, and the transit label. Also exposed for use in QML Canvas drawing.

---

## Changes

- **Planner visibility window** fixed to **18:00–06:00 local time** (was 17:00–05:00). The night reference changed from 23:00 to 00:00 midnight so the ±6h half-window correctly spans 6pm–6am.
- **Sky arc night window** no longer dynamically computes horizon-to-horizon based on sun altitude. It now uses a fixed ±6h window centred on local midnight, matching the planner object filter.
- **README.md** — updated project structure tree with all 14 C++ services and 12 QML files; added `Qt6::Positioning` to required modules; added feature documentation for Light Pollution, Location Service, and Observation Scheduler.
- **Wiki** — fixed broken `[[Release Notes 1.0 Beta]]` link in Home.md; added `build-windows.ps1` to the Architecture.md tree; added console log panel to File-Organizer.md; updated Roadmap.md macOS section.
- **Orphan file removed** — root-level `qml/ProgressIndicator.qml` (unused duplicate) deleted.
- **Version bumped** to 1.0.2a throughout (CMakeLists.txt, About dialog, user-agent string, appstream metadata).

---

## Upgrading from 1.0.1a

No database migration or configuration changes are required. Existing sessions load normally. The new viewable-area and clock controls are session-only and reset when the app restarts.
