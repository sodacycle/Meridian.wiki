# Architecture

Meridian follows a clean **C++ backend / QML frontend** split. All business logic, file I/O, network requests, and astronomical math live in C++ services. The QML layer binds to these services through Qt's property and model systems — no logic leaks into QML.

---

## Project Structure

```
Meridian/
├── src/                    C++ backend
│   ├── main.cpp            Application entry point, wires all services together
│   ├── fitsparser.*        FITS header parser (no external library)
│   ├── fitsscanner.*       Async recursive file scanner (+ listFitsFiles for the viewer's Files tab)
│   ├── fitsimageprovider.* QML image:// provider — decodes FITS pixel data
│   ├── fitspixelreader.*   Shared raw-pixel FITS decoder (mono/RGB/Bayer)
│   ├── starfinder.*        Star detection + FWHM/eccentricity/flux measurement
│   ├── framecullingservice.* Frame culling — control-image analyzer + recommender (Q_OBJECT)
│   ├── metadatamodel.*     Four QAbstractListModels exposed to QML
│   ├── fileorganizer.*     Batch file operations (move, delete, Siril prep)
│   ├── catalogservice.*    Loads the built-in NGC/IC/Messier JSON catalog
│   ├── plannerservice.*    Astronomical visibility math + VisibleObjectsModel
│   ├── schedulerservice.*  Per-night observation schedule (persisted via QSettings)
│   ├── weatherservice.*    Open-Meteo HTTP fetcher
│   ├── locationservice.*   OS GPS position via Qt Positioning
│   ├── lightpollutionservice.* Bortle/SQM lookup by coordinates
│   ├── wikiservice.*       Wikipedia thumbnail + article-extract fetcher
│   ├── seestarservice.*    Seestar S50 USB mount detector
│   └── exportservice.*     CSV / printable-HTML export of summaries and history
├── qml/                    QML / UI layer
│   ├── main.qml            Root window, tab bar, top-level layout
│   ├── ControlsPanel.qml   Folder picker, filters, scan controls
│   ├── AdvancedToolsPanel.qml  Batch file operation buttons
│   ├── TargetSummaryView.qml
│   ├── CalibrationSummaryView.qml
│   ├── ImagingCalendar.qml
│   ├── CatalogBreakdown.qml
│   ├── ObservedSkyDome.qml      Altitude-vs-time chart of observed targets (main window)
│   ├── FileDetailsView.qml
│   ├── FitsImageViewer.qml     Tabbed viewer workspace (Viewer / Files / Culling / Stacking / Settings)
│   ├── FitsViewerManager.qml
│   ├── FileListView.qml        Files tab — .fit list from the scan folders
│   ├── CullingView.qml         Culling tab — control analyzer, recommender, culling workflow UI
│   ├── SettingsView.qml        Settings tab — auto-sort defaults + viewer stretch limits (QtCore Settings)
│   ├── PlaceholderSection.qml  Stacking tab placeholder
│   ├── PlannerWindow.qml
│   ├── AutoSortWindow.qml       Legacy standalone Auto-Sort window (superseded by the Culling tab)
│   ├── SkyArcDetailedWindow.qml 360° interactive sky dome (planetarium)
│   ├── AboutDialog.qml
│   └── components/         Reusable sub-components
│       └── ProgressIndicator.qml
├── appstream/              AppStream metadata for Linux app stores
├── resources/              Icons and desktop integration files
│   ├── meridian.svg
│   └── meridian.desktop
├── CMakeLists.txt
├── CMakePresets.json
├── build.sh
├── build-appimage.sh
└── build-windows.ps1
```

---

## Backend Services

All services are instantiated in `main.cpp` as stack objects. They are registered into the QML context before the engine loads, so every QML file can access them by name as if they were global objects.

### Data Services

