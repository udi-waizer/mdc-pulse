# MDC Pulse — Phoenix Campus

A live telemetry dashboard for an AI modular data center (MDC). All data is **simulated in the browser**; there is no backend.

**What's in it:** Site PUE and seven cooling/power gauges, infrastructure tiles (IT blocks, racks, water makeup, dry coolers, UPS), system status, a live alerts tracker, three trend charts with 24h/18h/12h/6h/Now views, a detail view for every panel, a 12-campus switcher with local time, and a zoomable global campus map.

## Responsive layout

| Window width | Layout |
|---|---|
| ≥ 900 px (laptops, desktops, wall screens) | Full desktop dashboard (designed at 2000 × 1220), scaled to fit the window |
| < 900 px (phones, small tablets) | Single-column mobile layout (designed at 390 px), scaled to the screen width; detail views and the map open as bottom sheets |

The layout switches automatically when the window is resized.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `mdc-pulse`).
2. Upload the **contents** of this folder to the repository root (`index.html`, `assets/`, `.nojekyll`, `README.md`). The `.nojekyll` file is hidden on macOS — make sure it's included, or create it in GitHub with **Add file → Create new file**.
   - Or from a terminal:
     ```bash
     git init
     git add .
     git commit -m "MDC Pulse dashboard"
     git branch -M main
     git remote add origin https://github.com/<your-user>/mdc-pulse.git
     git push -u origin main
     ```
3. In the repository, open **Settings → Pages**, set **Source: Deploy from a branch**, **Branch: `main` / `(root)`**, and save.
4. After a minute the site is live at `https://<your-user>.github.io/mdc-pulse/`.

## Run locally

Any static server works, for example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

(Opening `index.html` directly from disk also works in most browsers.)

## Project structure

```
index.html              Dashboard markup (<template id="dc-template">) and logic (<script type="text/x-dc" id="dc-logic">)
assets/dc-lite.js       Tiny template runtime that renders the markup with the logic class
assets/vendor/          Preact 10 (MIT) — see preact-LICENSE.txt
.nojekyll               Tells GitHub Pages to serve files as-is
```

## Notes

- Fonts (Saira) load from Google Fonts; everything else is self-contained.
- Honors `prefers-reduced-motion`: animations stop, the clock still ticks.
