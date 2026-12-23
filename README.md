# DALYRHYMA v9.0 — Lifting Up the Name of Jesus

**Pristine Innovationz** | Standalone Progressive Web App (PWA)

## What's New in v9.0
- **Ethiopian Bible PDF Upload & Offline Reader (Bible Tab):** Upload your Ethiopian Bible PDF (or `.txt`/`.md`) once — parsed client-side via PDF.js (`3.11.174`), saved offline inside IndexedDB with automatic book/chapter jump detection (keeping *1–3 Meqabyan* distinct from *1–2 Maccabees*), full-text search, adjustable font size, and page bookmark resume.
- **YouVersion-Style HD Audio TTS (Gemini 3.8 TTS):**
  - Sticky HD audio dock inside the **Bible** tab plus **Listen HD** buttons on every Parallel Bible verse card.
  - Powered directly by your **Google Gemini API Key** (`x-goog-api-key` header) using **`gemini-3.8-flash-tts`** (studio fidelity) or **`gemini-3.8-flash-lite-tts`** (fast/value), curated prebuilt voices (`Gacrux`, `Sulafat`, `Charon`, `Orus`, `Kore`, `Achernar`, `Enceladus`, etc.), `speech_metadata.style` narration presets, **Skip Verse Numbers**, **Narrator Pauses**, automatic background chunk prefetch, auto-advance to the next page, **Download `.wav`**, and a free offline Device Voice fallback.
- **Gemini AI YouTube Sermon Transcription & Summarization (Sermon Studio):**
  - Non-blocking **`✦ AI Transcribe & Summarize`** button right beneath the YouTube URL bar calls `gemini-3.8-flash` (or `gemini-3.5-flash-lite`) directly on public YouTube sermons **while Notes stay above the video so you can keep typing simultaneously**.
  - Strictly separates **AI Summary** (Executive Summary, Key Takeaways, clickable Scriptures, Action Steps with one-tap send to the 6-Day Activation Loop) from the **Verbatim Timestamped Transcript**.
  - Fallback **`⚡ Summarize Transcript/Notes`** works for Private/Unlisted videos, live mic captures, or pasted transcripts.
- **Upgraded Universal Export Hub:** Checkboxes to include **My Sermon Notes**, **AI Summary & Takeaways**, and **Full Transcript** across **PDF Study Guide**, **Google Docs (rich HTML clipboard)**, **Microsoft Word (`.doc`)**, and **Markdown (`.md`)**.
- **Flat 7-File Root Package Retained:** Only `icon-192.png` and `icon-512.png` at root (zero subfolders), inline DR crest, ~3s intro screen, Home Sanctuary, Notes-above-Video, and `dalyrhyma-v9-shell` Service Worker.
