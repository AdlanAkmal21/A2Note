# NoteFlow PWA

A clean, mobile-first bilingual (**English & Bahasa Melayu**) smart notes Progressive Web App styled to match **Adlan & Azfa’s Funds**—complete with **Adlan Blue**, **Azfa Pink**, and **Dark Mode** themes, cute kawaii mascot branding, and zero backend maintenance.

## Features
- **Unified Visual Design**: Matches *Adlan & Azfa’s Funds* with `Inter` typography, frosted 3-row sticky header, dual **Adlan (Blue) / Azfa (Pink)** accent themes, one-tap **Dark Mode**, rounded `20px` cards, staggered card-rise animations, and bottom-sheet drawers.
- **10 Purpose-Built Categories**: `All`, `Unorganised`, `Work`, `Home`, `To Watch`, `Look Up`, `Ideas`, `Links`, `Food`, and `Vehicle`.
- **Hybrid Smart Organization**:
  - **On-Device Bilingual Rules**: Instantly classifies notes based on English & Malay keywords, URLs, and patterns—completely offline.
  - **Optional AI Organise**: Connect a Gemini API key in Settings to tidy messy brain-dumps, extract checklists, and auto-sort `Unorganised` notes on demand.
- **Rich Text, Interactive Checklists & Photo Attachments**: Format notes, tap checkboxes directly from the feed, and attach compressed photos stored offline in IndexedDB.
- **Threaded Follow-Ups**: Append timestamped updates under any note card instead of creating clutter.
- **Offline-First + Private GitHub Sync**: Stores everything locally in IndexedDB and syncs `data.json` to a private GitHub repository via Personal Access Token.

## Deploy to GitHub Pages
1. Upload all files from `NoteFlow-PWA.zip` (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) to the root of your `adlanakmal21/noteflow` GitHub repository.
2. Go to **Settings → Pages**, select **Deploy from a branch** (`main` / `/(root)`), and save.
3. Open your live GitHub Pages URL on your phone (do a hard refresh if you visited an older build) and tap **Add to Home Screen** / **Install App**.
