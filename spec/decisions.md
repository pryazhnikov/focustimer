# Main Project Decisions

Use this file to keep trackof all important decisions regarding the project.

The idea here is to have multiple specifications in `intents/` dir. Each of them explains an aspect of the app and they are up to date at the moment of adding. This file should be up to date after making any changes.

It's the main source of truth for the project "meta data".

***

## Platform

- Single `index.html`, no build, no dependencies; works opened from disk or via any static server. (001)
- Sounds are synthesized with Web Audio — no audio files to ship. (001)

## Timer

- Periods: 5, 15, 30, 45, 60 minutes; 30 selected by default. (001)
- Start is disabled while running, Stop only enabled while running; period list is locked while running. (001)
- Remaining time is computed from an end timestamp (`endsAt - now`), not a decremented counter, so background tabs stay accurate. (001)
- Stop and natural finish share one teardown path; one function owns the enabled/disabled state of controls. (001)

## Clock face

- The clock dial is the primary UI: a 60-minute dial where a sector shows remaining minutes and a second hand steps once per second. Digital `MM:SS` is secondary. (001)
- Max period is 60 minutes, so dial minutes = remaining minutes; no scaling. (001)
- Second hand angle is cumulative (`elapsedSec * 6`), never modulo 360, so the CSS transition never spins it backwards at 12. (001)
- Case radius 128 (was 124) to give the numbers room. (002)
- Case rim and minor (unnumbered) minute marks use the header color (`--muted`) to stay in the background; major marks keep `--face-rim`. In the dark scheme this makes rim/minor marks lighter than before — accepted as specified. (002)
- Light scheme: sector and second hand must differ in lightness, not only hue (red on green is hard to read). Light sector `#8cc7a4` + dark-red hand `#a31f1f`. Dark scheme colors unchanged. (002)

## Header & title

- Header is 1.5rem. (002)
- State emoji in header and tab title: ⌛ stopped, ⏳ running. Running title also shows the countdown: `⏳ 29:53 · Focus Timer`. (002)

## Theme

- Colors are defined once per token with CSS `light-dark()`; scheme follows the system by default. (002)
- Theme switch button in the top-right corner overrides the system scheme. It is a testing aid, so the choice is not persisted — reload returns to the system scheme. (002)

## Sound

- Ticking during an active period is the critical audio requirement: alternating tick/tock clicks on whole seconds, matching the second hand. (001)
- Tick/tock are bandpass-filtered noise bursts (3000 / 2100 Hz), like a pendulum escapement. (001)
- Ticks are scheduled on the audio clock with a ~1.5s lookahead, so they stay steady when background tabs throttle timers. (001)
- The `AudioContext` is created/resumed inside the Start click, so browsers allow playback. (001)
- The end-of-period signal is optional per spec; ticking is not. (001)
- End-of-period signal: the 3-note chime played 3 times with a 0.2s pause (~4.6s total). (002)
- Every scheduled sound goes through its own gain "bus" (`tickBus`, `chimeBus`) so it can be silenced instantly; starting a new period cuts off a playing chime. (002)

## Stats

- Stats only log the existing single-period flow. No Pomodoro logic (breaks, cycles, long pauses). (002)
- Below Start/Stop: one emoji per ended period, in order — ✅ finished, ❌ stopped. No period lengths shown. (002)
- Block width matches the period list; emojis at header size (1.5rem), wrapping onto new lines. (002)
- Block header "Periods stats" with a "reset" action styled as a link (semantically a `<button>` for keyboard/screen readers). Reset is hidden while the list is empty; empty state reads "None yet". (002)
- Header and empty state must look different: header is a section label in the main header style (uppercase, tracked, bold, 0.75rem); empty state is a faint italic placeholder. (002)
- Stats persist in `localStorage` (`focustimer.stats`) so a reload keeps them; reset clears them. No confirmation on reset. (002)
