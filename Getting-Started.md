# Getting Started

## First Launch

### Access & Privacy consent

The very first time you run Meridian, before the main window opens, a one-time **Access & Privacy** window explains how the application uses your internet connection (secure lookups for location, weather, light pollution, and Wikipedia object info — no accounts, tracking, or file uploads) and your files (it reads only the folders you add, writes small `.mrj` rejection sidecars and a local session database, and sends deletions to the Trash). It also discloses that Meridian was designed and developed with the assistance of Claude (an AI assistant by Anthropic) under the author's direction, and summarises how it helped. Choose:

- **Agree & Continue** — your consent is remembered and the main window opens. You won't be asked again.
- **I Do Not Agree — Close** — a short notice explains that Meridian cannot run without this access; clicking **OK** closes the application without changing anything on your system.

Once consent has been given, Meridian goes straight to the main window on future launches.

### After consent

When the main window opens you will see an empty metadata table. The application then:

1. Requests your GPS location from the OS (used for weather and the observation planner)
2. Falls back to coordinates found in your FITS headers if the OS position is unavailable

If you have scanned before, a **Resume Previous Session** dialog appears first, reporting how many files and folders were saved and when they were last scanned. Choose **Resume Session** to reload everything instantly — metadata table, summaries, calendar, and folder list — with no rescan, or **Start Fresh** to clear the saved data and begin with an empty window. (See [Sessions & Incremental Scanning](#sessions--incremental-scanning) below.)

No configuration is required before scanning.

---

## Adding Scan Folders

Meridian supports scanning **multiple root directories** in a single session. You can combine drives, network shares, or separate imaging nights into one unified view.

Click **Add Folder** in the controls panel (or use **File → Add Folder… `Ctrl+O`**) and choose any root of your FITS file tree. Repeat to add more directories. Each added folder appears in the directory list below the main buttons, with a **✕** button to remove it.

When you are ready, click **Scan FIT** (or **File → Scan FITS Files `Ctrl+Shift+S`**). Meridian recursively walks all added directories looking for files with `.fit` or `.fits` extensions.

**During the scan:**
- A spinning indicator appears next to each folder as it is being processed
- Partial results appear in the metadata table as each folder finishes — you do not have to wait for all folders to complete
- The progress bar shows the full path of each file as it is scanned, alongside a running count of how many have been found

You can click **Stop** at any time. The scan halts immediately and the metadata for every file scanned **up to that point** — including a partially-scanned folder — is shown in the table, with the summaries and calendar built from it. Stopping does not discard work already done.

When the scan completes:

- The **Metadata Table** is populated with one row per FITS file across all directories
- The **Target Summary**, **Calibration Summary**, and **Catalog Breakdown** update automatically
- The **Imaging Calendar** fetches historical weather data for the full date range covered

Scanning is non-destructive — no files are moved, renamed, or modified.

---

## Sessions & Incremental Scanning

Every completed scan is saved to a local **SQLite database** in your application-data directory, together with the list of folders you scanned. This powers two things:

- **Resume on launch** — when a saved session exists, Meridian offers to **Resume** it (reloading all data instantly, with no rescan) or **Start Fresh** (clearing the database and starting empty). See [First Launch](#first-launch).
- **Incremental re-scanning** — when you scan a folder that is already saved, Meridian compares each file's modification time and size against the stored record. Unchanged files are reused without re-reading their headers, and only **new or modified** files are parsed; files that have since been deleted are dropped from the data. For large libraries this turns a full rescan into a near-instant refresh — you can re-scan after each imaging night and only the new subs are read.

Rejection marks (`.mrj` sidecars) are always re-checked during a scan, so Keep/Reject changes are reflected even for files that were otherwise unchanged.

---

## Navigating the UI

### Main Sections

| Section | Contents |
|---|---|
| **Controls Panel** | Add/remove folders, scan, stop, advanced tools, and status |
| **Seestar Panel** | Connection state, telescope file detection, and free-space readout for a connected Seestar telescope |
| **Target Summary** | Per-object summary: exposure time, sub count, filters, equipment |
| **Catalog Breakdown** | Imaging history grouped by astronomical catalog |
| **Observed Sky Paths** | Sky-arc chart of every observed target's altitude across tonight, each in its own colour |
| **Imaging Calendar** | Month view with session history, moon phase, and weather |
| **Calibration Summary** | Calibration frames grouped by type and settings |
| **File Details Table** | Full table of all scanned FITS files and their header fields |

### Menu Bar

The menu bar gives keyboard-driven access to the most common actions:

| Menu | Entries |
|---|---|
| **File** | Add Folder… `Ctrl+O` · Scan FITS Files `Ctrl+Shift+S` · Stop `Ctrl+.` · Exit `Ctrl+Q` |
| **Tools** | Open Planner… `Ctrl+P` · **Detailed Sky View… `Ctrl+Shift+P`** (opens the 360° planetarium dome) · Advanced Tools submenu (organise, Siril prep, empty-folder cleanup, JPG tools) |
| **View** | **Imaging Calendar View** submenu (Compact / Normal / Detailed) · **Show Observed Sky Paths** toggle · Open in Viewer · Reject / Delete the selected file |
| **Help** | About Meridian… |

The **Imaging Calendar View** items mirror the calendar's own **View** selector, and **Show Observed Sky Paths** hides or shows the sky-arc panel under the Catalog Breakdown.

### Filtering

- Click a **target name** in the Target Summary to filter the metadata table to that object
- Click a **catalog entry** in the Catalog Breakdown to filter to objects from that catalog
- Click a **date** in the Imaging Calendar to filter to all images from that night

Click **Show All** (appears after filtering) to restore the full list.

### Observed Sky Paths

Below the Catalog Breakdown, an altitude-vs-time sky-arc chart plots every observed target. Each target's altitude curve across tonight's night window (18:00–06:00 local) is drawn in its own colour, derived from the RA/Dec in its FITS headers and your site latitude. (The [[Observation Planner|planner's Sky Arc]] is a different, horizon-dome view.)

- The chart shares the planner's styling: **twilight shading** (astronomical / nautical / civil), the **15° planning limit** and 30°/60° altitude grid, and an **hourly UTC time axis**.
- A **colour legend** below the chart lists every observed target. **Click a target** (legend chip) to highlight its curve; every other curve greys out. Click it again, or click the chart background, to restore.

Requires a site location (captured from FITS headers or set in the planner) and FITS files with valid RA/Dec headers.

### Opening an Image

Click any row in the metadata table to open that FITS file in the [[Image Viewer]] — a tabbed workspace with a left rail (**Viewer / Files / Culling / Stacking / Settings**). You can also open the workspace on its own with the **Image Viewer** button in the controls panel, which lands on the **Files** tab so you can browse and pick a frame. In the Viewer tab, use `←` / `→` to step through images, and the **Thumbnail Strip** shows every image you have visited this session — click any thumbnail to jump back to it.

---

## Observation Planner

Click **Open Planner** in the controls panel to open the [[Observation Planner]] window. If your location was obtained automatically it is pre-filled. Meridian computes which objects are visible tonight and ranks them by peak altitude.

Use the night offset slider to plan sessions for upcoming nights. Objects can be added to the per-night schedule and retrieved later via `SchedulerService`.

---

## Auto-Sort (Frame Culling)

Open the Image Viewer and select the **Culling** tab. Choose a good control image — or press **Recommend for Me** to have Meridian score the frames matching your opened image and pick the sharpest, star-richest one — and it reports star count, FWHM, eccentricity, brightness, and background noise. See [[Auto-Sort]] for details. The rest of the culling workflow (batch comparison, Pass/Borderline/Reject decisions, review and apply) is present as a designed interface but not yet wired.

---

## File Organiser Tools

The **Advanced Tools** panel contains batch operations: organising stacked files, Siril folder prep, JPG cleanup, and empty directory removal. All tools operate across **all added scan directories** simultaneously. See [[File Organizer]] for details.

---

## Export / Reports

After a scan, **File → Export** saves your data for use elsewhere:

- **Target Summary (CSV)** — one row per target (target, FITS count, files with exposure, total integration time).
- **Session History (CSV)** — one row per scanned FITS file, with every metadata column.
- **Report (HTML)** — a self-contained, printable HTML page with your totals, the target summary, and the session history (rejected frames struck through). Open it in any browser and print or save to PDF.

Each option opens a save dialog, and the status line confirms where the file was written.

---

## Tips

- **Temperature units** — click the `°C / °F` button in the calendar header to toggle units. The preference is remembered across sessions.
- **Wikipedia info** — in the Planner, select any object to see its Wikipedia lead-image thumbnail, fetched on demand.
- **Seestar mode** — if you image with a Seestar S50, enable Seestar mode in the Planner to restrict results to objects within the telescope's reach.
- **Light pollution** — Meridian automatically looks up your Bortle class and SQM value from your GPS or FITS coordinates.
- **Rejection persistence** — rejected images are saved as `.mrj` sidecar files on disk so your culling work survives between sessions.
