# AI Edge Monitor

Twice-daily public AI intelligence reports: newest releases, tools and methods, public pulse (Reddit, X, Hacker News), and a cross-reference against Zay's projects.

Public data only. Every item links to the source it came from.

## Files
- `index.html` — dark-mode dashboard with edition switcher, section tabs, search/filter and source links.
- `data/reports.json` — report data (editions + project cross-reference).

## Editions
- Dec 15–17, 2026
- Dec 18–19, 2026

## Local preview
```
python3 -m http.server 8000
```
Then open http://localhost:8000 (opening index.html directly from disk won't load the JSON).
