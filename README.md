# Open Shelf 🌿

A local-first personal care inventory and routine tracker. Use what you already own, see what is expiring, and keep reserves organized without uploading personal information.

**Русский:** Open Shelf — независимое приложение для учёта косметики, запасов и ухода. Данные сохраняются на устройстве. Интерфейс на русском и английском.

## What works in v0.1.0

- Inventory with active, reserve and finished statuses, categories, notes and dates.
- Morning and evening routines with configurable day intervals, completion history, and undo.
- Prioritize expiring products and suggest the next reserve in the same category, without automatically opening it.
- Search, filter, edit and delete. Backup export and validated JSON import.
- Bilingual responsive UI. No external fonts, trackers, accounts, API keys, or network calls for your data.
- Browser-based offline cache when served via HTTPS or localhost; the static app also opens directly from a folder.

**Getting started:** download this repository and open `index.html`. For a stable origin, offline caching and installation where supported, serve it locally:

```sh
python3 -m http.server 8080
```

Open http://localhost:8080. Go to Settings → Add examples to explore fictional data. Back up your inventory before switching browsers or clearing browser storage. Backup files contain personal inventory data: keep them private.

## Development

No runtime dependencies; plain HTML, CSS and JavaScript. Node.js is needed only for automated tests.

```sh
npm test
```

Core logic is in `core.js`; browser UI in `app.js`, styling in `styles.css`, offline shell in `sw.js`. No original private project code or live user data is included.

## Project scope

Open Shelf is a new independent project, not a medical adviser. Use expiry information printed on the product. It does not estimate cosmetic safety or recommend treatment. v0.1 has local device storage only: no sync, camera scanner, online catalogs or push notifications. Planned features and contributions can be discussed through issues in the repository. This repository starts with no claimed adoption metrics.

## Contributing

See CONTRIBUTING.md and SECURITY.md. Tests are included; add a regression case for behavior changes. Licensed under MIT.
