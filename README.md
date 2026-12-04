# Mandelbrot Explorer

An interactive, educational page about the Mandelbrot set and its link to Julia sets, built with [p5.js](https://p5js.org).

- Click a point `c` in the Mandelbrot set and watch the orbit of 0 under `z → z² + c`, step by step.
- See why the point is in or out of the set: escape past radius 2, or settling into a cycle.
- The Julia set `J(c)` for the same `c` is drawn live beside it.
- Orbit table, |zₙ| chart, colour legend with escape steps, several colour palettes.
- Other families: Multibrot `z³ + c`, Tricorn and Burning Ship.

## Run

Open `index.html` in a browser. No build step; p5.js and fonts load from a CDN.

## Keyboard

| Key | Action |
|---|---|
| Arrows | Nudge `c` (Mandelbrot screen focused) |
| Shift + arrows | Pan |
| L | Orbit lines on/off |
| C | Next colour palette |
| B | Colour bands once/repeat |
