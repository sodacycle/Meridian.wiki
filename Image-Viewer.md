# Image Viewer

**My Photos ▸ Photo viewer** shows one photo at a time. It opens FITS files (`.fit`, `.fits`) and JPEGs. Nothing you do here changes the photo itself.

![Photo viewer](images/photo-viewer.webp)

To open a photo, press **Look at the photos** on an object, or click a row in **All files**. If you have two screens, **Settings ▸ Open each photo in its own window** may help.

| To | Do this |
|---|---|
| See the next or previous photo | `→` / `←`, or **Next** and **Prev** |
| Zoom | **+**, **−**, **Fit** or **1:1** |
| Look around | Drag the photo |
| Go back to a photo | Click it in the strip at the bottom |

---

## Adjust the photo

**Auto** is on from the start. It measures each photo when it opens and picks a brightness that suits it: a dark sky, with the faint parts still visible. Turn it off to see every photo with the same settings. Meridian remembers your choice.

A single photo of a faint galaxy stays grainy and dim, whatever the settings. Combining many photos is what brings it out.

**Brightness**, **Contrast** and **Saturation** are always there. **Reset** undoes your adjustments and leaves **Auto** as you set it.

Seestar photos are shown the way the object looks in the sky, not mirrored.

With **Advanced** on you also get:

| Slider | What it does |
|---|---|
| **Stretch** | Brings out faint detail. Lower is stronger |
| **Clip** | How much of the very brightest light is cut off. Lower makes bright stars smaller |
| **Denoise** | Smooths the grain. Too much also softens the stars |
| **Gamma** | Brightens or darkens the middle tones |

Moving **Stretch** or **Clip** takes over from **Auto** for that photo. The range of these sliders can be changed in **Settings**.

---

## Finish the picture

A combined picture looks pale and hazy at first. **Finish the picture** does the usual last steps in one press:

1. **Sky glow** from lamps or the Moon is measured and removed. Nebulae and stars are left out of the measurement.
2. **Green tint** is taken out.
3. The picture is **brightened** until faint detail shows, without burning out bright stars.

**Trim the edges** cuts off the ragged border that combining leaves behind.

![2,952 photos combined, before and after](images/before-after.webp)

With **Advanced** on, each step has its own slider. **Undo the finish** goes back.

![Photo viewer with Advanced on](images/photo-viewer-advanced.webp)

### Save as a picture

**Save as a picture…** writes what you see, at full size, to a new file:

| Kind | Good for |
|---|---|
| **JPEG** | Sharing. Small files |
| **PNG** | Keeping every detail of what you see |
| **TIFF** | Photo editors. 16 bits per colour |

### Use it as the object's picture

With **Advanced** on, **Use as object's picture** shows this photo or combined picture for the object in **My Photos**. **Use automatic picture** lets Meridian choose again.

---

## Leave out bad photos

**Reject** marks a photo with a red X. Rejected photos are left out when you combine. **Unreject** takes the mark away.

**Move rejected** moves all marked photos into a `rejected` folder next to the originals, after asking.

The mark is a tiny file next to the photo, such as `my_photo.fit.mrj`, so it is still there next time. Marks on photos that are still on the telescope last only until you close Meridian, because nothing is written there.

[[Check photos|Auto-Sort]] and Flip through use the same marks. Both show every photo with the same settings on purpose, so clouds and haze stand out.

---

## Flip through

**Create ▸ Flip through** plays an object's photos one after another. Trails, clouds and blurry stars jump out when the picture changes.

![Flip through](images/flip-through.webp)

Play at three speeds, or step with **Previous** and **Next**. Zoom in 2× or 4× and drag to look around. **Reject this photo** marks it, and **Skip rejected photos** hides the ones already marked. On the keyboard, Space plays and pauses, `←` and `→` step, and `X` rejects a photo or keeps it again.

---

## Limits

Pictures with more than 512 MB of image data, and compressed FITS files, cannot be shown. Meridian says so instead.
