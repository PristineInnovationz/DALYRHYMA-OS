# DALYRHYMA v7.0 — Lifting Up the Name of Jesus

**Pristine Innovationz** | Standalone Progressive Web App (PWA)

## What's New in v7.0
- **Condensed Flat Structure (Only 2 Icons, Zero Subfolders):** Eliminated the nested `icons/` folder and condensed 8 icon files down to just **`icon-192.png`** and **`icon-512.png`** at the root right beside `index.html`. Dragging all files directly into GitHub works every time without broken paths.
- **Inline Artwork (Zero Broken Images):** The splash crest, sidebar lockup, mobile topbar crest, exports, and Quote Card Studio logo are embedded directly inside `index.html` so they load instantaneously on GitHub Pages, offline, and in print/Word exports.
- **Short Intro Loading Screen (~3 seconds):** Introduces DALYRHYMA with the gold DR crest, *"Lifting Up the Name of Jesus"*, a daily KJV Scripture, smooth progress bar, and a **Skip / Enter Home** button — transitioning straight to the new **Home Screen**. (Replay anytime from Settings.)
- **New Home Screen (Default Tab):** Time-of-day greeting, Word of the Day hero card (with Parallel Bible & Quote Card buttons), quick-launch sanctuary tiles, live offline Soaking Pad shortcut, and 6-Day Activation tracker.
- **Network-First Service Worker (`dalyrhyma-v7-shell`):** Clears stale v5/v6 caches and fetches fresh HTML & icons automatically whenever online.

## Deploy to GitHub Pages (3 Simple Steps)
1. Unzip and upload **all 7 files** in the root of your GitHub repository (if replacing v6, delete the old `icons/` folder so the repo stays clean).
2. Confirm **Settings → Pages → Build and deployment** is set to `Deploy from a branch`, `main`, `/ (root)`.
3. Wait ~60 seconds, then open your live `https://<username>.github.io/<repo>/` URL in Safari or Chrome and hard-refresh. If you pinned an older icon on iPhone, delete the old Home Screen icon and tap **Share → Add to Home Screen** again so iOS picks up `icon-192.png`.
