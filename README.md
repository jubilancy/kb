# llm-wiki site

Quartz v4 site for the personal wiki in the private repo `jubilancy/llm-wiki`. Design: see `DESIGN.md` (Commonplace Garden).

## How content gets here

- Notes are written and kept in `jubilancy/llm-wiki` (`wiki/<area>/<topic>/<slug>.md`). Every page there starts with `draft: true`.
- This repo is public, so only pages with `draft: false` are copied into `content/`. Drafts never reach this repo.
- Publish pages in `llm-wiki` with `publish_notes.py`, then copy them here with `sync_to_quartz.py` (both in `jubilancy/claude`, `scripts/wiki-ingest/`).

## Build

```bash
npm ci
npx quartz build --serve
```

## Deploy

GitHub Actions builds and deploys to GitHub Pages on every push to `main` (or run the workflow by hand). In the repo settings: Pages, Source: GitHub Actions.

## Customizations

Listed in `DESIGN.md`: top-level nav instead of a file tree, page-weight splitting with a pager, engraved initials, stage chips, self-hosted fonts, no link popovers.
