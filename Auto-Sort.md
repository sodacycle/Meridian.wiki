# Auto-Sort (Automatic Frame Culling)

> **Status: in development.** The star-detection analyzer described below is implemented and usable today. Batch comparison against a full set of frames, the PASS / BORDERLINE / REJECT decision engine, and the review workflow are **not yet implemented** — see [[Roadmap]] for what's planned next.

Auto-Sort identifies subs that are measurably worse than a "good" frame you choose, so you can spot clouds, tracking drift, focus loss, and transparency changes without eyeballing every sub yourself. The guiding principle is that **Meridian never decides for you** — it surfaces evidence, and any rejection is still applied through the same [[FITS Image Viewer|`.mrj` rejection mechanism]] you already control.

---

## Opening Auto-Sort

Click **Auto-Sort** in the controls panel, next to **Open Planner**. It opens in its own window so you can keep the main scan/table view open alongside it.

---

## Selecting a Control Image

Click **Choose Control Image…** and pick a `.fit` / `.fits` file that represents a good sub from your session — sharp stars, round shapes, normal background. Meridian analyzes it in the background (a spinner shows while it works) and displays its baseline metrics:

| Metric | What it measures |
|---|---|
| **Stars detected** | Count of star-like sources found above the background threshold |
| **Usable stars** | Subset of detected stars that are isolated and reliable enough to use for shape/flux statistics |
| **Median FWHM** | Median star width (full width at half maximum), in pixels — smaller is sharper |
| **Median star flux** | Median integrated brightness of usable stars, in ADU |
| **Median eccentricity** | Median star roundness (0 = perfectly round, closer to 1 = elongated) |
| **Background level / noise** | Sigma-clipped background median and noise, with star pixels excluded |

If fewer than 50 usable stars are found, an amber warning appears: *"Only N usable stars detected. This may not be a suitable control image."* This is advisory — choose a different frame or continue anyway once batch comparison is implemented.

---

## How Star Detection Works

No external astrometry library is used — detection runs entirely in C++, consistent with the rest of Meridian's "no Python, no external tools" design:

1. **Background estimation** — an iterative sigma-clipped median/MAD over a pixel sample, which pushes bright star pixels out of the statistic over a few passes (effectively masking stars without a separate masking step).
2. **Source extraction** — a flood-fill connected-component search for pixels above `background + 5σ`, with a minimum footprint (rejects single-pixel hot-pixel spikes) and a maximum footprint (rejects saturated blobs, galaxy cores, and other non-stellar structure). Blobs touching the frame edge are discarded, since they'd bias shape measurements.
3. **Shape and flux measurement** — each accepted star gets a flux-weighted centroid and second-moment ellipse fit, from which FWHM and eccentricity are derived.
4. **Isolation filter** — stars closer together than a minimum separation are excluded from the "usable" subset (but still counted toward the raw star count), so a blended double star doesn't skew the FWHM/eccentricity median.

Colour (Bayer/OSC) frames are analyzed on a cheap 2×2 superpixel-averaged luminance plane rather than full colour — adequate for star detection, not intended for display.

---

## What's Not Built Yet

The full workflow described in the original design spec is planned but not implemented:

- **Compatible-frame grouping** — matching frames to the control by target, filter, exposure, binning, gain, camera, and telescope before comparing them.
- **Batch analysis** — running the same analyzer across every compatible frame with progress reporting.
- **Decision engine** — PASS / BORDERLINE / REJECT classification against configurable thresholds (with sensitivity presets), plus an INSUFFICIENT DATA state for frames with too few usable stars.
- **Review UI** — a results summary, per-frame rejection reasons, and Keep/Reject overrides.
- **Apply step** — writing the final, user-approved rejection set via the existing `.mrj` sidecar mechanism, exactly as manual rejection in the [[FITS Image Viewer]] already does. Auto-Sort will not introduce a second rejection system.

See [[Roadmap]] for the phased plan.

---

## Related

- [[FITS Image Viewer]] — the manual rejection workflow Auto-Sort's Apply step will reuse
- [[Architecture]] — `FrameCullingService`, `StarFinder`, and `FitsPixelReader` implementation details
