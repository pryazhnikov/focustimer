# CLAUDE.md

Guidance for coding agents working in this repository.

## Project

One-page focus timer: pick a period (5-60 min), Start/Stop, a clock dial shows the remaining time, ticking sound while running, stats of finished/stopped periods. Single periods only, no Pomodoro breaks/cycles.

Hard constraints: single page, runs locally.

## Where things are

- `spec/intents/` - requirements as numbered Markdown files (`001-…`, `002-…`). New requirements arrive here. "Check requirements" = diff the intents against `app/`.
- `spec/decisions.md` - **system of record for all project decisions** (what and why, tagged with the intent number). Read it before changing behavior or look; update it after every change. Don't duplicate decisions in this file.
- `app/` - everything that is deployed; nothing else is published. Deploys run only when `app/` changes (`.github/workflows/pages.yml`).
  - `app/index.html` - the whole app: CSS tokens on `:root`, markup, one inline `<script>`.
  - `app/sw.js`, `app/manifest.webmanifest`, `app/icons/` - PWA (install + offline). **Bump `VERSION` in `app/sw.js` once per deploy that touches `app/`** (see PWA in `spec/decisions.md`), or installed apps keep the old version.
- Repo root (`README.md`, `LICENSE`, `spec/`, `screenshots/`, this file) is not deployed.

## Running

No build, no dependencies, no tests. Open `app/index.html` directly, or:

```sh
python3 -m http.server -d app   # then http://localhost:8000
```

Service worker needs http(s), so test PWA/offline via the server, not from disk. Icons: edit `app/icons/icon.svg`, then `rsvg-convert -w 192 -h 192 app/icons/icon.svg -o app/icons/icon-192.png` (same for 512).

Syntax check of the inline script:

```sh
sed -n '/<script>/,/<\/script>/p' app/index.html | sed '1d;$d' > /tmp/s.js && node --check /tmp/s.js
```

## Code map (`app/index.html` script)

- Dial: `buildDial()`, `sectorPath()`, `setSecondHand()`; `render()` updates digital readout, title, sector and hand together.
- Timer: `start()`, `stop()`, `finish()`, shared teardown `reset()`; `setRunning()` toggles controls and the header icon. State is `endsAt`.
- Sound: `getAudio()`, `startTicking()` / `scheduleTicks()` / `stopTicking()` via `tickBus`; `chime()` / `stopChime()` via `chimeBus`.
- Stats: `recordPeriod()`, `renderStats()`, `localStorage` key `focustimer.stats`.
- PWA: service worker registered at the end of the script, only over http(s). Vibration: `vibrate()`, `VIBRATE_PATTERN`, fired from `chime()`, cancelled in `stopChime()`.
- Theme: `#theme-toggle` sets `data-theme` on `<html>`; colors are `light-dark()` tokens.
