# BLEScoreboard Web

A web page that controls the [ESP32-S3 LED scoreboard](https://github.com/gerardoqm/scoreboard_BT_ESP32S3) over Bluetooth, straight from a browser. It is a companion to the [iOS / watchOS app](https://github.com/gerardoqm/BLEScoreboard) and the Android app, for any computer or phone that has Chrome or Edge.

**Open it:** https://gerardoqm.github.io/BLEScoreboard-Web/

## What it does

- **Simulated board:** an 80 x 40 LED panel on the page draws what the real board shows, with the firmware's own font and layout: clock, period, scores, scrolling team names, your colors, the start and goal alerts and the hundredths in the last minute. The expand button at its top right grows it to fill the browser window, with its own controls row underneath (Esc or the same button shrinks it back). It works with no board at all, in any browser (Safari and Firefox too). With a board linked it shows **Board in sync** when the board's own clock matches the page. **Turn the phone sideways** and the panel fills the screen with the controls in one row below, and the screen stays on, so the phone can be the scoreboard.
- **English and Spanish**, like the iOS app: it follows the browser's language, or pick one at the top. The panel texts change too (`1ST PERIOD` / `1ER TIEMPO`, `GOAL BY HOME` / `GOL DE LOCAL`, `FULL TIME` / `FIN DEL PARTIDO`).
- **The board mirrors the simulated board:** on every connection the page sends its colors, hidden elements, hundredths setting and color, and end-of-match text, sends empty team names as `HOME` / `AWAY` (`LOCAL` / `VISITA`), and clears goal pictures left by the phone app, so both show the same thing.
- Connects to a board with the browser's Bluetooth picker (Web Bluetooth).
- Scores, team names, period and number of periods, period length and brightness.
- Runs the match clock. When a period runs out it moves to the next one, ready to start, like the app.
- Announces game and period starts and goals on the panel.
- Sets the nine panel colors, hides or shows each element, and sets the hundredths-of-a-second ticker and its color.
- Renames the board.
- Shows the battery, the firmware version and the second board's battery.
- Reconnects by itself if the link drops. The clock keeps running on the page, and the board keeps counting on its own in the meantime.
- Works offline once opened, so it still loads at a field with no signal. It can be installed to the home screen.

Firmware updates, emoji pictures, the panel driver setting and linking a second board stay in the phone apps.

## Where it works

Web Bluetooth only exists in Chromium-based browsers:

| Platform | Browser |
| :--- | :--- |
| Android | Chrome, Edge, Samsung Internet |
| Windows, macOS, ChromeOS, Linux | Chrome, Edge, Opera |
| iPhone / iPad | Not in Safari or Chrome for iOS (the simulated board still works there). Use the [Bluefy](https://apps.apple.com/us/app/bluefy-web-ble-browser/id1492822055) browser, or the BLEScoreboard app |
| Firefox | Not supported |

The page has to be served over HTTPS (GitHub Pages does this) or from `localhost`.

## Bluetooth protocol

The page speaks the same protocol as the apps. The tables live in the [firmware README](https://github.com/gerardoqm/scoreboard_BT_ESP32S3#-bluetooth-le-protocol); keep `index.html` in sync with it and with `AdvancedBLEManager.swift`.

| Item | UUID |
| :--- | :--- |
| Service | `12345678-1234-1234-1234-123456789012` |
| State (read / write / notify) | `87654321-4321-4321-4321-210987654321` |
| Config (write / notify) | `87654321-4321-4321-4321-210987654322` |

Commands used: state packet (8 bytes + `home|away|ratio|label`), `0x01` / `0x02` rename, `0x03` colors, `0x04` alerts, `0x05` visibility, `0x06` / `0x0C` clear goal pictures, `0x08` end text, `0x0B` ticker, `0x0D` ticker color. The simulated board is a port of `PanelFrame` in the iOS app's `PanelColors.swift`; keep both in sync with the firmware's drawing code. Web Bluetooth allows one GATT operation at a time, so the page sends every write through a queue and only writes the latest state.

## Run it locally

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome. `localhost` counts as a secure origin, so Bluetooth works there too.

## Files

| File | Purpose |
| :--- | :--- |
| `index.html` | The whole page: layout, styles and Bluetooth logic |
| `sw.js` | Service worker that keeps a copy for offline use |
| `manifest.webmanifest`, `icon.svg` | Lets the page be installed as an app |

## Publishing

GitHub Pages serves the `main` branch from the repository root (**Settings → Pages → Deploy from a branch → `main` / `/ (root)`**). After a change to `index.html`, bump `CACHE` in `sw.js` so installed copies pick up the new version.
