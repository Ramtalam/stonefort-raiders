# Stonefort Raiders 3D

An original 3D base-building and raiding strategy game that runs in your web browser. You don't need to install anything.

Build a fort on a floating island, train an army, and conquer 24 real-world countries on a world map. Earn stars, trophies, leagues and badges along the way.

## How to play

Open `index.html` in a browser. You need an internet connection the first time, so the page can load the 3D engine.

> The world map loads `world.json`, so serve the folder with a local web server instead of opening the file directly. For example:
>
> ```bash
> python3 -m http.server 8000
> ```
>
> Then open http://localhost:8000. You can also turn on **GitHub Pages** for this repository: go to Settings → Pages → Deploy from branch → `main`.

### Your fort
- **Build:** Gold Mines, Lumber Mills, Storehouses, Ballista Towers, Catapults, Army Camps, a Barracks and walls.
- **Collect** gold and timber, and **upgrade your Keep** to unlock more buildings and higher levels.
- **Workers:** two builders work at once.

### Your army
| Troop | What it does |
|---|---|
| Brawler | Tough fighter that hits the nearest building |
| Slinger | Shoots from range, even over walls |
| Sapper | Runs at walls and blows them open |
| Battering Ram | Very tough, and goes straight for towers |

### Battle
- **World conquest:** 24 countries, each with a land that fits its climate (grassland, autumn hills, desert, snowfields, swamp or volcanic). Each country you conquer unlocks another.
- **Search for a rival:** attack a randomly generated fort.
- **Stars:** destroy 50% of the buildings, destroy the Keep, and destroy everything.
- **Leagues:** Wood → Bronze → Silver → Gold → Platinum → Diamond → Legend.
- **Badges:** 19 badges to earn.

### Controls
| Action | Mouse | Touch |
|---|---|---|
| Rotate camera | Drag | Drag |
| Zoom | Scroll wheel | Pinch |
| Pan | Right-drag or Shift-drag | Two-finger drag |
| Deploy troops | Click, or hold to keep deploying | Tap, or hold |
| Rotate 45° | Q / E | Buttons on the map |

Your progress saves automatically in your browser's local storage.

## Credits
- 3D rendering: [three.js](https://threejs.org/) r128 (MIT license), loaded from cdnjs.
- World map outlines: [Natural Earth](https://www.naturalearthdata.com/) (public domain), via [world-atlas](https://github.com/topojson/world-atlas), simplified and projected into `world.json`.
- All game art, buildings, troops and sounds are generated in code.
