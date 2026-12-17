# cwyuen25.github.io — Personal Portfolio

Static personal portfolio site for Hadrian Yuen, built with [Astro](https://astro.build).
Deployed to GitHub Pages via the official GitHub Actions workflow.

## Local development

```sh
npm install
npm run dev      # local dev server
npm run build    # static output in dist/
```

## Editing content

All text content lives in `src/data/*.json` — no layout changes needed:

- `profile.json` — name, title, tagline, contact links
- `experience.json` — roles (role, org, period, summary)
- `projects.json` — project cards (name, blurb, tags)
- `skills.json` — grouped skill chips
- `education.json` — degree + leadership

Styling is in `src/styles/global.css`; page structure in `src/pages/index.astro`.

## Deploy

Push to `main` — `.github/workflows/deploy.yml` builds and deploys to
GitHub Pages automatically. Site: https://cwyuen25.github.io
