# Getting Started

## First Launch

When Meridian opens you will see the main window with an empty metadata table. The application immediately:

1. Requests your GPS location from the OS (used for weather and the observation planner)
2. Falls back to coordinates found in your FITS headers if the OS position is unavailable

No configuration is required before scanning.

---

## Scanning a Folder

Click the folder icon or the **Open Folder** button in the controls panel, then choose the root of your FITS file tree. Meridian recursively walks all subdirectories looking for files with `.fit` or `.fits` extensions.

Progress is displayed in real time. When the scan completes:

- The **Metadata Table** is populated with one row per FITS file
- The **Target Summary**, **Calibration Summary**, and **Catalog Breakdown** tabs update automatically
- The **Imaging Calendar** fetches historical weather data for the date range covered by your files

Scanning is non-destructive — no files are moved, renamed, or modified.

---

## Navigating the UI

### Main Tabs

| Tab | Contents |
|---|---|
| **Metadata** | Full table of all scanned FITS files and their header fields |
| **Targets** | Per-object summary: exposure time, sub count, filters, equipment |
| **Calibration** | Calibration frames grouped by type and settings |
| **Catalog** | Imaging history grouped by astronomical catalog |
| **Calendar** | Month view with session history, moon phase, and weather |

### Filtering

- Click a **target name** in the Target Summary to filter the metadata table to that object
- Click a **catalog entry** in the Catalog Breakdown to filter to objects from that catalog
- Click a **date** in the Imaging Calendar to filter to all images from that night
- Use the **target/catalog dropdowns** in the controls panel to filter directly

Click **Show All** (appears after filtering) to restore the full list.

### Opening an Image

Click any row in the metadata table to open that FITS file in the [[FITS Image Viewer]]. Use `←` / `→` keyboard shortcuts to step through images without returning to the table.

---

## Observation Planner

Click **Planner** in the toolbar to open the [[Observation Planner]] window. If your location was obtained automatically it is pre-filled. Meridian computes which objects are visible tonight and ranks them by peak altitude.

Use the night offset slider to plan sessions for upcoming nights. Objects can be added to the per-night schedule and retrieved later via `SchedulerService`.

---

## File Organiser Tools

The **Advanced Tools** panel (wrench icon) contains batch operations: organising stacked files, Siril folder prep, JPG cleanup, and empty directory removal. See [[File Organizer]] for details.

---

## Tips

- **Temperature units** — click the `°C / °F` button in the calendar header to toggle units. The preference is remembered across sessions.
- **Wikipedia info** — in the Planner, select any object to see a Wikipedia infobox panel fetched on demand.
- **Seestar mode** — if you image with a Seestar S50, enable Seestar mode in the Planner to restrict results to objects within the telescope's reach.
- **Light pollution** — Meridian automatically looks up your Bortle class and SQM value from your GPS or FITS coordinates.
