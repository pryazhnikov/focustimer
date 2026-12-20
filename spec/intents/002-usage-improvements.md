Let's make some small visual & audial improvements in the app.

## 1. Main header

The current "Focus Timer" is quite a small. Let's make it bigger (say 1.5rem instead of 1)

## 2. Watch face

There are a couple of fixes here:

1. The edge of the case is too close to numbers inside. Let's increase the radius a little (say 128 px instead of the current 124)
2. The edge of the case is too focused now. Let's make it less visible by using the same color as main header.
3. The similar thing with minute markers. Keep large one (with numbers) as is and change the color of small ones (without numbers) to the same color as main header.
4. Color perception problem (light schema only): I'm struggling by seeing a red seconds hand at green background. Colors for dark schema is fine, but for light one they are hard to use for my eyes.

## 3. Emoji

Let's add an empoji to header and page title.
I would like to use two interchangeabley:

- ⌛ for stopped timer
- ⏳ for working timer

It should help to understand the state and find a page in the browser

## 4. Dark / light schema switch

Add a switch button in top right corner of the page for switching between dark and light schema.

There is no much sense in it from rrea usage perspective, but it can be helpful for testing.

## 5. Stop signal

Current signal is okay, but it's quite short. I would prefer something longer.
The easiest thing to do there is just to use the same signal three times with tiny pauses between iterations.

## 6. Naive stats

Please add a stats for finished and stopped periods below "Start and "Stop" buttons.
No need in Pomodoro-like logic with pauses, it's just stats for the current logic.

Principles:
- Use the same width as period switch button for stats area.
- Add ✅ emoji there for each finished period
- Add ❌ emoji there for each stopped period.
- No need to add type of periods - just emojis
- Make them quite big (similar to the main header) with some spacing
- Add "Periods stats" header for the block and reset link (not button to reduce visual noise)