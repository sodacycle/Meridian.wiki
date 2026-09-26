# FITS Image Viewer

The FITS Image Viewer opens directly inside Meridian — no external tool required. All pixel processing runs in C++ via `FitsImageProvider`.

It is a **tabbed workspace** with a left navigation rail:

| Tab | What it does |
|---|---|
| **Viewer** | Displays and processes the current image (the sections below). Opens here when you click a metadata-table row. |
| **Files** | A browsable list of the `.fit` files in your scan folders (`scanner.listFitsFiles`), with the current file highlighted and rejected files flagged. Click a file to open it in the Viewer. Opens here when you launch the workspace with the main-window **Image Viewer** button. |
| **Culling** | Frame culling — control-image analysis and the [[Auto-Sort]] workflow. |
| **Settings** | Auto-Sort defaults (which metrics, default sensitivity) and the Viewer's stretch / clip / denoise slider limits — persisted between sessions. |
| **Stacking** | Placeholder reserved for a later phase. |

Supported file types:

| Type | Extensions | Notes |
|---|---|---|
| FITS | `.fit`, `.fits` | Full stretch, denoise, and rejection workflow |
| JPEG | `.jpg`, `.jpeg` | Displayed as-is; stretch/denoise/reject controls are hidden |

---

## Opening and Navigating Images

| Action | How |
|---|---|
| Open an image | Click any file row in the metadata table |
| Next image | `→` arrow key or **Next** button |
| Previous image | `←` arrow key or **Prev** button |
| Jump to any viewed image | Click its thumbnail in the strip at the bottom |
| Close viewer | Click the **Close** button |

The file counter in the toolbar shows your current position in the scan (e.g. **15 / 247**).

---

## Image Display Controls

All controls apply in real time and persist across image navigation (your stretch settings follow you as you step through images).

### Asinh Stretch

The **stretch parameter `a`** controls the asinh tone-mapping applied to the raw pixel data:

- Lower values (e.g. `0.01`) give a more aggressive stretch, revealing faint nebulosity
- Higher values (e.g. `0.5`) are gentler, better for bright targets and star fields
- Default: `0.10`

### Clip Level

The **clip level** (90–99.9%) is a percentile-based upper bound applied before stretching. It controls how aggressively bright outliers (hot pixels, saturated stars) are clamped:

- Lower values clip more aggressively — stars appear smaller and less blown-out
- Higher values preserve more of the bright end
- Default: `99.0%`

### Denoising

An optional **box blur** (radius 0–5 pixels) smooths noise without degrading star shape at moderate settings. Radius 0 disables denoising entirely.

Default: off (radius 0)

### Reset

The **Reset** button restores all processing parameters to defaults (`a=0.10`, clip=99.0%, denoise=off).

---

## Zoom and Pan

| Action | How |
|---|---|
| Zoom in/out | **+** / **−** buttons |
| Fit to window | **Fit** button |
| 1:1 pixel view | **1:1** button |
| Pan | Click and drag inside the image area |

---

## Thumbnail Strip

A scrollable strip appears along the bottom of the image area once you open at least one image. It shows every image you have viewed in the current session, in the order you viewed them.

- **Current image** — highlighted with a blue border
- **Rejected images** — show a small red dot in the top-right corner
- **Click** any thumbnail to jump directly to that image
- **Hover** a thumbnail to see the full filename in a tooltip
- Thumbnails load asynchronously in the background and are cached for the session

The strip is hidden until the first image is opened and never appears empty.

---

## Image Rejection Workflow

Meridian includes a lightweight quality-control workflow for culling bad subs before stacking. This is also the mechanism the [[Auto-Sort|Culling tab]] will write to once its batch analysis and review workflow are built — Auto-Sort is designed to surface *candidates* for rejection, not to introduce a second rejection system.

### Marking Images

- Click **Reject** to mark the current image. A red X overlay appears on the image, the rejection counter increments, and a `.mrj` sidecar file is written next to the FITS file on disk.
- Click **Unreject** to remove the mark. The red X disappears and the sidecar file is deleted.

Rejection state is persisted immediately — if you close and reopen Meridian and rescan the same folder, previously rejected images are automatically pre-marked in the viewer.

The thumbnail strip reflects each image's rejection status with a red dot overlay.

### Finalising

Click **Finalize (n)** to batch-move all marked images into a `rejected/` subfolder next to the originals. This is non-destructive to FITS data — files are moved, not modified. Their sidecar files are cleaned up automatically.

A confirmation prompt is shown before any files are moved.

### Rejection Persistence (`.mrj` Files)

When you mark an image as rejected, Meridian writes a small sidecar file alongside the FITS file:

```
my_image.fits       ← the FITS file
my_image.fits.mrj   ← rejection sidecar ({"rejected":true})
```

On the next scan, any FITS file with a `.mrj` sibling is automatically shown as rejected in the viewer. This allows culling sessions to be paused and resumed across multiple days without losing your work.

Sidecar files are removed when you **Unreject** an image or when **Finalize** moves the FITS file to the rejected folder.

---

## Settings tab

The **Settings** tab collects the workspace's preferences, saved with `QtCore.Settings` so they persist between sessions:

- **Auto-Sort defaults** — which metrics are weighed (Star Count, Star Brightness, FWHM, Star Eccentricity, Background Noise) and the default sensitivity preset (Conservative / Balanced / Aggressive). These are the values the [[Auto-Sort|Culling]] tab's Analyze step starts from; changing them here or on the Analyze screen is the same setting.
- **Image stretch limits** — the ranges of the Viewer's **Stretch (a)**, **Clip (%)**, and **Denoise** sliders (minimums, maximums, and the maximum denoise radius). Widen or narrow them to suit your data; the current value is clamped into any new range. A **Reset to defaults** button restores the original ranges and Auto-Sort defaults.

---

## File Operations

| Operation | How |
|---|---|
| Delete current file | Click **Delete File**; a confirmation prompt is shown |
| View full path | Shown in the footer; hover for a tooltip with the complete path |

---

## Safety Limits

- Files larger than **512 MB** are not loaded to prevent excessive memory use on large mosaics
- Compressed FITS and files with missing pixel data are handled gracefully with an error message
- No pixel data is ever written back to disk by the viewer
