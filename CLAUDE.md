# CLAUDE.md

Guidance for coding agents working in this repository.

## Project

One-page focus timer: pick a period (5-60 min), Start/Stop, a clock dial shows the remaining time, ticking sound while running, stats of finished/stopped periods. Single periods only, no Pomodoro breaks/cycles.

Hard constraints: single page, runs locally.

## Where things are

- `spec/intents/` - requirements as numbered Markdown files (`001-…`, `002-…`). New requirements arrive here. "Check requirements" = diff the intents against `index.html`.
- `spec/decisions.md` - **system of record for all project decisions** (what and why, tagged with the intent number). Read it before changing behavior or look; update it after every change. Don't duplicate decisions in this file.
- `index.html` - the whole app: CSS tokens on `:root`, markup, one inline `<script>`.

## Running

No build, no dependencies, no tests. Open `index.html` directly, or:

```sh
python3 -m http.server   # then http://localhost:8000
```

Syntax check of the inline script:

```sh
sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > /tmp/s.js && node --check /tmp/s.js
```

## Code map (`index.html` script)

- Dial: `buildDial()`, `sectorPath()`, `setSecondHand()`; `render()` updates digital readout, title, sector and hand together.
- Timer: `start()`, `stop()`, `finish()`, shared teardown `reset()`; `setRunning()` toggles controls and the header icon. State is `endsAt`.
- Sound: `getAudio()`, `startTicking()` / `scheduleTicks()` / `stopTicking()` via `tickBus`; `chime()` / `stopChime()` via `chimeBus`.
- Stats: `recordPeriod()`, `renderStats()`, `localStorage` key `focustimer.stats`.
- Theme: `#theme-toggle` sets `data-theme` on `<html>`; colors are `light-dark()` tokens.
