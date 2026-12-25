# Release Notes: 1.1.0

Meridian has been reworked, and its whole interface redesigned, so that anyone can use it. Earlier versions were built for people who already knew astrophotography, with tools spread over several windows. Now there is one window with a clear menu and plain words. It starts with what matters most, copying and sorting your photos in one step, and it speaks eight languages.

Every tool from before is still there, behind one **Advanced** switch. This page lists what has changed since **1.0.4a**.

![Copy and sort](images/copy-and-sort.webp)

## Download

| Download | Your Linux system | Your processor |
|---|---|---|
| [Meridian-x86_64.AppImage](https://github.com/sodacycle/Meridian/releases/download/1.1.0/Meridian-x86_64.AppImage) | **Almost any**, old or new: Ubuntu 20.04, Debian 10, Linux Mint 20, Fedora 29, SteamOS 3.9, and everything newer | Any 64-bit Intel or AMD, old or new |
| [Meridian-CachyOS-x86_64.AppImage](https://github.com/sodacycle/Meridian/releases/download/1.1.0/Meridian-CachyOS-x86_64.AppImage) | **CachyOS.** Should also work on Arch Linux, EndeavourOS, Garuda, Manjaro, openSUSE Tumbleweed, Fedora 45 and Ubuntu 26.10, all fully updated | From about 2013 or newer |

Not sure? Take the first one. It runs on new computers just as well.

[[How to start it, and which file fits your system|Installation]]

---

## New

### Getting your photos ready

- **Copy and sort** takes the photos from a Seestar, or from a folder, and sorts each object into the folders Siril looks for. JPEGs go to a folder of their own, or are left out. [[More|Getting Started#copy-and-sort-your-photos]]
- **Sort while copying** and **Copy by itself** are options in **Settings**, both off to begin with.
- **Exact copies** are set aside, and Meridian asks once what to do with them.

### One simple window

- **One menu** with **Get Ready**, **My Photos**, **Create**, **Tonight** and **Tools** replaces the separate windows.
- **One Advanced switch** adds the in-depth pages and options everywhere.
- **A welcome** asks what you have and opens the best place to start. The privacy page is shorter, and the help is rewritten in plain words.
- **Short tips** introduce each section the first time you open it, one section at a time. One click turns them off. [[More|Getting Started#tips-along-the-way]]
- **Eight languages**: English, Spanish, French, German, Brazilian Portuguese, Italian, Japanese and Simplified Chinese.

### Making pictures

- **Make a picture** goes from an object straight to combining its photos.
- **Flip through** plays your photos one after another, so bad ones jump out.
- **Finish the picture** removes sky glow and green tint and brightens the picture in one press. **Save as a picture** writes JPEG, PNG or TIFF.
- **Mosaics are rebuilt.** Every photo gets its own place on the sky, so mosaics made of many small steps come out as one wide picture, with blended seams and an even sky.
- **Checking a mosaic** compares each photo with others of the same part of the sky, and never leaves a hole in it. [[More|Auto-Sort#mosaics]]
- **The best photos count more**, and the weakest can be left out.
- **Drizzle**, **median masters** and **comets** are new. Calibration photos are found anywhere in your library.
- **Siril**: open your photos in it, or let it combine them, whole mosaics included. [[More|Stacking#working-with-siril]]

### Planning

- **Best picks** shows up to 12 of the best objects as cards, month by month, or night by night with **Advanced** on. The cards show your own finished pictures, or pictures from Wikipedia with credit. [[More|Observation Planner#best-picks]]
- **Planets and comets** is a new page with the Moon, the planets and the brighter comets that are up.
- **All objects** lists what you can see between dusk and dawn.
- **It works anywhere in the world**, with a choice of time zone. Where the Sun does not set, Meridian says so.
- **Plan ahead**: set the start and end of each object to the exact minute, never in daylight, or drag them on the calendar. Overlaps are marked. [[More|Observation Planner#plan-ahead]]
- **The sky arc** leaves out the directions you cannot see.

---

## Improved

- **Much faster.** Objects appear within seconds, even with tens of thousands of photos, and nothing is read twice. Memory use is nearly halved, and combining photos is quicker too.
- **Everything can be stopped.** Each job that takes a while, such as copying, reading, checking, combining or saving, has its own **Stop**, on every page. `Ctrl+.` stops them all.
- **Light pollution** is now estimated from a satellite picture of the lights around you, without the internet, and you can correct it for each place in **My view**. The website it came from now needs a personal key, so everyone was shown the same guess.
- **The AppImage runs on far more systems**: almost any Linux system released since 2019, with any 64-bit Intel or AMD processor. A second one is made for CachyOS. [[More|Installation#which-appimage-to-use]]
- **More private.** Your location is rounded before it is used online, and a location you type in is kept.
- **Works better without internet.** What was looked up is kept on your computer. **Settings** shows how much space it takes, and lets you clear it or turn it off. [[More|Privacy and Data#what-is-kept-from-the-internet]]
- **Finished pictures** go to a `Stacked` folder next to `lights`. Earlier results are never replaced.
- **Calendars** remember the view you picked, and the wider views show filters and cameras.

## Fixed

**Your files**

- Large folders open quickly in every time zone. In places without summer time they took many times longer.
- Photos taken in the hour the clocks go forward show the right time.
- No tool can change files on a connected telescope any more.
- A full or unplugged drive no longer leaves a broken picture that is reported as finished.
- An older copy of a file is replaced only after the new one has arrived completely.
- Scanning while a drive is unplugged no longer erases its photos from the saved session.
- Meridian warns you when a photo cannot be read because the disk is failing.
- Siril Prep uses `biases`, the name Siril looks for, and keeps rejected marks.
- Closing Meridian while it is working stops the work cleanly.
- Two different photos with the same name are both kept, and a photo the telescope is still saving is not copied half done.
- Reports are saved completely or not at all, and Meridian says when it did not work.

**Details and lists**

- Details such as gain, focus and filter are no longer missing from Seestar photos.
- The same folder added twice no longer counts its photos twice.
- Darks, flats and bias stay listed after sorting.
- Photos taken after midnight belong to the evening before, in the calendar, the totals and the lists.
- Removing a folder from the list, or moving or deleting photos, updates every page, total and report at once.
- When an open photo is gone after a new look at the folders, the viewer moves to the next one of the same object.
- The photo check no longer rejects photos whose stars are nicely round.
- Combined pictures with ragged edges no longer look washed out in the viewer.
- The question about mosaics no longer stays open over other pages.
- The bar in **Copy and sort** counts the photos still to be sorted, instead of waiting at the end.

**Pictures**

- **Sigma-clipped average** removes satellite trails and hot pixels from 4 photos up. Before, it needed 11.
- A damaged photo or bad pixels no longer close Meridian or leave holes in the picture, and the result says how many photos could not be used.
- Very large pictures open and save. If there is not enough memory, Meridian says so before it starts.
- Photos with different exposure times each get the darks that fit them.
- Checking photos counts files that could not be read, and brighter stars no longer count against a photo.

**Tonight**

- 372 missing objects are back, among them the Crab, Veil and Orion nebulae.
- Objects that are only up in daylight are no longer listed.
- Weather shows on windy nights too, and covers the whole night instead of parts of two.
- The Moon and the weather have clear symbols, and the Moon shows the right phase.
- The sky map draws its stars again.
- Pages fit in small windows and with large text.

**The Linux AppImage**

- Meridian also starts on computers without a working graphics driver.
- The folder window is the one your desktop uses, on every desktop.
- Finding your location through the desktop's location service works, and so do more keyboard input methods.
- Siril and other programs opened from Meridian no longer inherit its own copies of system libraries, which could stop them from starting.

**Windows**

- The build script starts in the PowerShell that comes with Windows. Network drives, whole drives, long paths and reserved names are handled. *(Windows still needs testing and some fixes, planned for a future release.)*

---

## Still to be tried

Meridian 1.1.0 is tested on Linux: more than 120 full rounds in English, 20 in each other language, and a library of 44,000 photos. A real comet and the translations still need people to try them. Windows and macOS still need testing and some fixes, planned for a future release. See the [[Roadmap]].

## Upgrading from 1.0.4a

Your settings and last session carry over.

- **The privacy page appears once more**, because pictures from Wikipedia and comet data are new. The tips for each section are shown to you as well.
- **Press Look for new once.** Meridian then reads every photo again to fill in the missing details, so this takes longer than usual. After that it is fast.
