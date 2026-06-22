# Release Notes — 1.0.2a

**Meridian 1.0.2a** adds multi-folder scanning, persistent image rejection, a viewed-image thumbnail strip, and several AppImage and UI fixes.

---

## What's New

### Multi-Folder Scan

You can now add any number of root directories to a single scanning session. Previously Meridian was limited to one root folder.

- **Add Folder** button (and `Ctrl+O`) appends a directory to the scan list instead of replacing the previous one
- All added directories appear in a list in the controls panel; each has a **✕** button to remove it individually
- A spinning indicator appears next to each folder as the scanner processes it
- **Partial results are published as each folder finishes** — the metadata table, target summary, and calibration summary update progressively; you do not have to wait for the entire scan to complete before browsing results
- All **Advanced Tools** operations (Organise Stacked, Siril Prep, Scan/Delete JPG, Remove Empty Folders) now operate across the full set of added directories

### Image Rejection Persistence

Rejection marks are now saved to disk immediately so they survive application restarts.

When you mark an image as rejected in the viewer, Meridian writes a small sidecar file alongside the FITS file:

```
my_image.fits       ← the FITS file (never modified)
my_image.fits.mrj   ← rejection sidecar  {"rejected":true}
```

On the next scan, any file with a `.mrj` sibling is automatically pre-marked as rejected in the viewer. The metadata table also exposes a `Rejected` column so the state is visible in the file list.

Sidecar files are removed when you **Unreject** an image or when **Finalize** moves the FITS file to the `rejected/` folder.

### Thumbnail Strip

The FITS Image Viewer now shows a horizontal thumbnail strip along the bottom of the image area.

- The strip appears after you open the first image and shows every image viewed in the current session, in order
- The **current image** is highlighted with a blue border
- **Rejected images** show a red dot in the top-right corner of their thumbnail
- **Click** any thumbnail to jump directly to that image
- Thumbnails load asynchronously in the background and are cached for the session
- The strip auto-scrolls to keep the current image visible when you navigate

### JPEG Viewer Support

The Image Viewer now opens `.jpg` and `.jpeg` files in addition to FITS. Click any JPEG row in the file table (e.g. after running **Scan for JPG Files**) to view it in the same viewer window.

Stretch, denoising, and rejection controls are automatically hidden for JPEG files — the image is displayed directly without any processing.

### AppImage — KIO Worker Bundling

The AppImage now bundles `kio_file.so` and `kio_trash.so` KIO worker plugins. This fixes the **"Unable to create KIO worker. Unknown protocol 'file'"** error that appeared when using the native KDE file picker on systems where KIO workers were not already available at the system KDE plugin path.

---

## Changes

- **Scan button** is now **Scan FIT** and is disabled until at least one folder has been added
- The directory list appears between the main buttons and the progress bar in the controls panel
- **Advanced Tools** panel property renamed from `directory` (single path) to `directories` (list) — all tools receive and iterate the full directory list
- `File → Add Folder…` (was "Open Directory…")
- `FitsScanner` emits `partialScanCompleted` after each directory in addition to `scanCompleted` at the end; both signals carry cumulative results so the same handler can be used for both
- **Seestar panel** moved from a fixed overlay in the top-right corner into the main scrollable content area, consistent with all other panels

---

## Bug Fixes

- Fixed `Layout.fillWidth` runtime error in the directory list delegate (replaced `Row` with `RowLayout`)
- Fixed `rejectFile()` leaving `.mrj` sidecar files behind when moving FITS files to the rejected folder
- Fixed Seestar `MyWorks/` folder not being auto-added when the telescope is already connected at launch (initial `poll()` fires before QML `Connections` are wired; added `Component.onCompleted` check)
- Fixed thumbnail strip `scrollToCurrent` reference error (`Connections` scope requires qualified `thumbnailStrip.scrollToCurrent`)
- Fixed thumbnail strip scroll call using non-existent `positionViewAt` — corrected to `positionViewAtIndex`
- Fixed About dialog SVG icon not loading in AppImage (wrong QRC prefix `qt/qml/Meridian` → `Meridian`)
- Fixed `QNetworkAccessManager` thread-safety warning — scan signal handlers now run on the main thread via a queued connection context
- Fixed Wikipedia lookup showing "The page you specified doesn't exist" — switched from `action=parse` to `action=query&prop=pageimages|extracts&redirects=1` which handles redirect chains (e.g. "M 31" → Andromeda Galaxy) automatically
- AppImage: bundled xcb, TLS, GL integrations, QML modules, SVG plugin, JPEG plugin (`libqjpeg.so` + `libjpeg.so.8`), and KIO workers for portable operation on distributions without a full KDE installation

---

---

## Upgrading from 1.0 Beta

No database migration or configuration changes are required. Existing sessions load normally. Any `.mrj` sidecar files from previous manual rejection workflows will be picked up automatically on the first rescan.
