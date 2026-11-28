# SubDeck

Mobile-first AI Mode + NotebookLM hybrid. Single-file HTML PWA.

**Live:** https://subdeck-app.vercel.app

Open it in Safari on iPhone, tap Share, then Add to Home Screen.

Your Gemini API key, lockers and sources are stored only in your browser on that device (localStorage and IndexedDB). Nothing private lives in this repo.

## Files

- `index.html`: the whole app
- `manifest.json`, `icon-*.png`: Home Screen install
- `sw.js`: offline shell (caches the app and its CDN libraries; never touches the Gemini API or your data)

Hosted on Vercel, deployed from `main`.
