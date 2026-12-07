# The Glass Atlantic
Maritime Objects / No. 07
![Meridian caught in a North Atlantic squall inside the bottle](The%20Glass%20Atlantic%20-%20catalogue.png)

[Standalone HTML](The%20Glass%20Atlantic.html) · [10-second motion preview](The%20Glass%20Atlantic%20-%20motion%20preview.mp4) · [Editable source ZIP](The%20Glass%20Atlantic%20-%20editable%20source.zip) · [Full-orbit contact sheet](qa/complete-orbit.jpg)

Meridian, a square-rigged miniature, rides a North Atlantic squall in a corked exhibition bottle. A captain's chart, dividers, pocket compass and chamberstick remain still outside. The candle briefly bends as lightning washes over the glass and desktop.

## Open
Double-click **The Glass Atlantic.html** in a WebGL2-capable browser. Everything is in the file. It does not contact a CDN or load any remote art.

## Build and run from source
In this directory, with Node 18+:
```sh
node build.mjs --open
```
That single command builds the standalone HTML and serves it at http://127.0.0.1:4184. No package install. Omit `--open` to start without opening a browser, or use `--build-only` to produce just the HTML. Set `PORT` to choose a different port.

## Looking around
- Drag to orbit freely around the bottle. Wheel or pinch to adjust distance.
- After four seconds without input, orbit eases back up to speed **from your last angle**.
- Arrow keys orbit; + / − zoom. Home restores the exhibition view. Space pauses/resumes both weather and orbit. H toggles labels. After hiding the labels, double-click or double-tap the canvas to restore them.
- The 48-second storm repeats twice per full 96-second automatic orbit. All rain offsets, sail pulses, ocean phases, flashes and lamp movement wrap by construction. Reduced Motion starts the scene paused and is honored if the preference changes while open.
- Lightning is brief and localized. The Pause button stops it. This scene is intentionally silent.

## How it is made
All geometry, textures, illuminants and animation are generated in JavaScript at startup. Only the renderer is vendored (Three.js r160; MIT license in vendor/).
- **base.js:** indexed-mesh batching, seeded grain/noise and surface utilities.
- **desk.js:** chart with sounding numbers, isobaths and rhumb lines; engraved directional rose and working needle geometry; books, ruler-like dividers, rosewood cradle, wax drips, moonlit windows and soft shadow lights.
- **ship.js:** station-lofted hull, strakes and rubbing wales, cabin lights, galleries, deck furniture, individual ratlines and sheets, stitched curved square sails and jibs. A separate deck lantern swings against the vessel's roll.
- **weather.js:** shared CPU/GPU wave field for water and hull response; crests, broken foam, spray and submerged light; a seeded 3D cloud density/light volume integrated against scene depth; rain and branching electrical flashes.
- **glass.js:** front dielectric surface and depth-aware screen-space refraction with small dispersion, Fresnel reflections, a cold and warm strip response, wall imperfections, a cork and wound collar. This is an interactive optical approximation, not a path-traced multi-bounce simulation.
- **main.js:** responsive camera, renderer and input handling.

## Review
The QA directory includes the full-orbit contact sheet, portrait check and recorded interaction/loop results. On the tested headless Chromium WebGL2 renderer, the sampled 0° and 360° frames matched exactly. A phone viewport and multi-touch were emulated; physical-handset frame rates are not claimed. QA harnesses take an optional `CHROME` environment variable pointing to a local Chromium executable and use Node 22+ with a global WebSocket. They are **not** necessary to open the scene.

All chart place names, the vessel and the catalogue entry are fictional.
