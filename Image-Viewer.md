# Image Viewer

The Image Viewer opens directly inside Meridian — no external tool required. All pixel processing runs in C++ via `FitsImageProvider`.

It is a **tabbed workspace** with a left navigation rail:

| Tab | What it does |
|---|---|
| **Viewer** | Displays and processes the current image (the sections below). Opens here when you click a metadata-table row. |
| **Files** | A browsable list of the `.fit` files in your scan folders (`scanner.listFitsFiles`), with the current file highlighted and rejected files flagged. Click a file to open it in the Viewer. Opens here when you launch the workspace with the main-window **Image Viewer** button. |
| **Culling** | Frame culling — control-image analysis and the [[Auto-Sort]] workflow. |
| **Settings** | Auto-Sort defaults (which metrics, default sensitivity) and the Viewer's stretch / clip / denoise slider limits — persisted between sessions. |
| **Stacking** | Integrates the frames compatible with the open image into a single, deeper image — star-based alignment plus Average or sigma-clipped combination. See [[Image Viewer#Stacking|Stacking]] below. |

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

When you **Apply** a batch of rejections from the [[Auto-Sort|Culling tab]], the strip is cleared and rebuilt from the frame currently open in the Viewer, giving a clean slate alongside the culling cycle's own reset. It then grows again as you view more images.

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

## Stacking

The **Stacking** tab integrates many sub-exposures of the same target into one deeper, cleaner image, entirely in C++ (`StackingService`) — no external stacker required. It is a first, foundational implementation: a **register → combine → write** pipeline that later phases extend (rotation, drizzle, colour, calibration frames).

### What gets stacked

Stacking operates on the frames **compatible with the image you opened** — the same set the [[Auto-Sort|Culling]] tab uses, matched on target, filter, exposure, binning, gain, camera, and telescope. Any frame you have **rejected** (`.mrj`) is left out automatically, so you cull first and stack what remains. The reference frame — the one every other frame is aligned to — is the image currently open in the Viewer.

### Options

| Option | Effect |
|---|---|
| **Align frames (star-based)** | Matches star patterns between each frame and the reference and registers each by correcting for **shift and field rotation** — a RANSAC similarity fit refined to an affine, applied with **sub-pixel bilinear resampling**. This handles dithered sets and the field rotation of alt-az rigs (e.g. Seestar). Frames that don't match (a different target, or too few stars) are detected and left out rather than smeared in. Turn off only if the frames are already registered. |
| **Combine → Average** | Plain mean of every frame. Fastest; per-pixel outliers (hot pixels, satellite/plane trails) survive into the result. |
| **Combine → Sigma-clipped average** | Rejects per-pixel values beyond 3σ of the running mean before averaging, removing transient outliers. Slower, as each frame is read twice. |
| **Output → Mono / Colour / Red / Green / Blue** | What the stack produces. **Mono** is a single greyscale (luminance) image and works for any frame. **Colour (RGB)** produces a three-channel image via a **superpixel debayer** — each 2×2 Bayer cell becomes one RGB pixel (red site, averaged greens, blue site), so the result is half the sensor resolution. **Red / Green / Blue** stack one channel on its own and save it as a greyscale image. The colour and single-channel modes need **colour (OSC) frames** — the frame's Bayer pattern is read from its FITS header (e.g. Seestar writes `BAYERPAT`); mono-only frames can only produce a Mono stack. Alignment always runs on the luminance plane, so every channel is registered identically. Raw OSC colour is **green-heavy** until you white-balance it in post. |

### Result

The integrated image is written as a 32-bit float **FITS** file into a `stacked/` subfolder beside the reference frame (named `Stacked_<target>_<N>f_<method>_<output>.fit` — e.g. `…_avg_color.fit` or `…_sigma_mono.fit` — carrying a `STACKCNT` header; colour output is a 3-plane RGB cube, which the Viewer renders in colour). Because it lives in `stacked/` — a folder the scanner skips — it is not re-ingested as a light frame. A progress bar reports the alignment and combination phases, **Cancel** stops the run, and **Open Result in Viewer** loads the finished stack straight into the Viewer tab.

> Registration is rotation-aware (an affine fit with sub-pixel resampling), and colour integration uses a superpixel debayer (half resolution). Full-resolution demosaic, automatic colour balance, calibration frames, and drizzle are on the [[Roadmap]].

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
