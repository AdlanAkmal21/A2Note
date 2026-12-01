# NoteFlow PWA

A clean, mobile-first bilingual (**English & Bahasa Melayu**) smart notes Progressive Web App built to replace messy chat logs and scattered notes—with zero backend maintenance.

## Features
- **10 Purpose-Built Categories**: `All`, `Unorganised`, `Work`, `Home`, `To Watch`, `Look Up`, `Ideas`, `Links`, `Food`, and `Vehicle`.
- **Hybrid Smart Organization**:
  - **On-Device Bilingual Rules**: Instantly classifies notes based on English & Malay keywords, URLs, and patterns—completely offline.
  - **Optional AI Organise**: Connect a Gemini API key in Settings to tidy messy brain-dumps, extract checklists, and auto-sort `Unorganised` notes on demand.
- **Rich Text, Interactive Checklists & Photo Attachments**: Format notes, tap checkboxes directly from the feed, and attach compressed photos stored offline in IndexedDB.
- **Threaded Follow-Ups**: Append timestamped updates under any note card instead of creating clutter.
- **Offline-First + Private GitHub Sync**: Stores everything locally in IndexedDB and syncs `data.json` to a private GitHub repository via Personal Access Token.

## Deploy to GitHub Pages
1. Create a new repository on GitHub (e.g., `NoteFlow`).
2. Upload all files from `NoteFlow-PWA.zip` (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) to the root of your repository.
3. Go to **Settings → Pages**, select **Deploy from a branch** (`main` / `/(root)`), and save.
4. Open your live GitHub Pages URL on your phone and tap **Add to Home Screen** (or **Install App**).

## Optional Setup (Inside App Settings)
- **GitHub Backup Sync**: Create a separate **private** GitHub repository (e.g., `noteflow-data`) and generate a Fine-Grained Personal Access Token with **Contents: Read and write** permission for that repo. Enter the details in **Settings → GitHub Sync**.
- **AI Organise**: Paste your Gemini API key in **Settings → AI Organise** to enable 1-tap AI tidying and auto-categorisation.