| Class | Context name | Responsibility |
|---|---|---|
| `FitsScanner` | `scanner` | Recursively walks directories, parses FITS headers, emits `scanCompleted(meta, targets, cals)` |
| `FitsImageProvider` | *(image provider)* | Decodes FITS pixel data on demand for `image://fitsprovider/…` URLs in QML |
| `MetadataTableModel` | `metadataModel` | `QAbstractListModel` of all FITS rows; supports filter by target/date/catalog |
| `TargetSummaryModel` | `targetSummaryModel` | Per-target aggregates (exposure, sub count) |
| `CalibrationSummaryModel` | `calibrationSummaryModel` | Calibration frames grouped by type and settings |
| `CatalogModel` | `catalogModel` | Imaging history grouped by NGC/Messier/IC/… catalog |
| `FileOrganizer` | `organizer` | Batch move, delete, Siril prep — all async with progress signals |
| `ExportService` | `exportService` | Writes the Target Summary / session history to CSV, or a printable HTML report; caches the last scan's rows via `setData` |
| `FrameCullingService` | `cullingService` | Frame culling: runs `StarFinder` on a chosen control image, exposes its baseline metrics + an insufficient-usable-stars warning, and **recommends** a control by scoring compatible frames in parallel (`QtConcurrent::mapped` with progress) |

### Astronomy Services

| Class | Context name | Responsibility |
|---|---|---|
| `CatalogService` | `catalogService` | Loads `ngc-ic-messier-catalog.json` (13 000+ objects) at startup |
| `PlannerService` | `plannerService` | Computes tonight's visible objects; exposes `VisibleObjectsModel` |
| `SchedulerService` | `schedulerService` | Stores per-night object selections and timed observing blocks, persisted via `QSettings` |
| `LocationService` | `locationService` | Requests GPS position via `Qt::Positioning`; broadcasts via signal |
| `WeatherService` | `weatherService` | Fetches historical weather from Open-Meteo for the scan date range |
| `LightPollutionService` | `lightPollutionService` | Looks up Bortle class and SQM by coordinates |
| `WikiService` | `wikiService` | Fetches a Wikipedia lead-image thumbnail and article extract on demand |
| `SeestarService` | `seestarService` | Polls for Seestar S50 USB mount; exposes `connected`, `mountPath`, `freeBytes` |

---

## Data Flow

```
User selects folder
        │
        ▼
  FitsScanner (async, Qt::Concurrent)
        │  scanCompleted(meta, targets, cals)
        ├──▶ MetadataTableModel.setData()
        ├──▶ TargetSummaryModel.setEntries()
        ├──▶ CalibrationSummaryModel.setEntries()
        ├──▶ CatalogModel.buildFromTargets()
        └──▶ WeatherService.fetchWeatherForDateRange()
                    │
                    ▼
             Open-Meteo HTTP API
             (returns historical weather per day)

LocationService ──▶ WeatherService.setLocation()
               └──▶ LightPollutionService.fetch()
```

### Observation Planner Flow

```
User opens Planner
        │
        ▼
PlannerWindow.qml calls plannerService.compute(lat, lon, nightOffset)
        │
        ▼
PlannerService iterates CatalogService entries
  → computes Julian Date, GMST, LST
  → computes altitude, rise/set hour angles for each object
  → populates VisibleObjectsModel
        │
        ▼
QML table binds to plannerService.objects
```

---

## Key Design Decisions

**No external FITS library.** `FitsParser` reads FITS headers directly using the fixed 2880-byte block structure defined in the FITS standard. This keeps the dependency list minimal and build times fast.

**Stack allocation in `main.cpp`.** All backend objects live on the stack in reverse-destruction order: the QML engine is destroyed first while all services are still valid, preventing dangling-pointer crashes on exit.

**Async everywhere.** `FitsScanner` runs in a `QThreadPool` via `QtConcurrent::run`. `FileOrganizer` operations use the same pattern. `FrameCullingService` follows it too: a single control image is analyzed via `QtConcurrent::run` behind a `QFutureWatcher<FrameQuality>`, and the **recommender** maps `StarFinder` across every compatible candidate with `QtConcurrent::mapped`, reporting progress through the watcher. The UI thread never blocks.

**One FITS pixel decoder, shared.** `FitsPixelReader` factors the raw-pixel binary parsing (header block loop, BITPIX/BSCALE/BZERO, Bayer detection) out of `FitsImageProvider` into a reusable component. `FitsImageProvider` still owns display-only concerns (asinh stretch, denoising); `StarFinder` consumes `FitsPixelReader`'s plain luminance plane directly. This avoids two FITS binary parsers drifting apart.

**QSettings persistence.** User preferences (temperature unit, last folder, night schedule) are stored via `QSettings` in the standard platform location — no custom config file format to maintain.
