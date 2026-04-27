# Elite Painting Solutions — Static Site

A 1:1 clone of https://github.com/shermhamel22/elitepaintingsoclose.git
converted to a static site that deploys to **GitHub Pages**.

## Stack

- React 19 + Vite 7
- Tailwind CSS v4
- wouter (client-side routing)
- Radix UI + framer-motion
- react-helmet-async (per-page SEO)
- Static prerender at build time (every route → its own `index.html`)

## Project layout

```
artifacts/painting-site/      # the React app
  src/                        # pages, sections, components
  public/                     # favicons, robots.txt, opengraph image
  scripts/
    build-ghpages.mjs         # one-shot pipeline: vite build → SEO → .nojekyll/404
    postbuild.mjs             # writes sitemap.xml + per-route prerendered HTML
    ghpages.mjs               # writes .nojekyll + 404.html SPA fallback
  vite.config.ts              # outputs to <repo-root>/docs when GH_PAGES=1
attached_assets/              # images used by the site
docs/                         # **build output** — what GitHub Pages serves
.github/workflows/deploy.yml  # CI to publish docs/ to GitHub Pages
```

## Local development

```bash
pnpm install
pnpm --filter @workspace/painting-site run dev
```

## Build for GitHub Pages

```bash
pnpm --filter @workspace/painting-site run build:ghpages
```

Output goes to `docs/` at the repo root. Commit `docs/` to your repo,
then in GitHub: **Settings → Pages → Source = "Deploy from a branch" →
Branch = main → Folder = /docs**.

### Custom domain vs project page

- **Custom domain or `<user>.github.io` root:** default works (`BASE_PATH=/`).
- **Project page** (`<user>.github.io/<repo>/`): set the base path:
  ```bash
  BASE_PATH=/your-repo-name/ pnpm --filter @workspace/painting-site run build:ghpages
  ```

The included GitHub Action (`.github/workflows/deploy.yml`) auto-builds
and publishes on every push to `main`.

## What was changed from the original

- Removed the Express backend / API workspace packages — the site is now
  fully static. The contact form's submit handler uses `mailto:` as a
  drop-in replacement so the visual UI is unchanged.
- Build output redirected from `dist/public` to `docs/` for GitHub Pages.
- Added `.nojekyll`, `404.html` SPA fallback, and a CI workflow.

The visual output (colors, fonts, sizes, animations, layout) is
identical to the original.
