# Screenshots

A visual tour of Meridian. These are real screens from the running application — see [[Installation]] to build or download it, and [[Getting Started]] for a walkthrough.

---

## Dashboard

The main window after a scan: per-target integration totals, a catalog breakdown, the **Observed Sky Paths** chart, and the imaging calendar — all built from your FITS headers.

![Meridian dashboard](images/dashboard.png)

---

## Image Viewer

A dedicated, dark-themed viewer with an automatic **asinh stretch**, clip and denoise controls, zoom/pan, a thumbnail strip, and the frame-rejection workflow. Opens FITS and JPEG. See [[Image Viewer]].

![Image Viewer](images/image-viewer.png)

---

## Frame Culling (Auto-Sort)

The viewer's **Culling** tab flags subs measurably worse than a control image you choose (or that Meridian recommends), scoring star count, FWHM, eccentricity, flux and noise. See [[Auto-Sort]].

**Control** — analyze a control frame and read its baseline metrics:

![Culling — control image metrics](images/culling.png)

**Analyze** — pick which metrics to weigh and how strict the thresholds are (with mosaic-aware culling):

![Culling — analysis settings](images/culling-analyze.png)

**Review** — PASS / BORDERLINE / REJECT results with a rejection-reason breakdown, then per-frame Keep/Reject:

![Culling — results](images/culling-review.png)

Multi-pointing targets are **detected as mosaics**, so star-count and brightness are judged per panel:

![Culling — mosaic detected](images/culling-mosaic.png)

---

## Stacking

The **Stacking** tab integrates a target's frames — the whole target across folders, or just the Files list — with rotation-aware star registration, Average or sigma-clipped combination, colour/mono output, optional calibration, and **mosaic detection**.

![Stacking](images/stacking.png)

---

## Observation Planner

Tonight's visible objects ranked by altitude, with a per-object detail panel, the **Sky Arc** path, light-pollution (Bortle) estimate, and a recommended observing window. See [[Observation Planner]].

![Observation Planner](images/planner.png)

The **Detailed Sky View** is a full 360° interactive dome with a RA/Dec grid and live star positions:

![Detailed Sky View](images/sky-arc.png)

---

## Preferences & Help

App-wide **Preferences** (File ▸ Preferences…) — application behaviour, a default astrophotography folder with Seestar import, and the Image Viewer defaults:

![Preferences](images/preferences.png)

The built-in, searchable **Help** guide (Help ▸ Meridian Help…):

![Help guide](images/help.png)
