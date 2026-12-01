# Neon Serpent

A neon arcade take on Snake: swipe or D-pad controls, power-ups (Slow-mo, Ghost, 2× score, Shrink), obstacles that spawn as you score, and speed that rises as you grow. Installable as a PWA and playable offline after the first visit.

## Run locally

It's a static site with no build step. Serve the folder over HTTP (service workers don't run from `file://`):

```sh
npx serve .
# or
python3 -m http.server 8080
```

## Deploy to Vercel

Import the repo in Vercel and keep the defaults: Framework Preset **Other**, no build command, output directory = repo root. `vercel.json` sets the right headers for the service worker and manifest.

Or from the CLI: `npx vercel --prod`.

## Install

- **Android / desktop Chrome or Edge:** tap **Install app** on the start screen, or use the browser's install icon.
- **iPhone / iPad:** Safari → Share → **Add to Home Screen**.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The game (HTML, CSS, JS in one file) |
| `manifest.webmanifest` | PWA metadata and icons |
| `sw.js` | Service worker for offline play |
| `icons/` | App icon (SVG source + PNG sizes, incl. maskable and Apple touch) |
| `vercel.json` | Vercel headers config |

When you change the game, bump `VERSION` in `sw.js` so installed copies pick up the update.
