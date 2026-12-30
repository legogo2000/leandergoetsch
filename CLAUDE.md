# leandergoetsch

Static personal site for Leander Goetsch (leandergoetsch.ch). Replaces the former WordPress site.

## Layout

- `dist/` — the site itself (plain HTML/CSS). This is what gets served. No build step.
- Everything outside `dist/` is project tooling and never served.

## Deployment

GitHub → Plesk Git extension (automatic deploy on push via webhook).
Plesk deploys the repo to `/site`; the domain's document root points to `site/dist`.
Pushing to `main` = going live.

## Rules

- Keep it minimal and clean: plain HTML/CSS, no frameworks, no bundlers, no external fonts or trackers (exception: the SoundCloud player in the Music section, requested by the owner).
- Relative paths only.
- Optimize images before adding them to `dist/`.
- After every change to `style.css`, bump the `?v=` value on its `<link>` in `index.html` (Cloudflare caches CSS for hours).
- Show the user the change and confirm before pushing, since a push goes live.
