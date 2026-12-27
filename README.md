# RA RGB — Quotex bookmark bot package

## Package contents

- `ra-rgb.js` — self-contained injected bot script. The supplied Devil emblem is embedded as Base64, so the floating bot does not depend on the separate image asset at runtime.
- `assets/ra-rgb-logo.jpg` — the same cropped supplied emblem, included as a standalone asset.
- `bookmarklet-template.txt` — short bookmarklet loader.
- `README.md` — deployment and setup instructions.

## Deploy to GitHub + Render Static Site

1. Extract this ZIP and upload the contents of the `ra_rgb_package` folder to the root of a GitHub repository.
2. In Render, create a **Static Site** connected to that repository.
3. Leave the build command empty and set the publish directory to `.` (repository root).
4. After deployment, verify that `https://YOUR-SITE.onrender.com/ra-rgb.js` loads.
5. Replace `YOUR-SITE.onrender.com` in `bookmarklet-template.txt` with your Render hostname.
6. Copy the complete one-line bookmarklet from that file into a new Chrome bookmark's URL field. Open Quotex and tap the bookmark to inject RA RGB.

Keep the JavaScript file at the repository root. The logo is embedded in `ra-rgb.js`; the `assets` copy is provided as a separate project asset as requested.

## Preserved configuration

- Bot name: `RA RGB`
- Client-side access key: `RA@@10478YAHKTRNOQX`
- Signal mode: local random test simulation (no API endpoint or network request)
- Dark glass / neon visual theme and access gateway are retained.

**Security note:** the access key is present in client-side JavaScript. Anyone who can load or inspect that script can discover it. This is a client-side access gate only, not secure server-side authentication.

## Updated behavior

- The RA RGB logo stays static; no analysis animation is rendered inside the logo.
- Clicking the unlocked logo starts a full-screen, transparent analysis animation. The trading chart remains visible underneath.
- The analysis overlay includes subtle scan lines, laser sweeps, a loading status, and a two-second countdown.
- After analysis, one candle appears exactly at the center of the screen: red for random PUT/DOWN or green for random CALL/UP.
- The candle remains visible for four seconds, then disappears automatically.
- Signal direction is randomly generated in the browser for UI testing only. No API request, fetch, or XMLHttpRequest is used.
- Timeframe choices remain selectable UI controls; the random direction is not based on live market data or the selected timeframe.
- The script does not automatically click BUY/SELL controls or execute trades.

## Compatibility and limitations

- The interface uses pointer events and touch-action controls for Android Chrome. The logo is circular, and the timeframe selector is directly below it in a single horizontal row within the same draggable parent. Analysis lines, countdown, and result are clipped inside the circular logo only; they do not cover the trading chart.
- The script does not change the Quotex chart, page theme, account, or actual market timeframe.
- The six-second duration is enforced by a monotonic elapsed-time check; browser scheduling can still introduce a few milliseconds of display/rendering variance.
- Random outputs are for interface testing only and do not represent live market analysis or reliable trading signals.
- This is a visual analysis interface, not a guarantee of signal accuracy or trading performance.

## Validation

The updated JavaScript was checked with Node.js syntax validation (`node --check`). Browser-side behavior still depends on the target Quotex page, Android Chrome version, and API availability; test it on a demo account before relying on it.
