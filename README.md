# DALYRHYMA v10.0 — Lifting Up the Name of Jesus

**Pristine Innovationz** | Standalone Progressive Web App (PWA)

## What's New in v10.0 (Free / Non-Commercial API.Bible Starter Integration)
- **Good News Translation (GNT) & The Message (MSG) Parallel Support:**
  - Open **Settings (⚙)**, paste your free **API.Bible Starter** key (stored locally on your device, sent via `api-key` header — never hardcoded in HTML), and tap **↻ Connect & Auto-Detect GNT + MSG**.
  - Pulls your authorized English translations from `https://rest.api.bible/v1/bibles` (GNT/GNB, The Message, plus a 3rd copyrighted Bible if enabled in your dashboard) and adds toggle pills right beside `WEB`, `KJV`, `BBE`, `ASV`, and your offline Ethiopian Bible PDF Vault.
- **Built-In Starter Plan Compliance:**
  - **FUMS v3 Fair-Use Tracking:** Official `https://pkg.api.bible/fumsV3.min.js` loader reporting `meta.fumsToken` on passage views.
  - **30-Day Cache Refresh:** Cached API.Bible passages automatically expire and re-fetch after 30 days, with a manual **Force Refresh Cache** control.
  - **Visible Attribution & Copyright Modal:** Links directly to `https://api.bible` and renders exact IP holder copyright notices returned by API.Bible (including American Bible Society & NavPress/Tyndale House Ministries).
  - **Strict TTS / AI Guard:** Copyrighted API.Bible text is intentionally locked out of Gemini HD TTS and device TTS (`🔒 Licensed Text Only`), with a **Check Audio** button for `GET /v1/audio-bibles?bibleId=...`. Public-domain editions (`KJV`, `WEB`, `ASV`, `BBE`, and public-domain PDFs) keep full **Listen HD** narration.
  - **Local Call Meter:** Tracks monthly requests logged locally against the 5,000/month Starter limit.
- **All v8 & v9 Features Preserved:** Notes-above-Video layout, Ethiopian Bible PDF offline reader, Gemini 3.8 HD TTS, AI YouTube Transcribe & Summarize, and Universal Export Hub (`dalyrhyma-v10-shell`).
