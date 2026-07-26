# OLC-project — OpenLayers × Cesium Map

A small WebGIS demo built during an observation internship, showing the same geographic data (Morocco's boundary) rendered two ways: a classic 2D slippy map with [OpenLayers](https://openlayers.org/) and an interactive 3D globe with [CesiumJS](https://cesium.com/platform/cesiumjs/), with a single switch to flip between them.

## Features

- **2D / 3D toggle** — a switch button swaps between the OpenLayers map and the Cesium globe (complete with world terrain and OSM 3D buildings).
- **GeoJSON base layer** — `maroc.geojson` (Morocco's border) is loaded as a vector layer on both maps.
- **Drawing toolbox**
  - Draw new polygons on the active layer
  - Modify an existing polygon's shape
  - Click a feature to select/highlight it
  - Delete the selected feature
  - Cancel the current drawing/editing interaction
- **Layer manager** — create custom named vector layers, show/hide them with a checkbox, and remove them.

## Tech stack

- [Vite](https://vitejs.dev/) — dev server & build
- [OpenLayers](https://openlayers.org/) (`ol`) — 2D map, drawing/modify interactions
- [CesiumJS](https://cesium.com/platform/cesiumjs/) — 3D globe, terrain, OSM buildings
- Font Awesome — toolbar icons

## Getting started

```bash
npm install
npm start      # launches the Vite dev server
```

Other scripts:

```bash
npm run build  # production build (output in dist/)
npm run serve  # preview the production build locally
```

## Project structure

```
index.html      # markup: map containers, drawing toolbox, layers panel
main.js         # OpenLayers map, Cesium viewer, drawing/layer logic
style.css       # map & toolbox styling
maroc.geojson   # Morocco boundary data used as the base layer
vite.config.js  # Vite build config
```

## Notes

- A CesiumJS Ion access token is currently hardcoded in `main.js`. If you fork or reuse this project, replace it with your own token from [cesium.com/ion](https://cesium.com/ion/) (ideally loaded from an environment variable rather than committed to source).
- This was built as a learning/exploration project to compare 2D vs. 3D web mapping libraries — not intended as production code.
