# Offroute — offline maps, weekend build

A browser-based offline map: vector map tiles for an entire country, rendered
locally, plus your live position from the device's GPS chip — no internet
needed for either after the initial setup. Runs as an installable PWA.

## How it works

- **Map data**: [PMTiles](https://docs.protomaps.com/pmtiles/) — a whole
  country's map (roads, water, buildings, place names) packed into a single
  `.pmtiles` file. The browser reads tiles directly out of that file using
  byte ranges, so the whole file never needs to load into memory, and once
  you've picked the file from disk, no network request happens at all.
- **Rendering**: [MapLibre GL JS](https://maplibre.org/), open-source, runs
  entirely client-side.
- **Positioning**: the browser's `navigator.geolocation` API, which talks to
  your device's GPS/GNSS chip directly. This works with airplane mode on and
  zero signal bars, as long as location services are on — it doesn't need
  the internet, though a location fix outdoors is faster/more accurate than
  indoors.
- **Offline app shell**: a service worker caches the app's own code and
  libraries on first load, so the page itself opens with no network on
  repeat visits (that part *does* need one online visit first).

## Weekend plan

**Saturday — get it rendering**
1. Get a `.pmtiles` file for a country (options below, ~30–90 min depending
   on size and connection).
2. Serve this folder locally and open it — confirm the map renders and pans.
3. Wire up the file picker + style (already done in `index.html` — read
   through `styleFor()` and adjust colors/labels to taste).

**Sunday — make it actually offline + polish**
1. Test in airplane mode: reload the page (service worker should still
   serve the app), pick your `.pmtiles` file again if needed, confirm the
   map still renders with zero network.
2. Hit "Locate me" outdoors and confirm your position marker tracks.
3. Install it as a PWA (Chrome: address bar → install icon) and re-test
   fully offline from the home screen / app list.
4. Optional stretch goals — see bottom of this file.

## Step 1: get a country's `.pmtiles` file

Two options, easiest first:

**Option A — download a prebuilt extract (no install required)**
Go to **[app.protomaps.com/downloads](https://app.protomaps.com/downloads)**,
draw/select the country or region you want, and download the `.pmtiles`
file. Country files range from a few hundred MB (small countries) to
several GB (large ones, e.g. the US) — pick a size you're comfortable
downloading and storing. For a first test, start with a small-to-medium
country or just one state/region.

**Option B — build it yourself with Planetiler**
Gives you more control (which zoom levels, which layers) and is a fun rabbit
hole if you have Saturday afternoon free:
```bash
# needs Java 21+
wget https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
java -Xmx4g -jar planetiler.jar --download --area="your country name" \
  --output=country.pmtiles
```
Planetiler pulls the relevant OpenStreetMap extract and builds the
`.pmtiles` file locally. This is the same pipeline Protomaps' own prebuilt
files use.

Either way, keep the `.pmtiles` file *anywhere on your disk* — it doesn't
need to be near the app code, since you'll select it via a file picker.

## Step 2: run the app

Any static file server works, e.g.:
```bash
npx http-server . -c-1
# or
python3 -m http.server 8080
```
Open the printed `localhost` URL, click **Load map file**, and pick your
`.pmtiles` file. You should see the country render.

> **Why a local server and not just double-clicking `index.html`?** Service
> workers and the File System Access API require a secure context
> (`http://localhost` counts; a bare `file://` URL doesn't in most browsers).

## Notes on the map style

`styleFor()` in `index.html` assumes the standard **Protomaps basemap
schema** (source-layers named `earth`, `water`, `landuse`, `roads`,
`buildings`, `boundaries`, `places`). Both options above produce files in
this schema. If your map looks empty except for a background color, open
your file at [pmtiles.io](https://pmtiles.io) (drag it onto the page) and
check the *Metadata* tab for the actual layer names, then adjust the
`"source-layer"` values in `styleFor()` to match.

## Stretch goals, if the weekend has room

- Swap the hand-rolled style for
  [`protomaps-themes-base`](https://docs.protomaps.com/basemaps/maplibre)
  for a proper cartographic look (light/dark themes, road-class-aware
  widths, better labels) — import it via `esm.sh` in a `<script type="module">`.
- Log GPS fixes to `localStorage`/IndexedDB to draw a breadcrumb trail
  (handy for hikes with zero signal).
- Add a search box that does offline place lookup by scanning the `places`
  layer at a fixed zoom (no geocoding server needed).
- Add multiple `.pmtiles` files (e.g. one per region) and let the picker
  switch between them.

## Browser support caveat

The silent "reopen last file" feature uses the File System Access API
(`showOpenFilePicker`), which is Chromium-only (Chrome, Edge, Brave,
Opera). Firefox and Safari fall back to a plain file input — it still
works, you'll just need to re-pick the file each visit.
