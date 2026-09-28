# Release Notes — 1.0.4a

**Meridian 1.0.4a** turns the image viewer into a proper workspace and lands a complete **frame-culling** toolset. The viewer is now a tabbed shell — **Viewer · Files · Culling · Settings** — and the new **Culling** tab carries an end-to-end **Control → Analyze → Review → Apply** pipeline that flags subs measurably worse than a control image you choose. It builds on the sky-visualisation work in [[Release Notes 1.0.3a|1.0.3a]].

---

## At a Glance

### New Features

- **Image Viewer workspace** — the viewer is now a **tabbed workspace** with a left navigation rail: **Viewer** (image display and processing), **Files**, **Culling**, **Settings**, and a placeholder **Stacking** tab. It opens from a metadata-table row (onto the Viewer) or from a new **Image Viewer** button in the controls panel (onto Files). *(The feature was also renamed from "FITS Image Viewer" to simply "Image Viewer".)*
- **Files tab** — a browsable list of every `.fit` file in your scan folders, with the current file highlighted and rejected files flagged. Click a file to open it in the Viewer; the Viewer's ◀/▶ then step through the Files list you opened from.
- **Frame Culling (Auto-Sort)** — the **Culling** tab provides a full frame-culling pipeline, all in C++ (no external astrometry):
  - **Control** — analyze a chosen control image and read its baseline metrics (stars, usable stars, median FWHM, median star flux, median eccentricity, background level/noise). **Recommend for Me** picks one for you by scoring the frames compatible with your opened image — same target, filter, exposure, binning, gain, camera and telescope — in parallel off the UI thread, and choosing the sharpest, star-richest.
  - **Analyze** — choose which metrics to weigh and a sensitivity preset (**Conservative / Balanced / Aggressive**, or **Custom** for editable per-metric limits, saved between sessions), then batch-analyze every compatible frame and classify each **PASS / BORDERLINE / REJECT** (or **INSUFFICIENT DATA**) against the control.
  - **Review** — a Pass / Borderline / Reject summary with a rejection-reason breakdown, plus per-frame review of the rejected or borderline frames (each shown with your current Viewer stretch/denoise and its per-metric deviation from the control) with **Keep / Reject** overrides.
  - **Apply** — writes the approved rejection set to `.mrj` sidecars through the same mechanism as manual rejection, so the marks appear immediately in the **Viewer** and **Files** tabs and persist on the next scan. **Keep** unrejects: a frame you kept has its mark cleared on apply, and changing any decision re-enables Apply so you can write the updated set. Nothing is rejected without this confirmation, and no second rejection system is introduced.
- **Settings tab** — collects the Auto-Sort defaults (which metrics, default sensitivity) and the Viewer's **stretch / clip / denoise slider limits**, saved with `QtCore.Settings` so they persist between sessions.
- **Export / Reports** — **File → Export** saves the **Target Summary** or the full **session history** as **CSV**, or a self-contained **printable HTML report** (totals, target summary, and session history with rejected frames struck through). Backed by a new `ExportService`.

### Bug Fixes

- **AppImage now launches** — the packaging script wrote its `AppRun` launcher through a symlink that linuxdeploy leaves behind, which overwrote the real executable with the launcher script; the app then tried to exec a doubled `usr/bin/usr/bin/Meridian` path and failed to start. The launcher symlink is now removed before the script is written.
- **AppImage QML bundle** — the `QtCore` QML module (used by the new Settings tab) is now bundled, so the workspace loads correctly in the packaged AppImage.
- **CMake configure warnings** — the Qt QML policies `QTP0001` and `QTP0004` are set explicitly, clearing the author-warnings emitted during configuration.

### Under the Hood

- **New QML** — `CullingView.qml`, `FileListView.qml`, `SettingsView.qml`, and `PlaceholderSection.qml` make up the new viewer workspace (the standalone `AutoSortWindow.qml` is superseded by the Culling tab).
- **New backend** — `FrameCullingService` (`cullingService`) drives the whole culling pipeline, backed by a new `StarFinder` (C++ star detection + FWHM/eccentricity/flux measurement) and a shared `FitsPixelReader` (raw-pixel FITS decoder factored out of `FitsImageProvider`). Single-image analysis runs via `QtConcurrent::run`; the recommender and batch analyzer map `StarFinder` across compatible frames with `QtConcurrent::mapped` and progress. `FitsScanner::listFitsFiles()` enumerates the scan folders' `.fit` files for the Files tab.
- **QML resource policy** — `CMakeLists.txt` adopts the modern Qt policies (`QTP0001`/`QTP0004` NEW); the About dialog icon uses the matching `:/qt/qml/Meridian/` resource path.

---

## In Depth

### The Image Viewer workspace

The viewer is no longer a single image window. A left rail switches the content pane between **Viewer**, **Files**, **Culling**, **Settings**, and a reserved **Stacking** placeholder, so the same window now covers browsing, inspection, and culling. Opening a file from the metadata table lands on the Viewer; the new **Image Viewer** button opens the workspace on the Files tab so you can browse and pick a frame. The Viewer tab keeps everything from before — asinh stretch, clip, denoise, the rejection workflow, and the thumbnail strip — and its slider ranges are now governed by the Settings tab.

### Frame Culling

Culling compares your subs against one **control image** and surfaces the ones that are measurably worse — clouds, tracking drift, focus loss, transparency changes — without eyeballing every frame. Star detection runs entirely in C++: an iterative sigma-clipped background estimate, a connected-component search for sources above `background + 5σ` with footprint and edge filtering, and a second-moment ellipse fit for FWHM and eccentricity; colour/OSC frames are analyzed on a superpixel luminance plane.

The recommender and the batch analyzer only ever consider frames **compatible with the image you opened** (matched on target, filter, exposure, binning, gain, camera, and telescope), not your whole library. Classification compares each frame's metrics to the control against preset thresholds; the presets and per-metric weighting are configurable on the Analyze screen and their defaults live in Settings. The Apply step reuses the existing `.mrj` sidecar rejection mechanism — the same one the Viewer's manual Reject uses — so culling decisions flow straight into the workflow you already have and survive restarts.

---

## Upgrading from 1.0.3a

No configuration or data migration is required. Existing scans, schedules, and settings load normally. Auto-Sort defaults and the viewer stretch limits are new preferences stored via `QSettings`; they start at sensible defaults and can be changed in the Settings tab.
