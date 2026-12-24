---
name: verify
description: Check a change to https://tanaev.dev/mislisa/ or the live page. Use before a commit that touches the site files, after a deploy, and when asked whether the live copy is current.
---

# Verify mislisa

| Change | Check |
|---|---|
| Any `*.html` | open it locally, use the changed table, filter or chart |
| `data/*.json` | row counts against `CLAUDE.md`, then rebuild the pages (`docs/reference.md`) and open them |
| Deployed, or "is it live?" | `bin/probe` (~3 s) |
| Docs only | nothing to run |

The probe proves that all three pages are served and byte-identical to this checkout. Before a deploy it says WARN
"differs": that is your change, not an outage. It does not check rendering: a broken embedded JSON still gives 200,
so open the page after regenerating it.

## Do not
- Copy files to the server as a check.
- Commit the local practice PDFs, `sources/`, or server details: this repo is public.

The general rule (no claim without fresh evidence) is in the `kit:verify` skill.
