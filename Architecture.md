# Architecture

Meridian is a **C++17 backend with a Qt 6 / QML interface**. Reading files, networking and all calculations live in C++ services. QML shows them through properties, signals and models, and holds no such logic itself.

---

## Folders

```
Meridian/
├── src/            C++ services and models, the two catalogs and the map of lights at night
├── qml/            Pages and dialogs
│   ├── components/ Reusable parts
│   └── style/      Meridian's own look for the standard controls
├── i18n/           Translations, one file per language
├── tests/          Automatic tests
├── resources/      Icons and system files for Linux, Windows and macOS
│   ├── appstream/  Description for Linux app stores
│   └── images/     Pictures for the README
└── .github/        Automatic builds for Linux, Windows and macOS
```

---

## Services

All services are created in `main.cpp` and given to QML under the name in the second column.

### Photos and files

| Class | In QML | Job |
|---|---|---|
| `FitsScanner` | `scanner` | Lists all photos, shows them early from their file names, then reads the details |
| `FitsParser` | | Reads FITS headers |
| `SessionStore` | `sessionStore` | Saves what was read in SQLite, for resuming and for skipping unchanged files |
| `MetadataTableModel` | `metadataModel` | The one place in memory that holds all photo details, with sorting and filters |
| `TargetSummaryModel`, `CalibrationSummaryModel`, `CatalogModel` | `targetSummaryModel`, `calibrationSummaryModel`, `catalogModel` | Totals by object, calibration set and catalog |
| `PhotoGalleryModel` | *(type)* | Photos grouped by object, for My Photos and Create |
| `SeestarService` | `seestarService` | Finds a connected Seestar and copies single files safely |
| `PhotoIntake` | `photoIntake` | Copy and sort: copying, sorting, JPEGs and exact copies |
| `FileOrganizer` | `organizer` | The single-purpose file tools |
| `ExportService` | `exportService` | CSV and printable reports |

### Pictures

| Class | In QML | Job |
|---|---|---|
| `FitsPixelReader` | | Reads the pixels of a FITS file: mono, colour or Bayer |
| `FitsImageProvider` | `image://fitsprovider/` | Turns a photo into something to show |
| `PictureMaker` | | Stretch, finish and trimming, shared by the viewer and saving |
| `PictureService` | `pictureService` | Saves JPEG, PNG and TIFF |
| `StarFinder` | | Finds stars and measures their size, shape and brightness |
| `FrameCullingService` | `cullingService` | Check photos |
| `StackingService` | `stackingService` | Combining, calibration, drizzle and comets |
| `StarMatch`, `SkyPlacement`, `SkyMosaic` | | Match star patterns, read where a photo points, and place mosaic photos on the sky |
| `SirilService` | `sirilService` | Opens photos in Siril, or lets it combine them |

### Sky

| Class | In QML | Job |
|---|---|---|
| `CatalogService` | `catalogService` | NGC, IC and Messier objects, and bright stars |
| `PlannerService` | `plannerService` | What is up between dusk and dawn, and where |
| `TonightPicksModel` | *(type)* | Best picks |
| `MovingObjectsModel` | *(type)* | Planets and comets, with comet orbits from the Minor Planet Center |
| `SolarSystem` | | Works out where the Moon, planets and comets are |
| `ObjectPictures` | `objectPictures` | Pictures for Best picks: your own stacks, or Wikipedia with credit |
| `SchedulerService` | `schedulerService` | Planned objects and times |
| `LocationService` | `locationService` | Where you are |
| `WorldClock` | `worldClock` | Which clock times are shown in |
| `WeatherService` | `weatherService` | Weather from Open-Meteo, and the Moon's phase |
| `LightPollutionService` | `lightPollutionService` | How dark the sky is: estimated from the lights in `src/night-lights.bin`, or chosen by the user for each place |
| `WikiService` | `wikiService` | Descriptions from Wikipedia |
| `WebStore` | `webStore` | Keeps answers from the internet on disk, measures them and clears them |

### The app itself

| Class | In QML | Job |
|---|---|---|
| `AppSettings` | `appSettings` | Preferences, shared by every window, and which tips have been seen |
| `UpdateService` | `updateService` | Looks for a new release on GitHub, downloads and checks it, and swaps the AppImage. Before the swap it starts the new file with `--check`, which must print `Meridian` and the version, so every release has to keep that option |
| `Language` | `language` | Language choice and translations |
| `Appearance` | | Meridian's look, or the desktop's |

**Answers from the internet** go through `WebStore`. A service asks it first, and uses the network only when there is no answer or it is too old. If the network fails, an older answer is used. Only answers that could be read are kept. File names are hashes, so they do not show places or objects. When the user turns keeping off, nothing is read or written, and everything kept is deleted.

Smaller helpers: `pathrules.h` (file names and paths on each system, and leaving the telescope alone), `coarselocation.h` (rounding the location before going online), `bundlepaths.h` (keeping the AppImage's own libraries away from other programs) and `objectnames.h` (names of well-known objects).

---

## The interface

`main.qml` shows the privacy page and the welcome, then `AppShell.qml`: the one window with the menu, the pages, back and forward, and the shared dialogs. `SectionTips.qml` shows the guide of a page; the steps themselves are in `qml/guides/`. `src/tips.cpp` places the tooltips and turns them on or off. The pages under **Tonight** share their night, location and object through `SkyPlan.qml`. Colours and sizes come from `Theme.qml`.

---

## From folder to screen

```
Folders ──▶ FitsScanner ──▶ names first ──▶ My Photos shows the objects
                 │
                 └──▶ details ──▶ models ──▶ tables, totals, calendar
                          │
                          └──▶ SessionStore (saved every few seconds)
```

---

## Choices behind the design

- **No FITS library.** The format is simple enough to read directly, which keeps Meridian easy to build. One pixel reader serves the viewer, star finding and stacking.
- **The window never waits.** Anything slow runs in the background with progress and a way to cancel.
- **One copy of the data.** The table asks the C++ model for the rows on screen, instead of handing everything to QML.
- **Originals are safe.** Pixel data is never written back, files are replaced only after a complete copy, and nothing on the telescope is changed.

### Large libraries

The objects appear from the file names alone, and the details are read behind them. How long that takes depends on the drive:

| 1,944 photos, 8.1 GB | SSD | External hard drive over USB |
|---|---|---|
| Showing the objects, with the folder list already in memory | under 0.5 seconds | under 0.5 seconds |
| Reading every detail for the first time | about 0.5 seconds | 17 seconds, about 9 ms per photo |

[[All measurements and the drives used|Installation#what-to-expect-from-your-drive]]

With 85,000 photos, moving the table to C++ in 1.0.4a brought memory down from 2.8 GB to 1.8 GB.

---

## Tests

The tests in `tests/` make their own star fields and photos, so they need no real ones. They cover reading, copying and sorting, the planner around the world, planned times, planets and comets, pictures and what is kept from the internet, the welcome and the tips, translations, star finding, checking, stacking, finishing and Siril. [[Installation|Installation#run-the-tests]] shows how to run them.

---

## Translations

Text in QML goes in `qsTr()`, and in C++ in `tr()`. Use placeholders (`%1`) instead of joining pieces of sentences. Names used as keys, such as column names, stay in English and are translated where they are shown.

After changing a text:

```bash
cmake --build build --target update_translations
```

Then fill in the new texts in `i18n/`. `tst_language` checks that placeholders and tags match. To add a language, add its code to the list in `CMakeLists.txt` and in `src/language.cpp`.
