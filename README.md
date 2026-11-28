# Drape

A cloth simulation that hangs, blows, drapes and tears, all computed in the browser.

## What it does

- **Verlet particles** - a 34 by 24 grid, each particle remembering only where it was, with velocity falling out of the difference
- **Three kinds of constraint** - structural to the neighbours, shear across the diagonals, bend across two cells, so the sheet resists folding as well as stretching
- **Wind with gusts** - a slow swell on top of a steady push, so the sheet breathes instead of sitting still
- **A ball to drape it over** - a sphere collider that pushes any particle back to its surface
- **Tearing** - a constraint is deleted once it is stretched past the threshold, and the sheet comes apart along the tear
- **Live readouts** - particles, surviving constraints, worst stretch, frames per second
- **Four presets** - flag, curtain, over the ball, free fall

## Controls

- Drag to orbit, scroll to zoom
- Wind, gravity, stiffness and tear threshold on sliders; gust and pause buttons

## Built with

JavaScript, Three.js and WebGL. The solver, the constraints and the collision are written for this project, and the cloth is drawn as a single mesh with per-vertex colour.

## Author

Amer Karim

## Run it

Open index.html in a browser, or visit the GitHub Pages link.
