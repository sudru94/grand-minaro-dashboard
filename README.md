# Grand Minaro — Marketing dashboard

Version 2.3 adds a **Content** section fed by the Grand Minaro Content Tracker sheet: what is
waiting for management approval (with days waiting), a six-step content pipeline, the full
content list with type filters, upcoming shoots, and the team. It sits at the top of the page,
first in the sidebar, with a badge counting anything waiting for approval. Approvals happen in
the sheet; the dashboard follows.

Version 2.2 added a light layout, compact performance charts, an explicit monthly chart
readout, labeled exports, and keyboard/touch chart exploration.

A light single-page dashboard for Grand Minaro Resort's Meta (Facebook &
Instagram) advertising. It reads **live data from a published Google Sheet** at runtime,
caches the last successful sync in `localStorage` for instant repeat loads, and falls back
to a baked snapshot (`src/gm-data.js`) if the sheet is unreachable.

**Live:** https://grand-minaro-dashboard.vercel.app

## Stack
Vite 8 + React 19 (production build). Data layer (`src/gm-source.js`) fetches the Google
Sheet via the CORS-enabled gviz CSV endpoint, auto-discovering months from the Monthly
Summary tab — new month tabs appear on the dashboard with no code change.

## Develop

```bash
npm install
npm run dev        # dev server on :3002
npm run build      # production bundle -> dist/
npm run preview    # serve the production bundle on :3002
```

## Refresh the offline fallback snapshot

```bash
npm run refresh-snapshot   # regenerates src/gm-data.js from the live sheet
```

## Deploy
Pushes to `main` auto-deploy via the Vercel Git integration (framework: Vite).
Security headers (CSP, HSTS, anti-clickjacking, etc.) are set in `vercel.json`.

## Files
- `index.html` — entry + meta/OG tags
- `src/App.jsx` — section sidebar, toolbar, title + period picker, KPI tiles, layout, live-sync wiring
- `src/gm-charts.jsx` / `gm-highlights.jsx` / `gm-insights.jsx` / `gm-table.jsx` / `gm-core.jsx` — components
- `src/gm-source.js` — live Google Sheets fetch, CSV parsing, localStorage cache
- `src/gm-data.js` — baked offline fallback snapshot (regenerable)
- `src/gm-content-source.js` — Content Tracker sheet fetch, label/stage mapping, localStorage cache
- `src/gm-content.jsx` — Content section: approval panel, pipeline, content list, shoots, team
- `src/gm-content-data.js` — baked Content Tracker fallback (raw rows, regenerable)

### Content Tracker labels
Planner labels are split into **type** (Reels, Flyer, category23 → Photo), **team member**
(`STAFF` list) and **topic**. Unnamed Planner labels are mapped in `TOPIC_LABELS`
(category21 → Day Out, category14/22 → Food & Dining, category17 → Engagement,
category9 → Homecoming). Rename a label in Planner and the new name shows as-is; add a new
team member to `STAFF` in `src/gm-content-source.js`. "Days waiting" is counted from Start Date.
- `src/styles.css` — all styling: colour tokens, layout, components, responsive, print and
  accessibility rules (reduced motion, reduced transparency, increased contrast). Motion is
  limited to hover/press feedback, the segmented-control thumb, the refresh spinner and the
  loading pulse. The sticky toolbar and sidebar use a light blur; the export menu and chart
  tooltip use a near-opaque panel.
- `public/` — favicons + social link-preview card
- `assets/` — brand monogram + lockup
- `scripts/refresh-snapshot.mjs` — snapshot regenerator

The page uses white cards on a light gray background, system fonts, blue action controls and
gold brand accents. On phones the sidebar becomes
compact section navigation. Section links follow scrolling, a skip link supports keyboard
navigation, and printed reports omit workspace navigation. The interface stays light
regardless of the device's preferred color scheme.

## Data
Currency LKR. Conversions = WhatsApp/Messenger chats started. No purchase pixel → no ROAS.
The current calendar month renders as a hatched **MTD** column on the monthly bar chart.
