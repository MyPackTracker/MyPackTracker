# My Pack Tracker

Track what's in your backpack: every pocket, dry bag and zip bag, what you're wearing, and how much it all weighs.

Open it at **https://mypacktracker.github.io/MyPackTracker/**

It's a single page (`index.html`) that keeps everything on your device and works offline once it's been opened.
On a phone, use **Add to Home Screen** (Safari) or **Install app** (Chrome) to use it like an app.

## Files
- `index.html` — the whole app
- `sw.js` — keeps a copy for offline use; bump `VERSION` whenever `index.html` changes so phones pick up the update
- `app.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — what the installed app looks like
