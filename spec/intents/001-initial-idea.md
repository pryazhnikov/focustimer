# Focus timer - Initial idea

This repo is about one-page site to run focus timer. You can think about it as a pomodoro timer analogue, but it's just a reference for context.

The idea:
- it should have two buttons: "Start" and "Stop"
- "Start" button is needed to start the time period
    - it should work if period is not started only
    - after period start the button should be blocked (as it's impossible to start already started period)
- "Stop button is needed to stop the period after start
    - It's disabled by deafult (as period is not started)
    - It's available when period was started by "Start" button
    - Click here stops the running period
- Period can be picked from the list of available ones
    - Let's use 5 minutes, 15 minutes, 30 minutes, 45 minutes and 60 minutes.
    - These periods should be shown as a list of available ones. 30 minutes is enabled by default (the middle one).
- Let's show the remaining time of active period as countdown timer.
- Ticking sound.
    - The critical requirement: during the working period start ticking sound.
    - This sound should be stopped after the finnish of the period. 
    - So, this sound is an indicator of active periods.
    - Optional: the end of period should call some other sound to highlight it.

## Technical restriction

- It should be a one page site.
- It should be possible to run it locally

