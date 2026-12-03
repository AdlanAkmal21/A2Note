# A2Note

Bilingual (**English & Bahasa Melayu**) smart personal notes Progressive Web App for Adlan & Azfa—part of the unified **A2** app suite alongside **A2Finance**.

## Features
- **Unified A2 Design**: Matches **A2Finance** with `Inter` typography, frosted 3-row sticky header, **Adlan (Blue)** & **Azfa (Pink)** accent themes, one-tap **Dark Mode**, rounded `20px` cards, and bottom-sheet drawers.
- **10 Purpose-Built Categories**: `All`, `Unorganised`, `Work`, `Home`, `To Watch`, `Look Up`, `Ideas`, `Links`, `Food`, and `Vehicle`.
- **Hybrid Smart Organization**:
  - **On-Device Bilingual Rules**: Instantly classifies notes using English & Malay keywords, URLs, and patterns—100% offline.
  - **Optional AI Organise**: Connect a Gemini API key in Settings to tidy messy notes, extract checklists, and auto-sort `Unorganised` notes.
- **Rich Text, Interactive Checklists, Photo Attachments & Threaded Follow-Ups**: Tap checkboxes directly in the feed, attach compressed photos, and append timestamped follow-ups.
- **Offline-First + Private GitHub Sync**: Stores notes locally in IndexedDB and syncs `data.json` to a private GitHub repository via Personal Access Token.

## Deploy to GitHub Pages
1. Rename your `adlanakmal21/noteflow` repository to `adlanakmal21/a2note` (or create `adlanakmal21/a2note`).
2. Upload all files from `A2Note-PWA.zip` (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) to the root of the repository.
3. Open `https://adlanakmal21.github.io/a2note/` on your phone, remove the old **NoteFlow** home-screen shortcut, and tap **Add to Home Screen** / **Install App**.
