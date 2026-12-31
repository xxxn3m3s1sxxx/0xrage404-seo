# 0xrage404-seo

Landing and archive page for the [@0xRAGE.404](https://www.youtube.com/@0xRAGE.404) YouTube channel (tech shorts). The live site is published at <https://xxxn3m3s1sxxx.github.io/0xrage404-seo/>.

This repository contains the source for that static page (Vite + TypeScript). The built site is deployed from the generated `dist/` output by GitHub Actions.

## Repository structure

- `index.html` - Vite entry / page source (root).
- `src/` - frontend source (`main.ts`, `matrix.ts`, `style.css`, `videos.ts`).
- `public/` - static assets copied into the build (e.g. `robots.txt`, `sitemap.xml`, `llms.txt`, images, blog/docs/downloads pages, watch pages + `watch/index.html` hub, transcripts + `transcripts/index.html`).
- `data/` - data files used by the project (`public_cache.json`, `deployed.json`).
- `scripts/` - helper scripts (`sync.py`, `secret_scan.py`) and draft/template markdown files.
- `research/` - research material.
- `vite.config.ts` - Vite config (`base: "/0xrage404-seo/"`, `build.outDir: "dist"`).
- `tsconfig.json`, `package.json`, `package-lock.json` - TypeScript/npm project configuration.
- `.github/workflows/deploy.yml` - GitHub Pages build/deploy workflow.

## Sync script (`scripts/sync.py`)

`scripts/sync.py` checks YouTube oEmbed visibility and updates only `src/videos.ts` and `data/public_cache.json`. It does **not** regenerate `index.html` or public archive artifacts. `index.html` is static source content.

If the public video set/count changes, manually update the affected artifacts as needed (for example `index.html`, `public/sitemap.xml`, `public/watch/index.html`, and `public/transcripts/index.html`) and verify with a local build.

## Development / build

Prerequisites: Node.js and npm (tested with Node `v24.16.0` / npm `11.15.0`).

Commands (from `package.json`):

```bash
npm ci
npm run dev      # vite
npm run build    # tsc && vite build
npm run preview  # vite preview
```

Local verification (2026-12-31, temp clone, `npm ci` + `npm run build`): both commands completed successfully (`tsc && vite build`, Vite `v6.4.3`, 5 modules transformed, `dist/` produced). The source `index.html` was unchanged by the build (same SHA-256 before/after); the build output was written to `dist/`.

## Deployment

`.github/workflows/deploy.yml` deploys to GitHub Pages on push to `master` (or manual dispatch): it runs `npm ci` and `npm run build` on Node 22, then uploads `dist/` as the Pages artifact and deploys it.

## Rights / imprint

This repository contains the project source and published site content for the @0xRAGE.404 channel. No additional open-source license is declared in this repository.
