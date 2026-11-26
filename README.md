# Fold & Fly

**A paper airplane lab you can carry in your pocket.** Pick your folds, watch a sheet of US Letter fold itself in 3D, throw it across a 50 ft room with real aerodynamics, then fold the real one step by step.

**Play:** https://stewalexander-com.github.io/fold-and-fly/

Fold & Fly runs in the browser and installs as an app (PWA): on a phone, use *Add to Home Screen*. After the first visit it opens offline.

## What you can do

- **Fold.** Mix and match 9 noses, 8 wing folds, 4 wing-tip styles, 4 elevator settings and 3 wing angles, or start from one of six classic planes (Arrow, Canard, Classic Dart, Condor, Delta, Raptor). Watch every crease happen on the table, with play, pause, back and next controls.
- **Throw.** Set the push force and launch angle. Each throw adds realistic variation in your hand, your creases and the room air. Turn it off for perfectly repeatable comparisons.
- **Inspect.** Every flight leaves a 3D trace with a floor shadow and drop lines. Scrub through time, tap the path, or jump to events (peak, stall, dive, steepest bank, touchdown) to see speed, height, nose angle, bank and angle of attack.
- **Try it yourself.** Annotated fold-by-fold diagrams with real measurements. Tick off each step as you fold the real sheet.

## How the physics works

The paper really folds: each crease splits and reflects the sheet's polygons, so weight piles up where layers stack and the balance point follows. The folded plane is cut into about 600 small flat-plate panels, each feeling its own airflow. A 6-degree-of-freedom rigid-body model (RK4, 500 steps a second) flies it. Models include:

- Helmbold low-aspect-ratio lift slope, Polhamus leading-edge vortex lift, and a stall angle that rises as aspect ratio falls
- Reynolds-number skin friction (Blasius laminar flat plate) plus bluff drag from folded leading edges
- Thin-airfoil flap theory for elevators, added (apparent) air mass, ground effect
- Paper memory (creases spring back), friction-impulse touchdown and slide, wall rebound and flutter

Not modeled: paper flexing in flight.

## Tech

One self-contained `index.html` (vanilla JS) with [three.js](https://threejs.org) r128 for 3D, a web app manifest and a service worker. No build step. Hosted on GitHub Pages.

## Credits

The Arrow, Canard, Classic Dart, Condor, Delta and Raptor options use crease geometry measured from Kevin Bailey's printable templates at [funpaperairplanes.com](https://www.funpaperairplanes.com). The step-by-step wording and diagrams here are original. Visual design follows the toolkit style from [StewAlexander.com](https://www.stewalexander.com).

## License

[MIT](LICENSE) © 2026 Stewart Alexander
