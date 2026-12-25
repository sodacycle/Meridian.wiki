# Auto-Sort: Check Photos

**Create ▸ Check photos** (with **Advanced** on) finds the photos that are clearly worse than a good one: clouds, drift, lost focus or haze. Meridian shows you the evidence, and nothing is marked until you say so.

There are four steps. Click a step at the top to go back to it.

---

## 1. Control

Pick one good photo to compare the others with. **Recommend for Me** finds one, or choose your own. With more than 300 matching photos it looks at 300 of them, spread evenly over all.

Measuring can take a while with many photos. **Stop** ends it at any time, and what was measured is remembered, so starting again carries on from there.

![Choosing a control photo](images/check-control.webp)

| Number | Meaning |
|---|---|
| **Stars / Usable stars** | How many stars were found, and how many are clear enough to measure |
| **Median FWHM** | How wide the stars are, in pixels. Smaller is sharper |
| **Median star flux** | How bright the stars are |
| **Eccentricity** | How round the stars are. 0 is perfectly round |
| **Background noise** | How grainy the sky is |

Only photos taken in the same way are compared: same object, filter, exposure, binning, gain, camera and telescope. Meridian warns you if the control photo has fewer than 50 usable stars.

## 2. Analyze

Choose what to compare, and how strict to be.

![Analysis settings](images/check-analyze.webp)

| Sensitivity | |
|---|---|
| **Conservative** | Rejects only photos that are clearly bad |
| **Balanced** | A good start for most nights |
| **Aggressive** | Rejects anything noticeably worse than the control |
| **Custom** | Your own limits, which are remembered |

## 3. Review

Every photo is now one of these:

- **Pass**: as good as the control, or close to it
- **Borderline**: a little worse
- **Reject**: too far off in at least one way

Photos with too few stars to judge, and files that could not be read, are listed separately. **Reject these photos too** marks them as well. Look through the rejected or borderline ones and choose **Keep** or **Reject** for each.

![Results](images/check-photos.webp)

## 4. Apply

Meridian marks the photos you agreed to reject. The files stay where they are, and the marks are the same as those in the [[photo viewer|Image Viewer#leave-out-bad-photos]]. If you change your mind, choose **Keep** and apply again.

---

## Mosaics

The parts of a mosaic have different numbers of stars, so comparing them all with one photo would be unfair. When Meridian notices a mosaic, it does this by itself:

- **Star count, brightness and noise** are compared with what is usual for photos of the same part of the sky.
- **Sharpness and roundness** are compared with the control.
- **No holes**: a weak photo is kept as borderline when too little would be left of its part of the sky without it. The results say how many.

![Analysis settings for a mosaic](images/check-mosaic.webp)

To compare every photo with the control instead, turn off **This is a mosaic** under *Analyze*. Good photos of parts with few stars are then rejected.

---

## How it measures

1. The brightness and noise of the empty sky are measured with the stars left out.
2. Groups of pixels well above the noise (5σ) count as stars. Single hot pixels and large blobs do not.
3. The centre, width and roundness of each star are measured. Stars that touch each other are not used for this.

Stars with an eccentricity below 0.35 look round to the eye, so they always count as good.

**Recommend for Me** measures every matching photo and picks the highest score, which favours many sharp, round, clear stars:

```
usable stars × log(1 + flux / noise) / (FWHM × (1 + eccentricity))
```

In a mosaic, stars and noise count relative to the photos of the same part of the sky, so the part with the most stars is not always the winner.
