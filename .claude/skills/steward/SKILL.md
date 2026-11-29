---
name: steward
description: Repo fix rules the goal runner reads from the default branch when it builds or fixes a PR. Not a skill to invoke.
user-invocable: false
disable-model-invocation: true
---

# Steward rules (rayyan-portfolio)

Read by the goal runner from the default branch, never from a PR branch. Never overrides an issue's Scope, Hands-off list or a safety rule.

- No build step and no dependencies: never add a bundler, framework or package.json to fix an issue.
- Keep the design tokens in `DESIGN.md` and the table in `CLAUDE.md`; no monospace font anywhere.
- Update `sitemap.xml` lastmod and `llms.txt` when offers, projects or FAQ change.
- Keep JSON-LD, `llms.txt` and visible copy saying the same thing.
- Files in `.vercelignore` stay out of deploys.
- Before pushing run the verify skill's serve and curl checks.
- Append to `WORKLOG.md` per the repo's existing convention.
- Leave copy, positioning and design direction decisions to the author.
