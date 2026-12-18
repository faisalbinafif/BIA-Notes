**`README.md`**:

```markdown
# BIA-Notes

A local-first study-notes base for the BIA cybersecurity track. No accounts, no
backend, no build step — one HTML file that works offline and installs as an app.

## Features

- Notes organised by class, tag, status and priority
- Search across titles, bodies, terms and tags (Ctrl/⌘K)
- Star, duplicate, cycle status, delete
- JSON backup, merge-on-import, Markdown export, print to PDF
- Dark and light themes
- Installable PWA with offline cache
- Everything in `localStorage` — nothing leaves the device

## Local run

```bash
python3 -m http.server 8000
# http://localhost:8000