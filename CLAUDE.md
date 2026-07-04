# Мислиша — Analytics Web App

## Response language
**Always reply in English**, even when the user writes in Russian. The user explicitly prefers English (Cyrillic costs ~2× more tokens). Switch only if explicitly asked ("ответь по-русски" / "in Russian"). Pass this rule to any subagents you spawn.

---

**Live URLs:**
- Home / Савремена: https://den.tanaev.su/mislisa/  (index.html is symlink → savremena.html)
- Main table:        https://den.tanaev.su/mislisa/mislisa2026.html
- Analytics:         https://den.tanaev.su/mislisa/mislisa2026-analytics.html
- Савремена (canon): https://den.tanaev.su/mislisa/savremena.html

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
SSH host alias : reports
Server IP      : 144.124.242.180
Web root       : /opt/den-tanaev/public/
Deploy dir     : /opt/den-tanaev/public/mislisa/   ← scp HTML files here
Web server     : nginx → den.tanaev.su
Live URL base  : https://den.tanaev.su/mislisa/
Index page     : index.html is a SYMLINK → savremena.html (so /mislisa/ serves Савремена)
```

---

## Data Source API

Results live in iframes on the Arhimedes website. The iframe src is the direct data API:

```
https://mislisa.arhimedes.rs/modules/index.php
  ?nivo=1
  &id_naziv=1
  &id_izvestaj=1
  &godina={YEAR}      ← 2025 or 2026 (or any future year)
  &razred={GRADE}     ← 1 through 8
```

**Example:**
```
https://mislisa.arhimedes.rs/modules/index.php?nivo=1&id_naziv=1&id_izvestaj=1&godina=2026&razred=5
```

Returns an HTML page containing an `<h3>` title and a `<table>` with the results.
There is **no CORS header** — must be fetched server-side (curl, Python urllib, etc.).

### Award types (Признање)

| Serbian | Meaning |
|---------|---------|
| I награда | 1st prize |
| II награда | 2nd prize |
| III награда | 3rd prize |
| Похвала | Honorable mention |

### Score ranges

| Grades | Max points |
|--------|-----------|
| 1–2    | 60 pts     |
| 3–8    | 100 pts    |

---

## Data Schema

### Raw row (in JSON files and embedded in HTML)

```json
{
  "rb":        1,          // rank (integer, resets per grade)
  "ime":       "Ime P.",   // student name (often partially anonymized)
  "razred":    5,          // grade 1–8 (integer)
  "skola":     "OŠ Vuk Karadžić",  // school name
  "mesto":     "Beograd",  // city
  "bodovi":    87,         // score (integer)
  "priznanje": "I награда", // award string (see above)
  "godina":    2026        // year (integer) — added during combination step
}
```

### Analytics object structure (mislisa_analytics.json)

```json
{
  "all":  { ... },   // combined 2025+2026
  "2025": { ... },   // 2025 only
  "2026": { ... }    // 2026 only
}
```

Each year object:
```json
{
  "totals": {
    "total": 6501,
    "I": 412,
    "II": 780,
    "III": 1100,
    "hvala": 4209
  },
  "schools": [
    {
      "name":        "OŠ Vuk Karadžić",
      "city":        "Beograd",
      "total":       47,         // total awards
      "I":           5,
      "II":          12,
      "III":         18,
      "hvala":       12,
      "avg":         82.3,       // avg score across all their winners
      "idx":         2.74,       // quality index (see formula below)
      "grade_count": 6,          // number of distinct grades with results
      "grades": {
        "5": { "t": 10, "I": 2, "II": 3, "III": 4, "h": 1, "avg": 85.1, "idx": 2.9 }
        // ... one key per grade that has results
      }
    }
    // ... sorted by idx desc
  ],
  "cities": [
    {
      "city":         "Beograd",
      "total":        1250,
      "I":            88,
      "II":           210,
      "III":          320,
      "hvala":        632,
      "avg":          79.4,
      "idx":          2.45,
      "school_count": 87
    }
    // ... sorted by total desc
  ],
  "grade_summary": [
    { "razred": 1, "total": 812, "I": 60, "II": 110, "III": 160, "hvala": 482, "avg": 45.2 }
    // ... one per grade 1–8
  ],
  "dist_3_8": [
    { "bucket": "80-84", "count": 340 }
    // score distribution for grades 3–8, buckets of 5
  ],
  "dist_1_2": [
    { "bucket": "40-44", "count": 120 }
    // score distribution for grades 1–2, buckets of 3 (max 60)
  ]
}
```

### Quality index formula

```
idx = (I×4 + II×3 + III×2 + Похвала×1) / total_awards
```

Range: 1.0 (all honorable mentions) → 4.0 (all 1st prizes).
Higher is better. Used to rank schools fairly regardless of size.

---

## How to Regenerate from Scratch

### Step 1 — Scrape raw data

```python
#!/usr/bin/env python3
"""Scrape Мислиша results for one year and all grades."""
import urllib.request
import json
import re
from html.parser import HTMLParser

