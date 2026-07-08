# Book Mockup Configurator ("Typeset")

A tool where authors tweak ebook typography styles, preview them live, and export a **settings JSON** the project owner uses to produce the actual ebook. The JSON is the **source of truth**; separate Python scripts (not built here) will convert it to ePUB CSS, docx, etc.

## Files
- `Book Mockup Configurator v2.dc.html` — **current version, work here**
- `Book Mockup Configurator.dc.html` — v1, kept for reference; don't edit
- `uploads/ebook_mockup_concept.md` — user's spec (has [DISCUSS]/[LATER] tags)

## Key decisions
- Presets: 4 categories (Fiction, Non-Fiction, Children's, Fantasy) × 3 built-in + user-saved presets (localStorage `bookmock.v2.userPresets`). Preset thumbnails are rendered live from the preset's settings, not images.
- 7 global font slots (title, body, header, header2, mono, hand, flourish) + user can load any Google Font by name (persisted in `bookmock.v2.customFonts`).
- Sections: Front Matter / Body / Back Matter groups in left nav rail; [+] edit mode toggles visibility (grayed = hidden). More sections (Foreword, Epilogue, Endnotes…) to be added later.
- Dinkus style exports `keepWithNext: true`. Dinkus modes: as-is / custom text / flourish char / line.
- State persisted in localStorage `bookmock.v2.state`.
- Status bar at bottom shows contextual hints; key names styled as keycaps (Esc, Enter work).
- Panel can be hidden («); zoom is a tweak prop (`previewZoom`); accent color is a tweak prop.
- UI chrome colors are CSS variables on `body` (light values) + `body[data-theme="dark"]` overrides. Template AND JS fully migrated to var(--x). Careful: `#FFFFFF` / `#1F1E24` in JS are *paper colors* (data, not chrome) — never bulk-replace them.
- Theme: Light/Dark/Auto seg in header, persisted `bookmock.v2.theme`, `document.body.dataset.theme`, matchMedia listener for Auto.
- Project name input in header → `project` field in exported JSON.
- Export JSON: `{app:'typeset', schemaVersion:2, appVersion:'2.1', project, basePreset, exportedAt, settings}` (dinkus gets `keepWithNext:true` on export only). Load JSON button validates `app==='typeset'`, deep-merges into BASE, auto-loads non-curated Google Fonts.
- History: debounced (1.5s) snapshots in `bookmock.v2.history`, max 20, dedup vs last; History dialog restores (marks dirty).
- Scroll spy highlights current section in nav rail; status bar right shows current section · project/preset · saved state.

## Task tracking
All To Do / Backlog / Feedback items live in `TASKS.md` — keep it updated every session (add feedback as it arrives, check off done items).

## Style of the tool UI
Warm bookish palette (cream/ink), Work Sans for chrome, Spectral for wordmark "Typeset". Sample text: Alice in Wonderland.
