# PWA integration

Let's make this page a progressive web app.

All I want is to install it at my Android phone from this page. I don't care about distribution via stores, doing it via web browser should be fine.

Additional details:
- The page is served via GitHub Pages, so we have a place to host the page with HTTPS
- It's okay to add more files beyond index.html for the PWA
- Use an equivalent of ⏳ emoji as a logo of the app
- Implement it using cache-first approach
- Ignore screen lock problem for now.
- Add vibrations to period final signals
- Updates: version string in sw.js, bumped on every change of cached files; new version applies on next app launch, no UI
- Ignore iOS for now (can be added later)
- Opening index.html from disk must keep working (PWA features only when served)