class TableParser(HTMLParser):
    def __init__(self):
        super().__init__()
        self.rows = []
        self.in_table = False
        self.in_row = False
        self.current_row = []
        self.current_cell = ""
        self.in_cell = False
    
    def handle_starttag(self, tag, attrs):
        if tag == "table":
            self.in_table = True
        elif tag == "tr" and self.in_table:
            self.in_row = True
            self.current_row = []
        elif tag in ("td", "th") and self.in_row:
            self.in_cell = True
            self.current_cell = ""
    
    def handle_endtag(self, tag):
        if tag == "table":
            self.in_table = False
        elif tag == "tr" and self.in_row:
            self.in_row = False
            if self.current_row:
                self.rows.append(self.current_row)
        elif tag in ("td", "th") and self.in_cell:
            self.in_cell = False
            self.current_row.append(self.current_cell.strip())
    
    def handle_data(self, data):
        if self.in_cell:
            self.current_cell += data

YEAR = 2026
BASE = "https://mislisa.arhimedes.rs/modules/index.php?nivo=1&id_naziv=1&id_izvestaj=1"

all_rows = []
for grade in range(1, 9):
    url = f"{BASE}&godina={YEAR}&razred={grade}"
    with urllib.request.urlopen(url, timeout=30) as r:
        html = r.read().decode("utf-8", errors="replace")
    
    parser = TableParser()
    parser.feed(html)
    
    for row in parser.rows[1:]:  # skip header row
        if len(row) >= 6:
            try:
                all_rows.append({
                    "rb":        int(row[0]),
                    "ime":       row[1],
                    "razred":    grade,
                    "skola":     row[2],
                    "mesto":     row[3],
                    "bodovi":    int(row[4]),
                    "priznanje": row[5].strip(),
                    "godina":    YEAR
                })
            except (ValueError, IndexError):
                pass

with open(f"data/mislisa_{YEAR}.json", "w", encoding="utf-8") as f:
    json.dump(all_rows, f, ensure_ascii=False)

print(f"Scraped {len(all_rows)} rows for {YEAR}")
```

Run for each year:
```bash
cd /Users/dt/Projects/mislisa
python3 scrape.py   # edit YEAR = 2025 or 2026 as needed
```

### Step 2 — Combine years into mislisa_all.json

```python
import json

rows = []
for year in [2025, 2026]:  # add future years here
    with open(f"data/mislisa_{year}.json", encoding="utf-8") as f:
        year_rows = json.load(f)
    # ensure godina field is present
    for r in year_rows:
        r["godina"] = year
    rows.extend(year_rows)

with open("data/mislisa_all.json", "w", encoding="utf-8") as f:
    json.dump(rows, f, ensure_ascii=False)

print(f"Combined: {len(rows)} rows")
```

### Step 3 — Compute analytics

```python
import json
from collections import defaultdict

