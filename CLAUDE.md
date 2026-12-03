# mrrich-ai.github.io — the homepage (landing page) repo

Richard's single landing page with a tile per site. Students are never given this page (SHARED/CLAUDE.md, "How students reach builds").

- **Check SHARED first (Nov 27 2026):** before changing anything in this repo, attach and pull the latest mrrich-ai/SHARED and check it for updates that affect the change (shared features, rules, `rollout/rules.json`). If access to SHARED is blocked, stop and tell Richard so he can grant it; don't go ahead without it.
- **Dates day/month/year (Richard, Dec 3 2026 — overrides anything older):** every date a person reads is **DD/MM/YYYY** (short forms stay day first, e.g. `3 Dec`), never American month/day/year; never let the device locale choose (`toLocale…String` always gets `'en-GB'`); sheets on the UK / Vietnam locale. Full rule and code: SHARED/rules/DATES.md.

## Tile order (Richard, Nov 28 2026)
- New sites are added at the end, **except** the DASHBOARD: its tile (repo **DASHBOARD-**, "DASHBOARD", Royal
  Shield navy + gold, links to `https://dashboard-apb.pages.dev/teacher/`) is the **second** tile, after ESL Lessons.
- **DASHBOARD copy (Nov 29 2026):** the DASHBOARD's navy menu lists every tile (Landing page ▾). Whenever a tile is added,
  renamed, moved or removed here, update the `LANDING` list in DASHBOARD-/teacher/index.html in the same step.
- **TEMP tile (Richard, Dec 1 2026 — replaces "TEMP is never shown"):** TEMP (the test area, `https://temp-8pd.pages.dev/`) has the
  last tile (theme `temp`) and is no longer in `HIDE`. It is also in the DASHBOARD's `LANDING` list.
