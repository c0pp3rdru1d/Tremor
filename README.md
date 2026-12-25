# Tremor

**Live USGS earthquakes on a 3D satellite globe.** A Linux desktop app built with **Tauri 2** (Rust) and **CesiumJS**.

<!-- Add a screenshot here once you take one: ![Tremor](docs/screenshot.png) -->

## Features

- **Live feed** of USGS quakes, refreshed every minute. Pick a magnitude cutoff (all, 1.0+, 2.5+, 4.5+ or significant) and a time window (past hour, day, week or month).
- **A globe you can spin and zoom**, on the WGS84 ellipsoid with satellite imagery. With a Cesium ion token it also shows real 3D terrain.
- **Depth view** places each quake at its true depth under a see-through crust, so you can watch slabs dive under Tonga, Japan or Chile.
- **Catalog search** across ANSS ComCat from 1900 to today, filtered by date, magnitude, depth and the area in view, up to 10,000 events per search.
- **Event details:** felt reports, PAGER alert level, tsunami flag, the ShakeMap intensity image and the fault plane from the moment tensor.
- **Desktop notifications** for big quakes anywhere, or smaller ones near home. Right-click the globe to set home.
- **Extra layers:** plate boundaries (Bird 2002), real-time day and night lighting, and imagery choices (satellite, satellite with labels, NASA Blue Marble, NASA Earth at Night, or a dark map).

## Install

### Prebuilt packages (x86_64 Linux)

Download from the [Releases](../../releases) page.

**Debian, Ubuntu, Mint (.deb):**
```sh
sudo apt install ./Tremor_0.1.0_amd64.deb
tremor
```

**Any distro (AppImage):**
```sh
chmod +x Tremor_0.1.0_amd64.AppImage
./Tremor_0.1.0_amd64.AppImage
```
If it complains about FUSE, install `libfuse2` (`libfuse2t64` on Ubuntu 24.04), or run it with `--appimage-extract-and-run`.

The prebuilt packages need glibc 2.39 or newer (Ubuntu 24.04 era). On older systems, build from source.

### Build from source

**1. Prerequisites**

- **Rust** (stable), via [rustup](https://rustup.rs)
- **Node.js 18+** and npm
- **System libraries for Tauri:**
  - **Debian / Ubuntu**
    ```sh
    sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev \
      libssl-dev libayatana-appindicator3-dev librsvg2-dev
    ```
  - **Fedora**
    ```sh
    sudo dnf install webkit2gtk4.1-devel openssl-devel curl wget file libappindicator-gtk3-devel librsvg2-devel libxdo-devel
    sudo dnf group install "c-development"
    ```
  - **Arch**
    ```sh
    sudo pacman -S --needed webkit2gtk-4.1 base-devel curl wget file openssl appmenu-gtk-module libappindicator-gtk3 librsvg xdotool
    ```
  - **macOS / Windows:** see <https://v2.tauri.app/start/prerequisites/> (untested)

**2. Install and run**

```sh
npm install        # installs the Tauri CLI and CesiumJS, then copies Cesium into ui/cesium
npm run dev        # starts the app in development mode
npm run build      # release build plus installers in src-tauri/target/release/bundle/
```

On Linux, `npm run build` produces a `.deb`, an `.rpm` and an `.AppImage`. For just the binary, run `npm run tauri build -- --no-bundle`; it lands at `src-tauri/target/release/tremor`.

Run the Rust tests with:
```sh
cd src-tauri && cargo test
```

## Cesium ion token (optional, recommended)

USGS needs no key: its feeds and catalog are public. Without a token, Tremor uses keyless imagery from Esri and NASA GIBS. A free Cesium ion token adds **Cesium World Imagery** and **Cesium World Terrain**.

1. Sign up at <https://ion.cesium.com/signup>.
2. Under **Access Tokens**, create a token with only the `assets:read` scope. Leave every private scope off.
3. In Tremor, click **⚙ Settings**, paste the token, click **Test**, then **Save**.

The token is stored in `~/.config/io.github.c0pp3rdru1d.tremor/settings.json` with `0600` permissions. It is never part of the source code.

## How it fits together

```
ui/                    the window's contents (plain HTML/CSS/JS, no bundler)
  index.html
  app.js               globe, panels, alerts; calls Rust through window.__TAURI__
  style.css
  boot.js              tells Cesium where its files are
  cesium/              copied from node_modules by scripts/copy-cesium.mjs (git-ignored)
src-tauri/
  src/usgs.rs          USGS client: feeds, FDSN catalog search, event details, plate data
  src/settings.rs      settings file (token, home, alert thresholds)
  src/lib.rs           Tauri commands the UI can call
  tauri.conf.json      window, Content Security Policy, bundle settings
  capabilities/        plugin permissions for the window (opener, notifications)
```

| Rust command | Does |
|---|---|
| `fetch_feed(mag, span)` | Fetches a real-time summary feed. `mag` and `span` come from fixed allowlists. |
| `search_catalog(params)` | Runs an FDSN `count` first, then a `query` capped at 10,000 events. Dates, magnitudes, depths and the bounding box are range-checked. |
| `event_detail(id)` | Returns an event's ShakeMap image and nodal plane. The id must match `[A-Za-z0-9_-]{1,40}`. |
| `plate_boundaries()` | Downloads the PB2002 boundaries once, then serves them from the app's cache. |
| `get_settings` / `save_settings` | Reads and writes the settings file. Every value is checked and clamped first. |

All USGS traffic goes through Rust (`reqwest` with rustls), so the web view never talks to USGS directly. The CSP lets the web view reach only map-tile hosts and Cesium ion.

### Security notes

- The CSP allows `'unsafe-eval'` and `blob:` for scripts and workers. CesiumJS needs both: it compiles shaders at runtime and starts its workers from blob URLs.
- Web links open in your system browser; the app window never navigates away from its own pages.
- Text from USGS is HTML-escaped before display.

## Troubleshooting

- **Blank or white window on Linux:** try `WEBKIT_DISABLE_DMABUF_RENDERER=1 tremor` (or with `npm run dev`).
- **No imagery:** switch the imagery source in the toolbar, or use **Test** in Settings to check your token.
- **No notifications:** turn them on in Settings, then allow Tremor in your desktop's notification settings.

## Data and credits

- Earthquakes: **U.S. Geological Survey** real-time GeoJSON feeds and the ANSS Comprehensive Catalog (ComCat). Public domain; automatic solutions can be revised.
- Plate boundaries: Peter Bird (2002), *An updated digital model of plate boundaries*, via [fraxen/tectonicplates](https://github.com/fraxen/tectonicplates).
- Imagery: Cesium ion / Bing (with a token), Esri World Imagery, NASA GIBS (Blue Marble, VIIRS City Lights 2012), and CARTO / OpenStreetMap.

## License

<!-- Pick a license and add a LICENSE file, for example MIT: https://choosealicense.com/licenses/mit/ -->

## Author

Made by [c0pp3rdru1d](https://github.com/c0pp3rdru1d).
