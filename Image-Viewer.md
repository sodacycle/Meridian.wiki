# Image Viewer

The Image Viewer opens directly inside Meridian — no external tool required. All pixel processing runs in C++ via `FitsImageProvider`.

![Image Viewer](images/image-viewer.png)

It is a **tabbed workspace** with a left navigation rail:

| Tab | What it does |
|---|---|
| **Viewer** | Displays and processes the current image (the sections below). Opens here when you click a metadata-table row. |
| **Files** | The files in the **File-Level Details** list — i.e. the metadata table's current view (`metadataModel.viewPaths()`), so it follows whatever filter you've applied (a target, a catalog, a night). It spans directories, with the current file highlighted and rejected files flagged. Click a file to open it in the Viewer. The list is left untouched while a cull or stack is running, then catches up when the operation finishes. |
| **Culling** | Frame culling — control-image analysis and the [[Auto-Sort]] workflow. |
| **Settings** | Auto-Sort defaults (which metrics, default sensitivity) and the Viewer's stretch / clip / denoise slider limits — persisted between sessions. |
| **Stacking** | Integrates many frames of a target into a single, deeper image — a chosen source (the whole target across all folders, or the Files-tab list), minus culled frames, with star-based alignment plus Average or sigma-clipped combination, and mosaic assembly when the frames span several pointings. See [[Image Viewer#Stacking|Stacking]] below. |

Supported file types:

| Type | Extensions | Notes |
|---|---|---|
| FITS | `.fit`, `.fits` | Full stretch, denoise, tone adjustments, and rejection workflow |
| JPEG | `.jpg`, `.jpeg` | Displayed as-is; processing and rejection controls are hidden |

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

### Tone Adjustments

Four further sliders fine-tune the look of the stretched image. They act on the display output, *after* the stretch and denoise, and are never written back to the file:

- **Brightness** (−1.00 … +1.00, default 0) — shifts every tone lighter or darker.
- **Contrast** (0.20× … 2.50×, default 1.00×) — expands or compresses tones around mid-grey.
- **Gamma** (0.20 … 3.00, default 1.00) — brightens or darkens the mid-tones while leaving the black and white points fixed.
- **Saturation** (0.00× … 2.00×, default 1.00×) — colour intensity for colour (OSC/RGB) images; 0 renders greyscale. It has no effect on mono frames.

### Reset

The **Reset** button restores all processing parameters to defaults (`a=0.10`, clip=99.0%, denoise=off, brightness=0, contrast=1.00×, gamma=1.00, saturation=1.00×).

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

The strip is hidden until the first image is opened and never appears empty. It holds the images you've viewed **within the current folder**: when you open a frame from a different directory, the strip starts fresh for that folder, so it never mixes images from unrelated sets.

When you **Apply** a batch of rejections from the [[Auto-Sort|Culling tab]], the strip is cleared and rebuilt from the frame currently open in the Viewer, giving a clean slate alongside the culling cycle's own reset. It then grows again as you view more images.

On **Resume** or **Start Fresh** (the launch prompt), the viewer is reset to a clean slate — no image loaded and an empty strip — so a reloaded session never shows the previous session's open frames.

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

The **Stacking** tab integrates many sub-exposures of the same target into one deeper, cleaner image, entirely in C++ (`StackingService`) — no external stacker required. It is a first, foundational implementation: a **register → combine → write** pipeline that later phases extend (rotation, colour, calibration frames, mosaics, drizzle).

![Stacking tab](images/stacking.png)

### What gets stacked

A **Source** switch chooses which frames go into the stack:

- **Entire target** *(default)* — every scanned frame whose target matches the open image, **across all folders** (`metadataModel.pathsForTarget`). Because an object's subs often land in several directories, this is the way to stack all of them at once, regardless of any filter on the metadata table.
- **Files shown** — exactly the **Files** tab list (the File-Level Details view). Filter the metadata table to a target, a night, or a catalog and the stack follows that selection.

Either way, any frame you have **culled / rejected** (`.mrj`) — whether from the Culling tab or a manual reject — is left out automatically, so you cull first and stack what remains. The reference frame — the one every other frame is aligned to — is the image currently open in the Viewer.

### Options

| Option | Effect |
|---|---|
| **Align frames (star-based)** | Matches star patterns between each frame and the reference and registers each by correcting for **shift and field rotation** — a RANSAC similarity fit refined to an affine, applied with **sub-pixel bilinear resampling**. This handles dithered sets and the field rotation of alt-az rigs (e.g. Seestar). Frames that don't match (a different target, or too few stars) are detected and left out rather than smeared in. Turn off only if the frames are already registered. |
| **Combine → Average** | Plain mean of every frame. Fastest; per-pixel outliers (hot pixels, satellite/plane trails) survive into the result. |
| **Combine → Sigma-clipped average** | Rejects per-pixel values beyond 3σ of the running mean before averaging, removing transient outliers. Slower, as each frame is read twice. |
| **Output** | What the stack produces: **Mono** (greyscale luminance, works for any frame); **Colour — full resolution** (three-channel RGB via a full-resolution **bilinear demosaic**); **Colour — superpixel** (RGB at half resolution — each 2×2 Bayer cell becomes one RGB pixel; faster and lower memory); or **Red / Green / Blue** (one channel on its own, saved as greyscale). The colour and single-channel modes need **colour (OSC) frames** — the Bayer pattern is read from the FITS header (e.g. Seestar's `BAYERPAT`); mono-only frames can only produce a Mono stack. Alignment always runs on the luminance plane, so every channel registers identically. |
| **Auto colour balance** | *(colour outputs only, on by default)* Neutralises the colour cast of raw OSC data — which is often green-heavy from the sensor's two green sites — by equalising the per-channel background medians (grey-world). Turn it off to keep the raw, unbalanced channels for your own balancing in post. |

### Calibration frames

Seestar telescopes calibrate their subs internally, so Seestar users can ignore this. For a **DSLR or dedicated-camera rig**, tick **Apply calibration frames (darks / flats / bias)**, then choose how the frames are found:

- **Auto-match near lights** *(default)* — press **Find matching calibration** and Meridian looks in `darks` / `flats` / `bias` folders sitting **beside the lights** (sibling folders, and one level up — the usual `…/target/lights`, `…/target/darks`, … layout). It keeps **darks** whose **exposure** (and temperature, when both report it) matches the lights, and **flats / bias** that match the lights' frame **size**. The per-set counts are shown; if nothing matches, it says so.
- **Choose folders** — pick each set's folder yourself with its **Choose…** button (the frame count is shown once selected). Use this when your calibration frames live elsewhere.

Either way, the masters are built and applied the same:

| Set | What it does |
|---|---|
| **Darks** | A master dark (a **sigma-clipped mean** of the frames) is **subtracted** from every light, removing thermal signal and the bias pedestal. |
| **Flats** | A master flat is built, **bias-corrected** (if you also provide bias), **normalised** to mean 1 per channel, and **divided** into every light to correct vignetting and dust shadows. |
| **Bias** | A master bias is used to correct the flats, and — if you provide no darks — is subtracted from the lights instead. |

Calibration is applied to each light (and to the reference) **before** registration and combining, so alignment runs on calibrated data. Masters are built to match the lights' geometry and output mode; any calibration frame whose dimensions **don't match the lights is skipped** — and if some are skipped, the result panel says so (e.g. *"Some calibration frames didn't match the lights' size and were skipped (darks 0/4 used)"*), so you're never left wondering whether your darks were applied. When calibration is applied the output filename gains a `_cal` tag. *(Masters use a sigma-clipped mean; a true median option, library-wide matching from the Calibration Summary, and flat matching by filter/gear are on the [[Roadmap]].)*

### Mosaics

If the frames you're about to stack cover **more than one pointing** — a mosaic — Meridian notices. It clusters the frames by their **RA/DEC** (the same pointing clustering the [[Auto-Sort|Culling tab]] uses, at 0.2°) and, when 2+ panels are populated, shows a **Mosaic detected** banner (and, the first time, a dialog) with two choices, remembered per target:

- **Stack as mosaic (combine all panels)** — assemble every panel into one wide image.
- **Focus on one panel (the open frame's)** — stack only the frames that share the open frame's pointing, ignoring the rest. This is also what you get on a mosaic target if you never make a choice.

When you stack as a mosaic, each panel is first aligned internally (the usual star registration), then **tied to the open frame's panel through the stars the panels share in their overlaps** — so a panel is positioned by real image data, not by a pointing-to-pixel guess, and field rotation between panels is handled. Before compositing, the panels are **background-matched** — each panel's per-channel sky level is measured and lifted to the common level — so panels shot at different times or altitudes don't leave visible brightness steps where they meet. The panels are then composited onto one enlarged canvas and the overlaps are blended by the same per-pixel averaging (and sigma-clipping) as a normal stack. A panel that overlaps **none** of the others shares no stars and is left out, with the result panel reporting it (e.g. *"1 of 4 mosaic panels shared no stars with the others and were left out"*). Mosaic output needs **Align frames** on, and its filename gains a `_mosaic` tag. Memory grows with the mosaic's total area, so a large multi-panel mosaic is heavier than a single-panel stack.

*(Seam feathering across the overlap and full gradient removal between panels, and placement from WCS for panels that don't overlap, are on the [[Roadmap]].)*

### Result

The integrated image is written as a 32-bit float **FITS** file into a `stacked/` subfolder beside the reference frame (named `Stacked_<target>_<N>f_<method>_<output>.fit` — e.g. `…_avg_color.fit` or `…_sigma_mono.fit`, gaining `_cal` when calibrated and `_mosaic` when assembled from panels — carrying a `STACKCNT` header; colour output is a 3-plane RGB cube, which the Viewer renders in colour). Because it lives in `stacked/` — a folder the scanner skips — it is not re-ingested as a light frame. A progress bar reports the alignment and combination phases, **Cancel** stops the run, and **Open Result in Viewer** loads the finished stack straight into the Viewer tab. When it displays, the Viewer's auto-stretch **ignores the no-data (black) border** a mosaic leaves around its panels, so the black point is set from the real sky rather than the padding — the background stays dark and the faint signal is visible instead of washed out to grey.

> Registration is rotation-aware (an affine fit with sub-pixel resampling); colour integration offers a full-resolution bilinear demosaic (or a faster half-res superpixel) with optional grey-world auto colour balance; optional calibration frames (darks/flats/bias) are supported; and multi-pointing sets are detected and can be assembled as a mosaic. Seam feathering between panels, a true median master, and drizzle are on the [[Roadmap]].

---

## Settings tab

The **Settings** tab collects the workspace's preferences, persisted between sessions. The same panel also appears in the app-wide **Preferences** window (**File → Preferences…**, Ctrl+,) under an *Image Viewer* heading, so these values can be changed with or without a viewer open — both places edit the one shared `AppSettings` store and update live:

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
