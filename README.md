# Offroute — Offline Maps

A browser-based map app covering Andhra Pradesh, built as a weekend
project. Renders vector map tiles (roads, water, buildings, place names)
using open map data, with live GPS positioning from your device.

Live demo: https://vasanthi3046.github.io/offline-maps/
Code: https://github.com/VASANTHI3046/offline-maps

## How it works

The app has two ways of getting map data, depending on whether you have
internet:

- **Online (default)** — opens automatically with the Andhra Pradesh map
  already loaded, streaming tiles from this site, just like any normal
  web map. Needs internet, but zero clicks required.
- **Offline** — click **Change map** and pick a `.pmtiles` file already
  saved on your device. This works with **zero internet connection** —
  the file never leaves your device and is read straight off disk. Use
  this mode in airplane mode, on a flight, hiking with no signal, etc.

**GPS positioning** (the **Locate me** button) works in both modes,
since it talks directly to your device's GPS chip via the browser's
Geolocation API — no internet required for that part either way.

## Tech stack
- [MapLibre GL JS](https://maplibre.org/) — renders the map (open-source,
  WebGL-based)
- [PMTiles](https://docs.protomaps.com/pmtiles/) — the offline map data
  format; lets the browser read map tiles via byte-range reads, no server
  needed
- Browser Geolocation API — live GPS positioning
- Service Worker — caches the app's own code for offline reuse

## Try it

**Automatic online map:** just open the live demo link above.

**Guaranteed offline use:**
1. Open the live demo once, with internet on.
2. Click **Change map**.
3. Select a `.pmtiles` file for the area you want (download
   `andhra-pradesh.pmtiles` from this repo, or get your own for any
   region — see below).
4. From then on, this mode works with zero internet.
5. Click **Locate me** to see your live position.

## Get map data for a different region

Extract any area directly from Protomaps' live map data using the
`pmtiles` CLI tool (https://github.com/protomaps/go-pmtiles):
```
pmtiles extract https://build.protomaps.com/<latest-date>.pmtiles myarea.pmtiles --bbox=west,south,east,north --maxzoom=13
```
- Find a bounding box for your area at https://bboxfinder.com
- Find the latest build filename at https://maps.protomaps.com/builds/
- Keep `--maxzoom` around 12–13 for a good detail/file-size balance;
  higher zoom = more detail (buildings, closer street view) but a much
  bigger file
- If you want the file directly hosted (auto-loading, like this repo's
  Andhra Pradesh map), keep it under 100MB and commit it as a normal
  file — not through Git LFS, since GitHub Pages can't serve LFS-backed
  files with the CORS headers the browser needs

## Run locally
```
npx http-server . -c-1
```
Then open http://localhost:8080 in Chrome.

## Notes on the map style
`styleFor()` in `index.html` expects the standard **Protomaps basemap
schema** (source-layers named `earth`, `water`, `landuse`, `roads`,
`buildings`, `boundaries`, `places`) — this is what `pmtiles extract`
against a Protomaps build produces. If a map looks empty, open the file
at [pmtiles.io](https://pmtiles.io) (drag it onto the page), check the
*Metadata* tab's `vector_layers` list, and match the `"source-layer"`
values in `styleFor()` to whatever's actually there.

## What it doesn't do (yet)
- No turn-by-turn routing/navigation
- No address search/geocoding
- No saved places or history
- Only covers whatever region's `.pmtiles` is loaded, not the whole world

## License
Map data © OpenStreetMap contributors.
