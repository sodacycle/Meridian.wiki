# Release Notes: 1.2.0

Every page now has a guide that shows you what to do, and your photos look their best as soon as they open. This page lists what has changed since [[1.1.1|Release Notes 1.1.1]].

![My Photos with your combined pictures](images/my-photos.webp)

## Download

| Download | Your Linux system | Your processor |
|---|---|---|
| [Meridian-x86_64.AppImage](https://github.com/sodacycle/Meridian/releases/download/1.2.0/Meridian-x86_64.AppImage) | **Almost any**, old or new: Ubuntu 20.04, Debian 10, Linux Mint 20, Fedora 29, SteamOS 3.9, and everything newer | Any 64-bit Intel or AMD, old or new |
| [Meridian-CachyOS-x86_64.AppImage](https://github.com/sodacycle/Meridian/releases/download/1.2.0/Meridian-CachyOS-x86_64.AppImage) | **CachyOS.** Should also work on Arch Linux, EndeavourOS, Garuda, Manjaro, openSUSE Tumbleweed, Fedora 45 and Ubuntu 26.10, all fully updated | From about 2013 or newer |


Not sure? Take the first one. It runs on new computers just as well.

[[How to start it, and which file fits your system|Installation]]

---

## New

- **A guide on every page.** Press **Show me how** and Meridian leads you through the page one step at a time, from copying your photos to stacking a single object or a mosaic, and planning on the calendar. You can turn the guides off. [[More|Getting Started#tips-along-the-way]]
- **Hints on everything.** Rest the mouse on a button or setting to see what it does, or why it is grey. You can turn them off in **Settings**.
- **Photos look right when they open.** The photo viewer measures each photo and picks a brightness that suits it, instead of showing a pale grey picture. Turn **Auto** off if you prefer the old way. Your files are never changed. [[More|Image Viewer]]
- **Your best picture of each object.** **My Photos** shows your best combined picture instead of the newest photo, centred on the object. With **Advanced** on you can choose one yourself.
- **More on the sky path.** With **Advanced** on, an object's path shows when it gets fully dark, when it starts to get light, and when the object rises and sets. The same times are written out below it. [[More|Observation Planner]]

## Improved

- **JPEGs you don't need** are now left out when Meridian copies by itself, too. It also offers to move the ones you already have to the Trash, and asks first. [[More|Getting Started#do-it-automatically]]
- Photos open faster, above all large mosaics.
- **Plan ahead** has a **Set my location** button when no place is set.
- The Moon, planets and comets follow their real path during the night.
- **Stacking** uses darks as short as your flats when there are no bias frames.
- **Make a picture** shows the same warnings as **Stacking**.

## Fixed

- **JPEGs could go to the Trash** if the Seestar was unplugged while Meridian was asking about them. ([#13](https://github.com/sodacycle/Meridian/issues/13))
- **A copied photo could end up locked,** so nothing could open it, if the Seestar was unplugged at the wrong moment. Copy and sort also opens such photos again while they are still on the Seestar. ([#19](https://github.com/sodacycle/Meridian/issues/19))
- **Copy and sort** keeps to the place you chose when a Seestar is connected or saves a photo. ([#14](https://github.com/sodacycle/Meridian/issues/14), [#16](https://github.com/sodacycle/Meridian/issues/16))
- **Photos were counted twice** after a copy was stopped and finished later. ([#15](https://github.com/sodacycle/Meridian/issues/15))
- **Without the Seestar,** its photos no longer stay in the list. After updating, the old list can still show them once. ([#17](https://github.com/sodacycle/Meridian/issues/17))
- **Copy and sort** counts the photos again when the Seestar comes back while the page is open.
- **Numbers and messages while copying** are right. ([#18](https://github.com/sodacycle/Meridian/issues/18))
- **Seestar photos were shown mirrored.** They now look like the real sky. Pictures you saved earlier stay as they are until you save them again. ([#9](https://github.com/sodacycle/Meridian/issues/9))
- **Tonight:** an object's details belong to the night you are looking at, and Meridian says when it is not up. ([#8](https://github.com/sodacycle/Meridian/issues/8))
- **Sky map** shows the Moon, planet or comet you chose. ([#10](https://github.com/sodacycle/Meridian/issues/10))
- **Plan ahead:** a planned Moon, planet or comet can be chosen in the calendar. ([#11](https://github.com/sodacycle/Meridian/issues/11))
- **Comets** land in the right place when a photo has no time in it. ([#5](https://github.com/sodacycle/Meridian/issues/5))
- **Flats without bias frames:** Meridian warns that the corners can come out too bright. ([#3](https://github.com/sodacycle/Meridian/issues/3))
- **Auto balance:** Meridian says when it was skipped, and why. ([#4](https://github.com/sodacycle/Meridian/issues/4))
- **Check photos:** no more cut-off buttons in a small window. ([#12](https://github.com/sodacycle/Meridian/issues/12))
- **TIFF** pictures match what you see on screen. ([#6](https://github.com/sodacycle/Meridian/issues/6))

## Still to be tried

The new comet and flat corrections were tested with made-up photos only. Windows and macOS still need testing on real computers. ([#2](https://github.com/sodacycle/Meridian/issues/2)) Other known issues are listed [on GitHub](https://github.com/sodacycle/Meridian/issues). See also the [[Roadmap]].

## Upgrading

If you have 1.1.1, Meridian offers the new version when it opens. From an older version, download the new file once. Your settings and last session carry over. If you don't need the JPEGs, choose that once more on **Copy and sort**. From then on Meridian remembers it.
