# Privacy and Data

Your photos stay on your computer. Meridian never uploads them, and there is no account, no advertising and no tracking.

---

## What Meridian looks up online

| What | Where it asks | What it sends |
|---|---|---|
| **Your location** | Your computer's location service, or [ipinfo.io](https://ipinfo.io/) if there is none | Nothing but the request itself |
| **Weather** | [Open-Meteo](https://open-meteo.com/) | Your location, rounded to about a kilometre, and the dates |
| **Descriptions and pictures** | Wikipedia and Wikimedia | The name of the object |
| **Comet orbits** | [Minor Planet Center](https://www.minorplanetcenter.net/) | Nothing about you. The whole list is fetched |
| **New versions** | [GitHub](https://github.com/sodacycle/Meridian/releases) | The version you have. Like any website, GitHub also sees your internet address |

Nothing is looked up until you choose **Agree & Continue** on the privacy page. You can read that page again from the **Help** menu.

To send less, type in your location yourself, or set **Settings ▸ Pictures on Best picks** to **Drawings only**. **Settings ▸ Updates ▸ Don't check** keeps Meridian from asking GitHub by itself.

---

## What is kept from the internet

Meridian keeps the weather, descriptions, pictures and comet orbits it has looked up. Pages open faster, and what you have seen before also works without internet. **Settings ▸ From the internet** has:

- **Keep a copy of what was looked up**, on to begin with. Turn it off and press **Save**, and everything kept is deleted. From then on Meridian looks things up again each time you open it.
- How much space it uses, and **Clear** to delete it now.

Small copies of your own finished pictures, made for Best picks, are kept there too. Clearing never touches your photos or stacks. Meridian also tidies up by itself: when it opens, it removes the oldest files above 300 MB, and anything older than about a year.

---

## Where your settings and session are

The program itself holds nothing of yours. What Meridian remembers is in your own user folder:

| | Settings and plans | Last session | Kept from the internet |
|---|---|---|---|
| **Linux** | `~/.config/Meridian/Meridian.conf` | `~/.local/share/Meridian/Meridian/session.db` | `~/.cache/Meridian/Meridian` |
| **macOS** | `~/Library/Preferences/meridian.app.Meridian.plist` | `~/Library/Application Support/Meridian/Meridian/session.db` | `~/Library/Caches/Meridian/Meridian` |
| **Windows** | Registry: `HKCU\Software\Meridian\Meridian` | `%APPDATA%\Meridian\Meridian\session.db` | `%LOCALAPPDATA%\Meridian\Meridian\cache` |

The session is the list of your folders and the details read from your photos, not the photos themselves.

- **A new version** carries on with the same settings and session. Deleting the program does not delete them.
- **Giving the program to someone else** gives them nothing of yours. On another computer Meridian starts fresh.
- **Rejected marks** are the exception. They are small `.mrj` files next to your photos, so they travel with the photos.

### Moving to another computer

Copying your photos and adding their folder on the new computer is enough: Meridian reads them again.

To take your settings and session along on Linux, close Meridian and copy `Meridian.conf` and `session.db` to the same places there. The session remembers full folder names, so it only fits if your photos are in the same place on both computers.
