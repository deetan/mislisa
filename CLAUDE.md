# Мислиша — Analytics Web App

## Response language
**Always reply in English**, even when the user writes in Russian. The user explicitly prefers English (Cyrillic costs ~2× more tokens). Switch only if explicitly asked ("ответь по-русски" / "in Russian"). Pass this rule to any subagents you spawn.

---

**Live URLs:**
- Home / Савремена: https://tanaev.dev/mislisa/  (index.html is symlink → savremena.html)
- Main table:        https://tanaev.dev/mislisa/mislisa2026.html
- Analytics:         https://tanaev.dev/mislisa/mislisa2026-analytics.html
- Савремена (canon): https://tanaev.dev/mislisa/savremena.html

**Project folder:** `/Users/dt/Projects/mislisa/`

---

## What This Is

Interactive web app for Serbian primary-school math competition results ("Мислиша").
Two fully self-contained HTML pages (no backend, all data embedded as JS constants):

1. **mislisa2026.html** — searchable/filterable/sortable participant table (11 052 rows, 2025+2026)
2. **mislisa2026-analytics.html** — school rankings, city rankings, heatmap, charts

---

## File Structure

```
mislisa/
├── CLAUDE.md                        ← this file
├── mislisa2026.html                 ← main table page (~1.9 MB)
├── mislisa2026-analytics.html       ← analytics page (~520 KB)
└── data/
    ├── mislisa_2026.json            ← raw 2026 data (6 501 rows, no godina field)
    ├── mislisa_2025.json            ← raw 2025 data (4 551 rows, godina:2025)
    ├── mislisa_all.json             ← combined 11 052 rows, each with godina field
    └── mislisa_analytics.json       ← pre-computed analytics object (all/2025/2026)
```

**Deployment target:**
```
SSH host alias : den
Server IP      : 144.124.242.180
Deploy dir     : /opt/tanaev-dev/apps/mislisa/   ← scp HTML files here
Web server     : nginx (site tanaev-dev) → tanaev.dev
Live URL base  : https://tanaev.dev/mislisa/   (moved from den.tanaev.su/mislisa/ on 2026-12-07; old URLs 301)
Index page     : index.html is a SYMLINK → savremena.html (so /mislisa/ serves Савремена)
```

---

## Detail map (read on demand)
Everything below was moved verbatim to [docs/reference.md](docs/reference.md):
- Data source API, award types, score ranges
- Data schema (raw row, analytics object, quality index formula)
- How to regenerate from scratch (scrape, combine, analytics, HTML, deploy) and how to add a new year
- UI / design reference
- Known gotchas and bugs (f-string braces, Chrome MCP query strings, CORS, WebFetch limit, string scores)
- Full architecture/pipeline diagram

## Architecture (short)
Python scraper -> `data/mislisa_{year}.json` -> combiner `mislisa_all.json` -> analytics `mislisa_analytics.json` ->
HTML generator embeds JSON into the two pages -> `scp` to `den:/opt/tanaev-dev/apps/mislisa/`
(nginx serves tanaev.dev/mislisa/). No backend, no npm; Chart.js from CDN.

**Check it:** `bin/probe` (one read-only call: every page served, live = this checkout?); which check fits which change: `.claude/skills/verify/SKILL.md`.

## Git / backup — MANDATORY

This project is backed up to **https://github.com/deetan/mislisa** (public).
After any meaningful change: `git add -A && git commit && git push`. Do not leave work unpushed at the end of a session.
