# Getting Started

## The first launch

A short **privacy page** says what Meridian looks up online and which files it uses. Nothing is read or looked up until you choose **Agree & Continue**. [[Privacy and Data]] has the details. The same page asks whether Meridian should look for new versions of itself.

Meridian then asks **What do you have?** and opens the best place to start. You can skip this, and show it again from **Settings**.

![Welcome](images/welcome.webp)

---

## Tips along the way

Meridian explains itself as you go.

**Guides.** Every page has its own guide. The first time you open a page, a line at the top offers it: press **Show me how** to start, or **Not now** to look around by yourself. The guide goes through the page one step at a time, outlines the button each step is about, and moves on when you have done it. **Stacking** has the longest one: it leads you from choosing the photos to the finished picture, and has its own steps for a mosaic.

![A guide step on the Stacking page, with its button outlined](images/tips.webp)

- Press **Guide** at the top of a page to start its guide again at any time. Escape closes it.
- **Help ▸ Guides** lists them all, with a tick next to the ones you have finished.
- **Turn off guides** stops them everywhere. **Show guides again** in **Help** or **Settings** brings them back.

**Hints.** Rest the mouse on anything to see what it does. If a button is grey, the hint says why. You can turn this off with **Settings ▸ Look and level ▸ Show tooltips when I rest the mouse on something**.

---

## Copy and sort your photos

**Get Ready ▸ Copy and sort** asks three things:

1. **Where are your photos?** On a Seestar plugged in with its USB cable, or already on this computer.
2. **Where should they go?** Meridian makes a folder called `MyWorks` in the place you pick.
3. **What about the JPEGs?** Keep them in their own folder, or choose **I don't need them**. Meridian remembers your answer.

![Copy and sort](images/copy-and-sort.webp)

Press **Copy and sort**, and you end up with:

```
MyWorks/
├── M 31/
│   └── lights/         your photos, ready to combine
└── M 42/
    └── lights/
MyWorks JPEGs/
├── M 31/               the preview pictures
└── M 42/
```

