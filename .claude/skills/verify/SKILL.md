---
name: verify
description: How to preview the static portfolio site locally and what evidence a change needs before success is reported.
---

# Verify rayyan-portfolio

Static HTML, CSS and JS with no package.json and no build step. Do not report success without the output below.

## Serve
- Run `python3 -m http.server 8899 --directory .` from the repo root (the command recorded in `WORKLOG.md`).
- Reuse a server already on that port.

## Exercise
- `curl -s -o /dev/null -w "%{http_code}" http://localhost:8899/index.html` returns 200; repeat for `work.html`, `about.html` and each changed `work/*.html`.
- Open each changed page at 390px and desktop width, and confirm the reveal motion and the sticky mobile CTA still work.
- A changed page keeps its canonical, OG tags and JSON-LD; `llms.txt` and `sitemap.xml` agree with the visible copy.

## Evidence to paste
- The status code for each page requested.
- A screenshot or a written observation per changed page.
- For anything not run: write "unverified: <why>".
