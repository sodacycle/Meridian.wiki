# Observation Planner

**Tonight** shows what you can see from where you are, and helps you plan your nights. All pages share the same night, location and object.

| Page | What it shows |
|---|---|
| **Best picks** | Up to 12 bright, large, well-known objects for a month |
| **Planets and comets** | The Moon, the planets and the brighter comets that are up |
| **All objects** | Every object you can see between dusk and dawn |
| **Plan ahead** | A calendar with the weather, the Moon and your plans |
| **My view** *(Advanced)* | Which directions you can see, and how dark your sky is |
| **Sky map** *(Advanced)* | The whole sky as a dome you can turn |

Use the arrows at the top right to look at another night, up to a year ahead. On **Best picks** they go month by month. With **Advanced** on you can go night by night there too.

---

## Best picks

![Best picks](images/best-picks.webp)

Each card says when the object is highest and where to look. Click one for its details, a short description from Wikipedia, and how long to photograph it.

The cards show pictures. **Settings ▸ Pictures on Best picks** decides which:

| Choice | What you see |
|---|---|
| **My own stacks first, then Wikipedia** | Your own combined photo of the object when there is one, otherwise a picture from Wikipedia |
| **Always Wikipedia** | A picture from Wikipedia |
| **Drawings only** | A simple drawing. No pictures are fetched from the internet |

Pictures from Wikipedia always name their maker and licence. Only pictures that are free to use are shown. Where there is none, you see the drawing.

---

## Planets and comets

![Planets and comets](images/planets-and-comets.webp)

The Moon, the planets and the brighter comets that are up that night, with the best time and the direction to look.

The Moon and the planets are worked out on your computer. Comets need a list of their orbits from the [Minor Planet Center](https://www.minorplanetcenter.net/), which Meridian fetches every few days. Nothing about you or your location is sent for it. How bright a comet will be is an estimate, and comets often surprise.

---

## All objects

![All objects](images/all-objects.webp)

Search by name, narrow the list to galaxies, nebulae or star clusters, and click a heading to sort. About 12,700 objects from the NGC, IC and Messier catalogs are covered. Single and double stars, entries with no recorded type, and entries known not to exist are left out.

An object is listed when it is at least 15° above the horizon at some time between dusk and dawn. **Up all night** *(Advanced)* keeps only those that stay that high all night.

**Dusk and dawn** are when the Sun is 6° below the horizon at your location. In places where it never gets that low, the time between sunset and sunrise is used. Where the Sun does not set at all, the list is empty and Meridian says why.

### The sky arc

With **Advanced** on, an object's details include its path across your sky. The horizon is at the bottom. The marks show its highest point, when it gets fully dark and starts to get light again, when the object rises and sets, and dusk and dawn. The line is thick while it is fully dark. Drag to turn, and scroll to zoom. Directions you turned off in **My view** are not drawn.

![The path of the Great Orion Nebula across the sky](images/sky-path.webp)

The same times are written out under the drawing. **Fully dark** means the Sun is 18° below the horizon. Far from the equator it may never get that dark in summer, and Meridian says so.

If the object you chose is not up on the night you are looking at, Meridian tells you that too.

---

## My view

![My view](images/my-view.webp)

Turn off the directions that are blocked by trees or buildings, and set the lowest height you can see. **Only my view** in **All objects** then hides everything you could not see anyway. These choices last until you close Meridian.

The page also shows your location. **Light pollution** shows how dark your sky is, from 1 (darkest) to 9 (centre of a big city). This is the Bortle scale in plain words. Meridian estimates it from the lights within 250 km in a NASA satellite picture from 2016, without the internet. It can be a class or two off, because it does not know about hills, or lights that are newer. If it looks wrong, choose what fits better, and Meridian remembers that for this place.

---

## Plan ahead

![Plan ahead](images/plan-ahead.webp)

Pick an object and add it to a night. The calendar shows a month, a week or three days at a time, with cloud, temperature, wind and the Moon. The weather of a night runs from 20:00 to 06:00 the next morning.

Under the calendar is the list for the chosen night, with the start, end and length of each object:

- Type a time, or change it by a minute with **−** and **+** or the up and down keys. Page Up and Page Down change it by 15 minutes.
- Times can only be planned between sunset and sunrise at your place. If a time does not fit, Meridian says why and offers the nearest one that does.
- Times that overlap get a red outline.

In the 3-day view you can also drag:

- Drag across a night to set a time for the chosen object. Dragging goes in steps of 15 minutes.
- Drag a planned time to move it, or drag its end to change it. To remove it, click its **×** or right-click it and choose **Remove this time**.

Your plans are kept when you close Meridian.

---

## Sky map

![Sky map](images/sky-map.webp)

The whole sky, with bright stars, the objects in the planner, and the ones you have photographed in their own colours. Drag to look around, scroll to zoom and click an object to choose it. **Grid** and **Labels** can be turned off.

It shows the middle of the chosen night. Tonight, once the Sun has set, it follows the clock.

---

## Which clock?

Times are shown as **Local time** or, with **Advanced** on, in **UTC**. **Settings ▸ Clock** decides what local means:

| Choice | Meaning |
|---|---|
| **Automatic** | This computer's clock when your location is near its time zone. Otherwise an estimate, shown for example as `(UTC+10)`, which does not know about daylight saving |
| **This computer's clock** | Always the computer's own time |
| A time zone | That zone, with its daylight saving. Best for planning a trip |

---

## How it is worked out

For each object, Meridian calculates the height above the horizon through the night from its position, your latitude and longitude, and the date (Julian Date → sidereal time → hour angle → altitude). Nothing is looked up online for this.

The places of the planets and comets are calculated from their orbits. Compared with NASA's own numbers they are within 0.15°, and the Moon is within 0.5°. That is plenty for knowing where to look, but not for pointing a telescope at high magnification.

Weather, descriptions, pictures and comet orbits come from the internet. They are kept, so what you have seen before still works without it. [[More|Privacy and Data#what-is-kept-from-the-internet]]