- Nothing on the telescope is changed, and nothing on your computer is overwritten.
- Photos you already have are skipped, so you can do this after every night out. A copy that was cut off is replaced by the whole photo.
- A photo the telescope is still saving is left for the next time, and Meridian says so.
- Copying goes at the speed of the telescope, about a minute for 1.4 GB. [[What to expect from your drive|Installation#what-to-expect-from-your-drive]]
- If a folder holds photos of several objects, each object gets its own folder.
- JPEGs you do not need are not copied. If some are already on this computer, Meridian offers to move them to the Trash and asks first.
- `meridian-sort-log.txt` lists every file that was moved.

With **Advanced** on you can also leave the JPEGs next to the photos, or skip the sorting.

### Do it automatically

These are in **Settings**, and off to begin with:

- **Open Copy and sort when a Seestar is connected** brings up the page for you. Nothing is copied until you press the button.
- **Sort photos while they are copied from a Seestar** sorts each photo as it arrives, so a copy you stop partway is already sorted.
- **Copy new photos by themselves while a Seestar is connected** looks for new photos every two minutes, then copies and sorts them. **Stop** pauses it until you connect the Seestar again. JPEGs go in their own folder. If you chose **I don't need them**, they are not copied, and a line at the bottom of the window offers to move the ones you already have to the Trash. Nothing is moved until you say yes.

### Exact copies

If a photo is already in your sorted folders, the extra one is set aside. Once everything has been read, Meridian asks what to do with the copies: move them to the Trash, keep them in a **MyWorks Duplicates** folder, or decide later. Only files that are identical down to the last byte count as copies.

### What next?

Stay in Meridian and open **Create**, or press **Open in Siril**. See [[Stacking]].

---

## Finding your way around

The menu on the left is always there. Click a heading to see its pages.

| Heading | Pages | Added by Advanced |
|---|---|---|
| **Get Ready** `Ctrl+1` | Copy and sort, Folders | |
| **My Photos** `Ctrl+2` | Objects, Calendar, Photo viewer | All files, Totals, Calibration frames, Sky paths |
| **Create** `Ctrl+3` | Make a picture, Flip through | Check photos, Stacking |
| **Tonight** `Ctrl+4` | Best picks, Planets and comets, All objects, Plan ahead | My view, Sky map |
| **Tools** `Ctrl+5` | Reports | File tools, Activity log |

The **Advanced** switch at the bottom of the menu adds the in-depth pages, numbers and tips everywhere at once. `Alt+←` and `Alt+→` go back and forward, and `F1` opens the help. **View ▸ Open This Page in Its Own Window** is handy with two screens.

### Stopping

Whatever takes a while shows a **Stop** button, on its own page or at the bottom of the window. `Ctrl+.` stops everything at once. No half-finished file is left behind. What was already copied, sorted, read or measured is kept, so you can carry on later.

![A running job with its Stop button at the bottom of the window](images/stop-bar.webp)

---

## Folders

**Copy and sort** adds your photo folder by itself. Add others under **Get Ready ▸ Folders**, or with `Ctrl+O`. They can be on any drive or on the network. [[How fast each kind of drive is|Installation#what-to-expect-from-your-drive]] **Remove from list** takes a folder and its photos off every page, but does not delete anything.

**Look for new** finds the `.fit` and `.fits` files in all of them. Your objects appear within seconds, taken from the file names, while the remaining details are read behind them. You can stop at any time and carry on later. Reading never changes your files.

If a photo cannot be read because the disk is damaged, Meridian says so and names the file in the **Activity log**. Copy your photos to another disk soon if that happens.

### Coming back later

Meridian remembers what it has read. The next time you open it, choose **Resume** to carry on where you were, or **Start fresh** to empty the list. [[Where this is kept|Privacy and Data#where-your-settings-and-session-are]] When you look for new photos, only new and changed files are read.

---

## My Photos

![My Photos](images/my-photos.webp)

- **Objects** has one card per object, newest first. It shows your best combined picture of the object, or your newest photo if there is none yet. With **Advanced** on you can [[choose another one|Image Viewer]].
- **Calendar** shows what you photographed each night, with the Moon and the weather. Click a name to list its photos. Photos taken after midnight belong to the evening before.
- **Photo viewer** shows one photo at a time. See [[Image Viewer]].

With **Advanced** on:

- **All files** is a table of every photo with the details stored in it: object, times, exposure, telescope, camera, temperature, position, binning, filter, gain, focus and more. Click a heading to sort.
- **Totals** shows the time spent on each object, and how much of each catalog you have.
- **Calibration frames** groups your darks, flats and bias.
- **Sky paths** draws how your objects cross the sky tonight. Click a name to highlight it.

---

## Reports

**Tools ▸ Reports** saves your data to use elsewhere:

- **Objects as a spreadsheet** (CSV): one row per object, with its number of photos and total time
- **Every photo as a spreadsheet** (CSV): one row per file, with every detail
- **Printable report** (HTML): open it in a browser to print it or save it as a PDF

---

## Settings worth knowing

- **Language** and **Clock** follow your computer until you choose something else.
- **Location** comes from your computer or your photos. If you type one in, it is kept. It is rounded before anything is looked up online.
- **°C / °F** in the calendar switches the temperature unit.
- **Pictures on Best picks** can be your own combined photos, pictures from Wikipedia, or drawings. [[More|Observation Planner#best-picks]]
- **From the internet** shows how much space the looked-up weather, descriptions and pictures take, and can clear them or keep nothing at all. [[More|Privacy and Data#what-is-kept-from-the-internet]]
- **Updates** decides whether you hear about all new versions, only big ones, or none. [[More|Installation#updates]]
- **Use my desktop's colours and controls** replaces Meridian's own look.
