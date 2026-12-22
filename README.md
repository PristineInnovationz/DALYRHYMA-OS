# DALYRHYMA v8.0 — Lifting Up the Name of Jesus

**Pristine Innovationz** | Standalone Progressive Web App (PWA)

## What's New in v8.0
- **Notes Above YouTube Video (Sermon Studio & Daily Altar Stage 3):**
  - The **Sermon Notes Composer** now sits directly above the **YouTube Message** player with a single-line tag strip, timestamp badge, `+ Add Note` button, and a quick **🎙️ Mic** toggle so you can see the video and take notes (or transcribe live) at the same time.
  - **Saved Notes** sit cleanly below the video with a live note count badge so growing your sermon notes never pushes the YouTube player off-screen.
  - **Daily Altar — Step 03 (Devotion):** Moved **Devotion Notes & Rhema** directly above the **Devotion Video** player to match the same workflow.
- **Flat 7-File Structure Retained:** Only `icon-192.png` and `icon-512.png` at the root (zero subfolders), inline crest artwork inside `index.html`, ~3-second Jesus-centered intro loading screen, Sanctuary Home Screen, and network-first Service Worker (`dalyrhyma-v8-shell`).

## Deploy to GitHub Pages
1. Unzip and upload **all 7 files** directly into the root of your GitHub repository, replacing v7.
2. Confirm **Settings → Pages → Build and deployment** points to `Deploy from a branch`, `main`, `/ (root)`.
3. Wait ~60 seconds, then hard-refresh your live `https://<username>.github.io/<repo>/` URL.
