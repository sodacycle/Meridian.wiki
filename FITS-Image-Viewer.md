# FITS Image Viewer

The FITS Image Viewer opens directly inside Meridian — no external tool required. Click any row in the metadata table to view that file. All pixel processing runs in C++ via `FitsImageProvider`.

---

## Opening and Navigating Images

| Action | How |
|---|---|
| Open an image | Click any file row in the metadata table |
| Next image | `→` arrow key |
| Previous image | `←` arrow key |
| Close viewer | Press `Escape` or click the close button |

The file counter in the title bar shows your current position in the scan (e.g. **15 / 247**).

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
| Zoom in/out | Scroll wheel |
| Fit to window | Double-click or fit button |
| 1:1 pixel view | 1:1 button |
| Pan | Click and drag |

---

## Image Rejection Workflow

Meridian includes a lightweight quality-control workflow for culling bad subs before stacking.

### Marking Images

- Click **Reject** to mark the current image. A red X overlay appears on the image and the rejection counter increments.
- Click **Unreject** to remove the mark from the current image.

Rejected images are tracked in memory during the session and optionally persisted to disk.

### Finalising

Click **Finalize Rejected** to batch-move all marked images into a `Rejected/` subfolder next to the originals. This is non-destructive to FITS data — files are moved, not modified.

A confirmation prompt is shown before any files are moved.

---

## File Operations

| Operation | How |
|---|---|
| Delete current file | Click the delete button; a confirmation prompt is shown |
| View full path | Hover over the filename in the title bar |

---

## Safety Limits

- Files larger than **512 MB** are not loaded to prevent excessive memory use on large mosaics
- Compressed FITS and files with missing pixel data are handled gracefully with an error message
- No pixel data is ever written back to disk by the viewer
