# AURELIA: Spaceship Bridge

A playable, procedural deep-space navigation bridge that runs entirely in the browser. Step aboard the exploration vessel *Aurelia*, walk the bridge in first person, choose your next destination from the star chart and give the ship your own livery.

**Explore:** https://zhenzhenliu-propel.github.io/spaceship-bridge/

## Features

- **First-person bridge**: walk the navigation deck with mouse look, with a live HUD showing the current destination, propulsion, hull integrity and bridge lighting.
- **Star chart**: choose between three sectors in the outer reach, each of which recalibrates the viewport:
  - Nereid, an ocean world (4.2 LY)
  - Vesper, an amber giant (8.7 LY)
  - Isolde, a violet drift (12.3 LY)
- **Personal refit**: rename the ship and pick a hull finish (Ivory & Gold, Obsidian & Copper, Glacier & Silver) and cruise lighting (Jade, Orchid, Amber, Glacier Blue). Your livery is saved in the browser's local storage.
- **Cinematic rendering**: Three.js with bloom post-processing, image-based lighting and Gaussian splat rendering via Spark.
- **Ambient sound**, which can be toggled on or off.

## Controls

| Action | Key |
| --- | --- |
| Move | W A S D or arrow keys |
| Sprint | Shift |
| Interact | E |
| Choose a sector (star chart) | 1 / 2 / 3, or Space to cycle |
| Open livery / refit | L |
| Toggle sound | M |
| Release the mouse | Esc |
| Board or resume | Enter |

Press Enter (or the button) on the boarding screen to capture the mouse and step onto the bridge.

## Running locally

The whole experience is a single `index.html` file with no build step. Three.js and Spark load from a CDN via an import map, so you need an internet connection and a local web server (ES modules will not load from `file://`):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Tech stack

- [Three.js](https://threejs.org/) r180 (rendering, post-processing, environment lighting)
- [Spark](https://sparkjs.dev/) 2.4 (Gaussian splat rendering)
- Plain HTML, CSS and JavaScript; hosted on GitHub Pages

## Built with

Built with OpenAI Codex using **GPT-6 Astra**.
