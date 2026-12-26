# 3D Electricity Network on Mapbox

An interactive 3D electricity network, from a 150 kV transmission line to individual homes, drawn on a Mapbox map.

**Live site:** https://knlathifah.github.io/grid-3d-mapbox/

The network is fictional sample data. It does not show any real utility's assets. The interface is in Indonesian.

## Features

- **Full supply chain in 3D:** lattice transmission towers, a 150/20 kV substation, underground cable, 20 kV poles, three pole-mounted distribution substations, low-voltage poles and 48 customers.
- **Conductors as 3D geometry:** lines sag between poles and attach at the insulators.
- **Trace to source:** highlights the path from any asset back to the transmission line.
- **Outage simulation:** finds the protective device that isolates a fault and lists the customers who lose supply.
- **Layer, basemap and day/night controls.**
- **Movable model:** place the network anywhere on the map and rotate it.
- **GeoJSON export:** 161 point and line features with heights and parent IDs.

## Run it

1. Clone the repository and serve the folder, for example with `python3 -m http.server 8000`.
2. Open `http://localhost:8000`.
3. Enter a Mapbox public token (`pk.`). It is stored only in your browser.

There is no build step. To skip the token prompt for visitors, set `MAPBOX_TOKEN` in the `CONFIG` block of `index.html`. Create a separate token for this site and restrict it to the site's URL in your Mapbox account. Never use a secret token (`sk.`).

## How it works

- Each asset stores the ID of its parent, so tracing and outage simulation walk one tree.
- The model is a Three.js scene inside a Mapbox GL JS custom layer. It shares the map's camera and depth buffer.
- A Mapbox clip layer hides the basemap's own buildings and trees inside the model area.
- Terrain is turned off, so flat locations look best.

## Built with

Mapbox GL JS 3.37.1 and Three.js 0.159.0, both loaded from jsDelivr.
