# Auto-Sort (Frame Culling)

> **Status: functional.** The whole **Control → Analyze → Review → Apply** pipeline works today: analyze or recommend a control image, batch-analyze the compatible frames with a chosen sensitivity, classify them PASS / BORDERLINE / REJECT, review and override individual frames, and apply the result to `.mrj` sidecars. It's a young feature — see [[Roadmap]] for possible refinements.

Auto-Sort (the **Culling** tab of the [[Image Viewer]]) identifies subs that are measurably worse than a "good" frame you choose, so you can spot clouds, tracking drift, focus loss, and transparency changes without eyeballing every sub yourself. The guiding principle is that **Meridian never decides for you** — it surfaces evidence, and any rejection is still applied through the same [[Image Viewer|`.mrj` rejection mechanism]] you already control.

![Culling — control image analysis](images/culling.png)

The **Analyze** step chooses which metrics to weigh and how strict the thresholds are (with mosaic-aware culling for multi-panel targets):

![Culling — analysis settings](images/culling-analyze.png)

The **Review** step summarises the results — PASS / BORDERLINE / REJECT with a rejection-reason breakdown — before anything is written:

![Culling — results](images/culling-review.png)

---

## Opening Culling

Culling lives inside the Image Viewer, not in a separate window:

1. Open the Image Viewer — click **Image Viewer** on the main window (it opens on the **Files** tab), or click any row in the metadata table (it opens on the **Viewer** tab).
2. Select **Culling** in the left navigation rail. (From an open image you can also press the **Auto-Sort** button in the Viewer's side panel.)

The workspace runs a four-step stepper across the top — **Control → Analyze → Review → Apply** — and you can click any step to move between screens.

---

## Step 1 — Select a Control Image

The control image sets the quality baseline every other frame is compared against. You have two ways to choose one:

- **Choose Control Image…** — pick a `.fit` / `.fits` file yourself: a good sub with sharp, round stars and a normal background.
- **Recommend for Me** — let Meridian pick. It scores the frames **compatible with the image you opened** and selects the best one (see below).

Either way Meridian analyzes the frame in the background (a spinner shows while it works) and displays its baseline metrics:

| Metric | What it measures |
|---|---|
| **Stars detected** | Count of star-like sources found above the background threshold |
| **Usable stars** | Subset of detected stars that are isolated and reliable enough to use for shape/flux statistics |
| **Median FWHM** | Median star width (full width at half maximum), in pixels — smaller is sharper |
| **Median star flux** | Median integrated brightness of usable stars, in ADU |
| **Median eccentricity** | Median star roundness (0 = perfectly round, closer to 1 = elongated) |
| **Background level / noise** | Sigma-clipped background median and noise, with star pixels excluded |

If fewer than 50 usable stars are found, an amber warning appears — advisory only. A green badge confirms a good control image, and once one is set you can **Choose Another…**, **Recommend for Me** again, or continue to the next step.

---

## Recommending a Control Image

If you're not sure which frame to use, **Recommend for Me** does it for you. Rather than scanning your whole library, it only considers frames that **match the image you opened** — same **target, filter, exposure, binning, gain, camera, and telescope** (drawn from the scanned metadata; if the opened file has no metadata it falls back to the other frames in the same folder). The count of matching frames is shown next to the button.

Meridian runs the same star analysis over every candidate **in parallel, off the UI thread**, with a live progress readout, then scores each frame:

```
score = usableStars × log(1 + flux / noise) / (FWHM × (1 + eccentricity))
```

so it favours frames that are star-rich, sharp, round, and have good signal-to-noise. The highest-scoring frame becomes the control image, flagged **"Recommended Control."** Frames with no usable stars or unreadable data are skipped.

> Because it analyzes each candidate's pixels, recommending over a large matching set is thorough but can take a little time; the run is parallelised across cores and reports progress as it goes.

---

## How Star Detection Works

No external astrometry library is used — detection runs entirely in C++, consistent with the rest of Meridian's "no Python, no external tools" design:

1. **Background estimation** — an iterative sigma-clipped median/MAD over a pixel sample, which pushes bright star pixels out of the statistic over a few passes (effectively masking stars without a separate masking step).
2. **Source extraction** — a flood-fill connected-component search for pixels above `background + 5σ`, with a minimum footprint (rejects single-pixel hot-pixel spikes) and a maximum footprint (rejects saturated blobs, galaxy cores, and other non-stellar structure). Blobs touching the frame edge are discarded, since they'd bias shape measurements.
3. **Shape and flux measurement** — each accepted star gets a flux-weighted centroid and second-moment ellipse fit, from which FWHM and eccentricity are derived.
4. **Isolation filter** — stars closer together than a minimum separation are excluded from the "usable" subset (but still counted toward the raw star count), so a blended double star doesn't skew the FWHM/eccentricity median.

Colour (Bayer/OSC) frames are analyzed on a cheap 2×2 superpixel-averaged luminance plane rather than full colour — adequate for star detection, not intended for display.

---

## Step 2 — Analyze

Choose which metrics to weigh (Star Count, Star Brightness, FWHM, Eccentricity, Background Noise) and a **sensitivity preset**:

- **Conservative** — rejects only clearly bad frames (fewest rejections).
- **Balanced** — a good mix of sensitivity and false positives.
- **Aggressive** — rejects anything measurably below the control (most rejections).
- **Custom** — set your own per-metric limits. The thresholds panel becomes editable, with two values per metric: how many percent worse than the control a frame may be before it's **borderline** (OK ≤) and before it's **rejected** (Reject >). Your custom limits are saved between sessions.

The preset drives the thresholds table shown on the screen. *Analyze Frames* then runs the star analyzer across every compatible frame in parallel (off the UI thread, with progress) and classifies each one relative to the control image:

- **PASS** — within the preferred limits on every enabled metric.
- **BORDERLINE** — outside the preferred limits but not the rejection limits.
- **REJECT** — outside the rejection limits on at least one enabled metric.
- **INSUFFICIENT DATA** — too few usable stars to judge.

Only the metrics you leave enabled are used for both the classification and the review readout.

### Mosaics

If you image a target as a **mosaic**, the panels point at different patches of sky, so they legitimately contain different numbers of stars at different brightnesses. Comparing every panel against a single control would wrongly flag frames from the sparser panels.

Meridian detects this automatically. It reads the **RA/DEC written into each frame's FITS header** (already captured during the scan — nothing to rename) and clusters the matching frames by pointing. When two or more distinct pointings are found, a **Mosaic Detected** dialog offers to enable **mosaic-aware culling**, and a *Mosaic-aware (N panels)* checkbox appears on the Analyze screen. Your choice is remembered per target.

With mosaic-aware culling on:

- **Star Count** and **Star Brightness** are judged against **each panel's own frames** (the panel's median), so a sparse panel is measured against itself rather than a star-rich control — clouds and transparency drops are still caught, per panel.
- **FWHM**, **Eccentricity**, and **Background Noise** stay compared to your single control image, because focus, tracking, and sky quality don't depend on where the telescope is pointed.

