# Typeset — Book Mockup Configurator

A browser tool where authors tweak ebook typography (fonts, sizes, spacing, section styles), preview a live book mockup, and export a **settings JSON**. The JSON is the source of truth — downstream scripts convert it to ePUB CSS, docx, etc.

**Live demo:** https://pedronavf.github.io/typeset/ *(once GitHub Pages is enabled)*

## Running locally

No build step, no dependencies to install — it's a static app.

```sh
# from the repo root
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

Notes:
- Serve over HTTP — opening the `.dc.html` file directly from disk (`file://`) won't work.
- `support.js` is the runtime and must sit next to the HTML files.
- Internet access is needed for Google Fonts (curated fonts and user-loaded ones); offline, the app runs with fallback fonts.
- All user data (presets, settings, theme, history) is stored in the browser's localStorage. No backend.

## Hosting on GitHub Pages

1. Repo → **Settings → Pages** → Source: *Deploy from a branch* → branch `main`, folder `/ (root)`.
2. Wait for the deploy, then visit `https://pedronavf.github.io/typeset/`.

`index.html` redirects to the current version of the app.

## Files

| File | Purpose |
| --- | --- |
| `Book Mockup Configurator v2.dc.html` | **Current app** — work happens here |
| `Book Mockup Configurator.dc.html` | v1, kept for reference |
| `support.js` | Runtime required by the HTML files |
| `index.html` | Redirect to v2 (for GitHub Pages) |
| `TASKS.md` | To Do / Backlog / Feedback tracking |
| `CLAUDE.md` | Design notes and key decisions |
| `uploads/ebook_mockup_concept.md` | Original spec |

## Exported JSON

The **Export JSON** button downloads `{app: "typeset", schemaVersion: 2, project, basePreset, exportedAt, settings}`. **Load JSON** restores a previous export (validates `app === "typeset"` and merges over defaults).