def compute(rows):
    schools = defaultdict(lambda: {"total":0,"I":0,"II":0,"III":0,"hvala":0,
                                    "scores":[],"city":"","grades":defaultdict(
                                        lambda:{"t":0,"I":0,"II":0,"III":0,"h":0,"scores":[]})})
    cities  = defaultdict(lambda: {"total":0,"I":0,"II":0,"III":0,"hvala":0,"scores":[],"schools":set()})
    grade_s = defaultdict(lambda: {"total":0,"I":0,"II":0,"III":0,"hvala":0,"scores":[]})
    dist_3_8 = defaultdict(int)
    dist_1_2 = defaultdict(int)
    totals   = {"total":0,"I":0,"II":0,"III":0,"hvala":0}
    
    MAP = {"I награда":"I","II награда":"II","III награда":"III","Похвала":"hvala"}
    
    for r in rows:
        p = MAP.get(r["priznanje"])
        if not p:
            continue
        s  = r["skola"]
        c  = r["mesto"]
        g  = r["razred"]
        bo = r["bodovi"]
        
        # school
        sc = schools[s]
        sc["city"]  = c
        sc["total"] += 1
        sc[p]       += 1
        sc["scores"].append(bo)
        gc = sc["grades"][g]
        gc["t"] += 1
        gc[p if p != "hvala" else "h"] += 1
        gc["scores"].append(bo)
        
        # city
        ci = cities[c]
        ci["total"] += 1
        ci[p]       += 1
        ci["scores"].append(bo)
        ci["schools"].add(s)
        
        # grade summary
        gs = grade_s[g]
        gs["total"] += 1
        gs[p]       += 1
        gs["scores"].append(bo)
        
        # totals
        totals["total"] += 1
        totals[p]       += 1
        
        # distributions
        if g >= 3:
            bucket = f"{(bo//5)*5}-{(bo//5)*5+4}"
            dist_3_8[bucket] += 1
        else:
            bucket = f"{(bo//3)*3}-{(bo//3)*3+2}"
            dist_1_2[bucket] += 1
    
    def idx(d):
        t = d["total"]
        if t == 0: return 0
        return round((d["I"]*4 + d["II"]*3 + d["III"]*2 + d.get("hvala",d.get("h",0))*1) / t, 3)
    
    def avg(scores):
        return round(sum(scores)/len(scores), 1) if scores else 0
    
    school_list = []
    for name, d in schools.items():
        grades_out = {}
        for g, gd in d["grades"].items():
            grades_out[str(g)] = {
                "t": gd["t"], "I": gd["I"], "II": gd["II"], "III": gd["III"],
                "h": gd["h"], "avg": avg(gd["scores"]),
                "idx": round((gd["I"]*4+gd["II"]*3+gd["III"]*2+gd["h"]*1)/gd["t"] if gd["t"] else 0, 3)
            }
        school_list.append({
            "name": name, "city": d["city"], "total": d["total"],
            "I": d["I"], "II": d["II"], "III": d["III"], "hvala": d["hvala"],
            "avg": avg(d["scores"]), "idx": idx(d),
            "grade_count": len(d["grades"]), "grades": grades_out
        })
    school_list.sort(key=lambda x: -x["idx"])
    
    city_list = []
    for city, d in cities.items():
        city_list.append({
            "city": city, "total": d["total"],
            "I": d["I"], "II": d["II"], "III": d["III"], "hvala": d["hvala"],
            "avg": avg(d["scores"]), "idx": idx(d),
            "school_count": len(d["schools"])
        })
    city_list.sort(key=lambda x: -x["total"])
    
    grade_list = []
    for g in range(1, 9):
        if g in grade_s:
            gd = grade_s[g]
            grade_list.append({
                "razred": g, "total": gd["total"],
                "I": gd["I"], "II": gd["II"], "III": gd["III"], "hvala": gd["hvala"],
                "avg": avg(gd["scores"])
            })
    
    def sorted_dist(d):
        return [{"bucket": k, "count": v} for k,v in sorted(d.items())]
    
    return {
        "totals": totals,
        "schools": school_list,
        "cities": city_list,
        "grade_summary": grade_list,
        "dist_3_8": sorted_dist(dist_3_8),
        "dist_1_2": sorted_dist(dist_1_2),
    }

with open("data/mislisa_all.json", encoding="utf-8") as f:
    all_rows = json.load(f)

result = {
    "all":  compute(all_rows),
    "2025": compute([r for r in all_rows if r["godina"] == 2025]),
    "2026": compute([r for r in all_rows if r["godina"] == 2026]),
}

with open("data/mislisa_analytics.json", "w", encoding="utf-8") as f:
    json.dump(result, f, ensure_ascii=False)

print("Analytics computed")
```

### Step 4 — Regenerate HTML pages

The HTML pages are generated by embedding the JSON data as JavaScript constants.
The critical pattern (Python f-strings):

```python
# SAFE: build JS string first, then use str.format() or concatenation
js_data = json.dumps(all_rows, ensure_ascii=False)
html = TEMPLATE.replace("__DATA_PLACEHOLDER__", js_data)

# DANGEROUS: mixing json.dumps output with Python f-strings
# json.dumps produces { and } which Python f-strings interpret as format markers
# Use .replace() or %-formatting or triple-brace {{{}}} carefully
```

**The f-string double-brace bug (critical gotcha):**

If you generate HTML via Python f-strings and embed a JSON object (which contains `{` and `}`),
you must escape ALL literal braces as `{{` and `}}`. But `json.dumps()` output already contains
single braces which Python will try to interpret. 

**Safe pattern:** use a placeholder and `.replace()`:
```python
html_template = """
<script>
const DATA = __DATA_PLACEHOLDER__;
const AV = __AV_PLACEHOLDER__;
</script>
"""
html = html_template
html = html.replace("__DATA_PLACEHOLDER__", json.dumps(all_rows, ensure_ascii=False))
html = html.replace("__AV_PLACEHOLDER__", json.dumps(analytics, ensure_ascii=False))
```

### Step 5 — Deploy

```bash
scp /Users/dt/Projects/mislisa/mislisa2026.html \
    reports:/opt/den-tanaev/public/mislisa/mislisa2026.html

scp /Users/dt/Projects/mislisa/mislisa2026-analytics.html \
    reports:/opt/den-tanaev/public/mislisa/mislisa2026-analytics.html