Targets captured at a single pointing (with normal dithering) collapse to one panel and are treated exactly as before. Gear that doesn't record RA/DEC simply falls back to the standard single-field comparison and the mosaic prompt never appears.

## Step 3 — Review

The **Results** screen tallies Pass / Borderline / Reject (green / amber / red) with percentages, notes any Insufficient-data frames, and breaks down the rejection reasons. From there, **Review Rejected** or **Review Borderline** steps through those frames one at a time, showing each frame's image (rendered with your current Viewer stretch/denoise settings) and its per-metric deviation from the control, with **Keep / Reject** controls. Your overrides are tracked and update the running rejection count.

## Step 4 — Apply

The **Apply** screen shows how many frames are marked for rejection — the automatic rejects, minus any you kept, plus any you rejected by hand. Applying writes that set to `.mrj` sidecars through the same mechanism manual rejection in the [[Image Viewer]] uses, so the frames immediately show as rejected in the **Viewer** and **Files** tabs and stay rejected on the next scan. You can then move them aside with **Finalize** in the Viewer whenever you like. Auto-Sort does not introduce a second rejection system, and nothing is written without this confirmation.

After the rejections are written, Apply briefly confirms with **✓ Rejections Applied** and then resets the culling cycle back to **Control**, clearing the previous batch analysis, review state, and per-frame overrides so you can start a fresh pass. The [[Image Viewer]]'s thumbnail strip is also rebuilt at the same time (see [[Image Viewer#thumbnail-strip]]).

**Keep** in review works both ways: keeping a frame that Meridian rejected clears its `.mrj` mark on the next Apply (an "unreject"). If you change any Keep/Reject decision after applying, the Apply button re-enables so you can write the updated set.

---

## Related

- [[Image Viewer]] — the tabbed workspace Culling lives in, and the manual rejection workflow the Apply step will reuse
- [[Architecture]] — `FrameCullingService`, `StarFinder`, and `FitsPixelReader` implementation details
