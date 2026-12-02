# NoteFlow PWA

A personal, mobile-first bilingual (**English & Bahasa Melayu**) smart notes Progressive Web App styled to match **Adlan & Azfa’s Funds**—featuring Adlan’s Blue accent theme, Light & Dark modes, `localStorage` persistence, and automatic sync to `AdlanAkmal21/NoteFlow-Data`.

## Features
- **Personal Adlan Blue & Dark Mode Styling**: Matches *Adlan & Azfa’s Funds* with `Inter` typography, frosted 3-row sticky header, kawaii sky-blue notepad mascot, rounded `20px` cards, staggered card-rise animations, and bottom-sheet modals.
- **10 Purpose-Built Categories**: `All`, `Unorganised`, `Work`, `Home`, `To Watch`, `Look Up`, `Ideas`, `Links`, `Food`, and `Vehicle`.
- **Instant `localStorage` + Private GitHub Sync**: Saves every note immediately in `localStorage` (`noteflow_local_snapshot_v1`) and auto-syncs `data.json` with `AdlanAkmal21/NoteFlow-Data` using just your Fine-Grained Access Token.
- **Hybrid Smart Organization**:
  - **On-Device Bilingual Rules**: Instantly classifies notes based on English & Malay keywords, URLs, and patterns—completely offline.
  - **Optional AI Organise**: Connect a Gemini API key in Settings to tidy messy brain-dumps, extract checklists, and auto-sort `Unorganised` notes on demand.
- **Rich Text, Interactive Checklists, Photos & Threaded Follow-Ups**: Format notes, tap checkboxes directly from the feed, attach compressed photos, and append timestamped updates under any card.

## Deploy to GitHub Pages
1. Upload all 6 files from `NoteFlow-PWA-v2.zip` (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) to the root of `AdlanAkmal21/noteflow`.
2. Open your live GitHub Pages URL, tap the **Settings (⚙️)** icon, paste your GitHub Fine-Grained Access Token, and tap **Save & Sync Now**.