```

SSH alias `reports` → `144.124.242.180`. Deploy dir is `/opt/den-tanaev/public/mislisa/` (served at `https://den.tanaev.su/mislisa/`).

---

## How to Add a New Year (e.g., 2027)

1. **Scrape** — run `scrape.py` with `YEAR = 2027` → produces `data/mislisa_2027.json`
2. **Combine** — edit the combine script to include `[2025, 2026, 2027]` → re-creates `data/mislisa_all.json`
3. **Analytics** — run the analytics script; add `"2027": compute(...)` to the result dict
4. **Main table HTML**:
   - Add `{godina: 2027, color: '#...' }` to the year switcher array
   - Update year filter buttons (add 2027 pill)
   - Update `ALL_DATA` constant with new combined JSON
5. **Analytics HTML**:
   - Add `"2027": {...}` to the embedded `AV` constant
   - Add 2027 to the year switcher UI
6. **Deploy** both files via scp

---

## UI / Design Reference

### Main table (mislisa2026.html)

- **Year filter**: pill buttons (Обе / 2025 / 2026). `filterYear = 0` means both.
- **Grade filter**: pills 1–8, toggle on/off. `filterGrade = null` means "show prompt, no data".
- **Award filter**: pills from unique `priznanje` values. Empty string = all.
- **Search**: free text, matches `skola`, `mesto`, `ime` (case-insensitive).
- **Stats chips** (top-right of filter bar): counts of I/II/III/Похвала — update after grade+year+search but **before** award filter (so chips show totals for that cohort).
- **Year colors**: 2025 = `#7c3aed` (purple), 2026 = `#0284c7` (blue)
- **Award colors**: I = `#f59e0b`, II = `#94a3b8`, III = `#cd7c2f`, Похвала = `#64748b`

### Analytics page (mislisa2026-analytics.html)

- **Year switcher**: in page header, white pill buttons. Calls `refreshAll(year)`.
- **School table**: sortable by all columns; grade pill filter + city text+datalist filter.
- **Heatmap**: top 30 schools × 8 grades. Color = `rgb(255-t×226, 255-t×177, 255-t×118)` where `t = min(cell_idx / 4.0, 1.0)`. Gray if no data.
- **City datalist**: `<input type="text" list="cityList">` — allows typing + dropdown selection.
- **Charts** (Chart.js 4.4.0 CDN): awards distribution (doughnut), score distribution 3-8 (bar), score distribution 1-2 (bar), grade summary (bar).

---

## Known Gotchas & Bugs

### 1. Python f-string double-brace bug
When generating HTML with Python f-strings, `json.dumps()` output contains `{` and `}` which Python interprets as format markers. This caused `AV` to be defined as `{{"all":...}}` (double outer braces = invalid JS). **Always use placeholder + `.replace()`** instead of embedding JSON directly in f-strings.

### 2. Chrome MCP blocks URLs with query strings
The Chrome MCP `javascript_tool` blocks returning strings containing `?param=value` patterns (detects as "cookie/query string data"). Workaround: extract URL parts individually (`url.split('?')[0]`, `new URL(...).searchParams.get('razred')`).

### 3. CORS — can't fetch the iframe API from browser JS
The `mislisa.arhimedes.rs` API has no CORS headers. Fetch it from Python/curl only.

### 4. WebFetch token limit
`WebFetch` tool returns max ~32 000 tokens. For large grade tables this may truncate. Use `curl` + Python HTMLParser instead.

### 5. Data not persisted on server
The two HTML files are fully self-contained (no server-side DB). All data is embedded as JS constants. The `data/*.json` files in this project folder are the source of truth for regeneration.

### 6. Score field is sometimes string
When parsing HTML tables, `bodovi` may be a string. Always cast: `int(row[4])`.

---

## Architecture Summary

```
Python scraper (urllib)
    ↓ fetches 8 grades × N years from mislisa.arhimedes.rs API
    ↓ produces data/mislisa_{year}.json

Python combiner
    ↓ merges years, adds godina field
    ↓ produces data/mislisa_all.json

Python analytics
    ↓ pre-computes school/city/grade rankings + distributions
    ↓ produces data/mislisa_analytics.json

Python HTML generator (or manual embedding)
    ↓ embeds JSON constants into HTML template
    ↓ produces mislisa2026.html + mislisa2026-analytics.html

scp → reports:/opt/den-tanaev/public/mislisa/
    ↓ nginx serves at den.tanaev.su/mislisa/
```

No backend. No npm. No external dependencies at runtime (Chart.js loaded from CDN).
Both HTML files work offline if Chart.js CDN is replaced with a local copy.

---

## Git / backup — MANDATORY

This project is backed up to **https://github.com/deetan/mislisa** (public).
After any meaningful change: `git add -A && git commit && git push`. Do not leave work unpushed at the end of a session.
