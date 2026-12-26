# Stacking

Stacking combines many photos of one object into one clear picture. Faint detail comes through and the grain fades. Your originals are not changed.

**The short way:** open **Create ▸ Make a picture**, pick an object and press **Continue to combining**. Everything is already set up; just press **Combine the photos**.

![Make a picture](images/make-a-picture.webp)

When it is done, open the result and press [[Finish the picture|Image Viewer#finish-the-picture]].

The rest of this page explains the choices on the **Stacking** page.

![Stacking](images/stacking.webp)

---

## Which photos are used

- **All photos of this object**, from every folder. This is the usual choice.
- **Only the ones listed in All files**, to combine a night, a filter or anything else you have narrowed the list to.

Rejected photos are always left out, so [[check your photos|Auto-Sort]] first. The other photos are lined up on the one that is open in the photo viewer.

---

## Options

| Option | What it does |
|---|---|
| **Line the photos up on their stars** | Corrects for shifts and for the sky turning. Photos that do not match are left out, and the result says how many |
| **Average** | The plain average. Fastest |
| **Sigma-clipped average** | Removes satellite trails, planes and hot pixels. Needs 4 photos or more, and takes about twice as long |
| **Let the best photos count more** | Sharp, clear photos get more weight than hazy ones. Each is compared only with photos of the same part of the sky |
| **Output** | Full colour, quicker half-size colour, a single colour, or black and white |
| **Auto colour balance** | Removes the green cast of raw colour photos |
| **Apply calibration frames** | Uses your darks, flats and bias. A Seestar does this itself, so leave it off |

With **Advanced** on:

| Option | What it does |
|---|---|
| **Use** | Every photo, or only the best part of them. In a mosaic, every part of the sky keeps its share |
| **Drizzle** | 1.5× or 2×. A larger picture with finer detail. Helps most with 30 photos or more |
| **Drop size** | Smaller is sharper, but needs more photos |
| **Masters** | How calibration photos are combined: average without outliers, or median |

### Calibration frames

Meridian looks for matching calibration photos in `darks`, `flats` and `biases` folders near your photos, and in the rest of your library. Darks must have the same exposure and temperature, flats the same filter, and all must be the same size. You can also choose the folders yourself. The result says how many were used. Photos with different exposure times each get the darks that fit them.

**Flats need bias frames.** Without them the corners can come out too bright. If you have none, Meridian looks for darks as short as the flats, taken with the same camera and gain, and uses those. If there are none either, it tells you.

Meridian also says when darks are as bright as the photos, and when auto colour balance was skipped.

---

## Mosaics

If the photos cover more than one part of the sky, Meridian notices and asks:

- **One wide picture** joins all of them.
- **Only nearby photos** uses only those close to the open one.

![Mosaic options](images/stacking-mosaic.webp)

Every photo gets its own place on the sky, found from its stars. It does not matter whether you took four big steps or let a Seestar move in hundreds of small ones, and no internet or star catalogue is needed. Differences in sky brightness are evened out. A wide picture needs more memory.

Three Advanced options, all on to begin with:

- **Blend the seams between photos**
- **Even out the sky background**
- **Place photos that share no stars by where the telescope pointed**. This is less exact, and the result says how many photos it was used for.

---

## Comets

A comet moves between the stars, so it blurs when photos are lined up on the stars. Turn on **This is a comet**, press **Mark the comet…** and click its bright head in two photos. Meridian works out how it moved and keeps it sharp, while the stars become short lines. **Sigma-clipped average** fades those lines.

The photos need to know when they were taken. If a photo has no time in it, Meridian uses the time in its file name when that can be trusted. Otherwise it leaves the photo out and tells you.

Only the photos of one night are used, and a comet cannot be combined with a mosaic. This has not been tried with photos of a real comet yet.

---

## The result

The picture is saved as a FITS file in a `Stacked` folder next to `lights`. Its name says how it was made, for example `Stacked_M_31_120f_sigma_color.fit`. An earlier result is never replaced. If the photos are still on the telescope, the picture goes to **Pictures ▸ Meridian** on this computer.

---

## Working with Siril

[Siril](https://siril.org/) is a free program for astrophotos. If Meridian cannot find it, it asks once where it is. This works with Siril 1.4.2 on Linux, and still needs testing on Windows and macOS.

**Open in Siril** starts Siril with your photos already open. Siril gets copies, in `process/Siril_<name>` next to your photos. Delete them when you are done. A single photo is opened where it is.

**Combine with Siril instead** lets Siril do the work in the background, and puts the finished picture next to Meridian's own. Whole mosaics work too. They need Siril 1.4 or newer, a lot of free space, and an internet connection unless Siril's star catalogue is installed.

**If Siril closes unexpectedly:** the first time it runs, Siril sets itself up from the internet, and version 1.4.2 can crash when it is offline. Open it once by itself while you are online, then try again.
