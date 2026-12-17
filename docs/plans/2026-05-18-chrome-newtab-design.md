---
title: Chrome New Tab — Multi-Timezone Visualizer (Design)
created: 2026-05-18
updated: 2026-05-18
status: planned
next-action: Write implementation plan
type: design
tags: [side-projects, chrome-extension, timezones]
---

# Chrome New Tab — Multi-Timezone Visualizer

## Purpose

A Chrome new-tab extension whose sole job is a beautiful, instantly readable
simultaneous view of Sean's working timezones. No tasks, no links, no search —
just time, done well. Replaces the default new tab every time it opens.

## Scope

**In (v1):**

- Static Manifest V3 extension overriding `chrome://newtab`.
- Zero permissions, no native bridge, no network calls.
- Zones: local + SF/LA, London, Berlin, Singapore, Beijing, Sydney.
- Three switchable visualizations of the same live time model.
- Segmented toggle (Timeline / Digits / Dials); selected view persisted.
- Shared day-part color semantics across all views.

**Out (v1):**

- Adding/removing/reordering zones from the UI (edit `config.js` by hand).
- Theming UI, settings page, cross-machine sync.
- Anything beyond visualizing these timezones (no tasks, links, search,
  weather, bookmarks, history).

## Architecture

Pure client-side extension page. No background service worker logic required
beyond what MV3 mandates; all rendering happens in the new-tab page.

```
Chrome new tab
  manifest.json  (chrome_url_overrides.newtab → newtab.html)
  newtab.html / newtab.css / newtab.js
  config.js      (zone list: label + IANA tz string + order)
  views/
    timeline.js  (stacked 24h day/night bars + shared NOW line)
    digits.js    (big color-coded time stack)
    dials.js     (radial concentric dials)
```

- **Time model**: one source of truth — for each configured zone, compute
  current local time via `Intl.DateTimeFormat` with the zone's IANA `timeZone`.
  Recomputed on a tick (1s for animated views, coalesced to 1/min for digits).
- **View switching**: a renderer interface (`render(model, container)`); toggle
  swaps the active renderer. Selected view stored in `localStorage`
  (no `storage` permission needed on an extension page).
- **Color semantics** (shared): map local hour → day-part bucket
  (asleep / morning / work / evening / night) → shared palette, so switching
  views stays coherent.

## Views

1. **Timeline (default)** — each zone is a horizontal 24h bar with a smooth
   night→dawn→day→dusk gradient; one vertical NOW line crosses all rows.
   Optimized for "who is asleep / working / free" at a glance.
2. **Digits** — large times stacked vertically, each row tinted + iconed by
   day-part. Calm, minimal, state-from-color.
3. **Dials** — one circular face, each zone a ring with a now-hand and a
   shaded day/night arc. Most distinctive; least scannable.

## Data Flow

1. Page loads → read `config.js` zone list + persisted view from `localStorage`.
2. Build time model for all zones.
3. Render active view; start tick (rAF/interval) to keep it live.
4. Toggle interaction → persist choice → re-render with new renderer.

No async, no fetch, no failure modes beyond a missing/invalid tz string in
`config.js` (fall back to skipping that row + console warn).

## Testing

- Manual: load unpacked via `chrome://extensions`, verify all three views,
  toggle persistence across new tabs, correct offsets vs a known reference.
- Logic: pure time-model functions (hour→day-part, tz formatting) unit-testable
  in isolation without Chrome.

## Code Location

`~/code/projects/solstice/` (not in `~/cortex`, which is knowledge only).

## Decisions / Rationale

- Started larger (Things Today via native messaging, intention, quick links);
  deliberately collapsed to a single-purpose timezone visualizer for focus.
- Native messaging / Things bridge dropped entirely with the scope cut.
- **Pivoted again (same day):** dropped the 3-view toggle. The product is now
  a single muted/modern page (reference-screenshot driven): big local clock →
  per-zone cards with day-part-banded progress bars → 24h banded timeline →
  color key. Digits/Dials/old-Timeline views deleted (in git history).
- **Day/night is real, computed offline.** Sunrise/sunset via NOAA solar
  formula from per-zone `lat`/`lon` in `config.js` (no network, season-
  correct, verified ~1–2 min accuracy vs almanac). Bands: Night /
  Dawn (sunrise–9am) / Work (fixed 9am–5pm) / Evening (5pm–sunset),
  first-match precedence, deterministic in winter edge cases.
- Zones are `{ label, tz, lat, lon }` — engine is fully general, so any
  user-added city works.
- **Add/remove cities shipped 2026-05-18:** Edit-mode toggle → per-card ×
  + add-city search over a bundled `cities.js` dataset; zones persist in
  `localStorage` (`config.js` = first-run seed; local zone pinned). The
  earlier "future enhancement" city picker is now built.
- Timeline rows show a muted `±N` chip when a zone's calendar date differs
  from the local date (conditional: nothing shown when all share the date).
- **Local card city (2026-05-18→19):** local card labels itself with its
  city. Default = machine timezone's city (offline, `cityFromTz`).
  Iterated at Sean's request: tz-city → IP geo (ipapi/ipwho/geojs) →
  found inaccurate (IP resolves to ISP hub: Morgan Hill, not SF) →
  switched to **browser Geolocation** (Wi-Fi/GPS) + BigDataCloud
  reverse-geocode. Final shape = a 4-level cascade in `src/geo.js`:
  **manual home** (Edit-mode freeform label, verbatim, label-only so the
  clock keeps real local time, no TTL, skips all network) > **Geolocation**
  > **IP geo** (ipwho/ipapi/geojs, only if geolocation denied) >
  **timezone city** (offline). 24h caches. **Deliberately relaxed the
  original strict offline / zero-permission pillar** — now
  `permissions:["geolocation"]` + host_permissions for bigdatacloud + the
  3 IP providers; Sean chose this with the privacy/permission tradeoff
  surfaced (and after I explained why IP can't match Geolocation's
  Wi-Fi-AP precision).
- Implemented via subagent-driven TDD; logic layer (sun, bands, dayPart,
  timeModel) unit-tested with `node:test`. Repo decision log:
  `~/code/projects/solstice/docs/plans/2026-05-18-timeline-redesign.md`.
