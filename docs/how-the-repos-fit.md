# How the repositories fit together

Wireframe mode lives in three places. One of them owns the tool; the others hold copies.

| Repository | Owns | Holds a copy of |
|---|---|---|
| **wireframe-mode** (this repo, [GitHub](https://github.com/stephencalvillo-stripe/wireframe-mode)) | The tool: `src/`, `README.md`, the two skills in `.cursor/skills/`, `scripts/wireframeMode.test.mjs` | Nothing |
| **wireframe-mode-site** ([GitHub](https://github.com/stephencalvillo-stripe/wireframe-mode-site)) | The marketing site: `index.html`, `src/site/`, `public/`, the Vite config | The tool's `src/`, in `src/prototype-settings/` |
| **Console** (the `wireframe-mode` branch of `stripe-demos/Console`) | The Console and Dashboard prototypes, and its own `mountDashboard.jsx` | The tool's `src/`, README, test and skills, in `src/prototype-settings/`, `scripts/` and `.cursor/skills/` |

This repo is the source of truth for the tool. Never edit a synced copy: the next sync
overwrites it. Fix the tool here.

## Layout on disk

The sync scripts look for this repo next to the others by default:

```
Cursor Projects/
  wireframe-mode-tool/        this repo (GitHub: wireframe-mode)
  wireframe-mode-site/        the site repo
  Console/wireframe-mode/     the Console repo checkout
```

Elsewhere, pass the path (`npm run sync:tool -- <path>`) or set `WIREFRAME_MODE_REPO`.

## Changing the tool

1. Edit and test here (`npm test`). The test guards portability, weight and the README prop
   table. For visual changes, mount it in a real React app and look.
2. Commit and push to `main`. The sync scripts copy the working tree, so a commit is how you
   know exactly what the copies contain.
3. Refresh each consumer from a checkout of this repo, then test and commit there:

   ```
   # site repo
   npm run sync:tool && npm run build

   # Console repo
   npm run sync:wireframe && npm test
   ```

   Each script prints the tool commit it copied, and warns if this repo had uncommitted
   changes. Console's sync keeps its own `mount<Name>.jsx` wiring and replaces the rest.
4. Push the site repo to redeploy the site. The Console copy follows that repo's own
   branch workflow.

## Changing the site

Edit the site repo directly: `src/site/`, `index.html`, `public/`. Its `src/prototype-settings/`
is the one folder not to touch. Run `npm run dev` there to look at it (the hero demo is a
picture of the tool; the real tool is mounted at the bottom of the page).

## Deploying the site

Vercel imports the site repo from GitHub (framework Vite, build `npm run build`, output
`dist`). Every push to `main` redeploys. There is no CLI step, which matters on machines
where binaries like esbuild are blocked from installing.

Two things that broke it once:

- **Lockfile registry.** Generate `package-lock.json` against the public registry
  (`npm install --registry=https://registry.npmjs.org/`). A lockfile pinned to a company
  mirror fails on Vercel and leaks internal URLs into a public repo.
- **Fonts.** The tool inherits the page's body font, so a host page must set one on `body`.

## What the site's copy-prompt tells an agent

It points at this repo and says to copy `src/` into the target as `src/prototype-settings/`.
The repo URL and prompt text are in the site repo's `src/site/siteConfig.js`. If this repo
moves or is renamed, update that file and redeploy.

## Why separate repositories

An agent pointed at this repo should find only the tool, with one dependency
(`modern-screenshot`) and a size budget. The site needs Vite and framer-motion and
deploys on its own. The cost is the sync step above.
