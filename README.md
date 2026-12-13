# eliaswitt.com

Personal site for [Elias Witt](https://eliaswitt.com). Static Astro site, deployed on Cloudflare Pages (project `eliaswitt`).

## Stack

- **Astro 5** (static output)
- **React 18** via `@astrojs/react` (islands: nav menu, copyright, FakerMaker)
- **Tailwind CSS 3** via `@astrojs/tailwind` (`tailwind.config.mjs`)
- **TypeScript** with `astro check` on every build

Pages: `/`, `/projects`, `/musings`, `/fakermaker3000`, `/laws-of-the-universe`.

## Commands

Run from the repo root:

| Command | Action |
| --- | --- |
| `npm ci` | Clean install from the lockfile |
| `npm run dev` | Dev server at `localhost:4321` |
| `npm run build` | Typecheck (`astro check`) and production build to `./dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run astro -- --help` | Astro CLI help |

Cloudflare Pages: build command `npm run build`, output directory `dist`. Pushes to `master` deploy to production; other branches get preview URLs at `https://<branch>.eliaswitt.pages.dev`.
