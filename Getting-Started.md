# Getting Started

## First Launch

When Meridian opens you will see the main window with an empty metadata table. The application immediately:

1. Requests your GPS location from the OS (used for weather and the observation planner)
2. Falls back to coordinates found in your FITS headers if the OS position is unavailable

No configuration is required before scanning.

---

## Adding Scan Folders

Meridian supports scanning **multiple root directories** in a single session. You can combine drives, network shares, or separate imaging nights into one unified view.

Click **Add Folder** in the controls panel (or use **File → Add Folder… `Ctrl+O`**) and choose any root of your FITS file tree. Repeat to add more directories. Each added folder appears in the directory list below the main buttons, with a **✕** button to remove it.

When you are ready, click **Scan FIT** (or **File → Scan FITS Files `Ctrl+Shift+S`**). Meridian recursively walks all added directories looking for files with `.fit` or `.fits` extensions.

**During the scan:**
- A spinning indicator appears next to each folder as it is being processed
- Partial results appear in the metadata table as each folder finishes — you do not have to wait for all folders to complete
- The status bar shows which file is being processed and how many have been found so far

When the scan completes:

- The **Metadata Table** is populated with one row per FITS file across all directories
- The **Target Summary**, **Calibration Summary**, and **Catalog Breakdown** update automatically
- The **Imaging Calendar** fetches historical weather data for the full date range covered

Scanning is non-destructive — no files are moved, renamed, or modified.

---

## Navigating the UI

### Main Sections

| Section | Contents |
|---|---|
| **Controls Panel** | Add/remove folders, scan, stop, advanced tools, and status |
| **Seestar Panel** | Connection state, telescope file detection, and free-space readout for a connected Seestar telescope |
| **Target Summary** | Per-object summary: exposure time, sub count, filters, equipment |
| **Catalog Breakdown** | Imaging history grouped by astronomical catalog |
| **Imaging Calendar** | Month view with session history, moon phase, and weather |
| **Calibration Summary** | Calibration frames grouped by type and settings |
| **File Details Table** | Full table of all scanned FITS files and their header fields |

### Filtering

- Click a **target name** in the Target Summary to filter the metadata table to that object
- Click a **catalog entry** in the Catalog Breakdown to filter to objects from that catalog
- Click a **date** in the Imaging Calendar to filter to all images from that night

Click **Show All** (appears after filtering) to restore the full list.

### Opening an Image

Click any row in the metadata table to open that FITS file in the [[FITS Image Viewer]]. Use `←` / `→` keyboard shortcuts to step through images without returning to the table. The **Thumbnail Strip** at the bottom of the viewer shows every image you have visited this session — click any thumbnail to jump back to it.

---

## Observation Planner

Click **Open Planner** in the controls panel to open the [[Observation Planner]] window. If your location was obtained automatically it is pre-filled. Meridian computes which objects are visible tonight and ranks them by peak altitude.

Use the night offset slider to plan sessions for upcoming nights. Objects can be added to the per-night schedule and retrieved later via `SchedulerService`.

---

## File Organiser Tools

The **Advanced Tools** panel contains batch operations: organising stacked files, Siril folder prep, JPG cleanup, and empty directory removal. All tools operate across **all added scan directories** simultaneously. See [[File Organizer]] for details.

---

## Tips

- **Temperature units** — click the `°C / °F` button in the calendar header to toggle units. The preference is remembered across sessions.
- **Wikipedia info** — in the Planner, select any object to see a Wikipedia thumbnail and article summary fetched on demand.
- **Seestar mode** — if you image with a Seestar S50, enable Seestar mode in the Planner to restrict results to objects within the telescope's reach.
- **Light pollution** — Meridian automatically looks up your Bortle class and SQM value from your GPS or FITS coordinates.
- **Rejection persistence** — rejected images are saved as `.mrj` sidecar files on disk so your culling work survives between sessions.
