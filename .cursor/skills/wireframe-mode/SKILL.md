---
name: wireframe-mode
description: How wireframe mode (the pen button, docked bar, wireframe engine, picking, flows, wipe-away outro, screenshot export) works and what must stay true when changing it. Use before editing anything in src/, or when asked how the tool behaves, why it is built this way, or whether a change keeps it light and portable. To add the tool to a prototype use add-wireframe-mode instead.
---

# Wireframe mode: maintaining the tool

The tool is `src/`. It is a **generic tool**: it knows nothing about any app. Read
`README.md` first for behavior, props and limits, then this file for the rules
that keep it healthy.

## The three promises

Every change must keep all three. `scripts/wireframeMode.test.mjs` enforces what
can be checked automatically (`npm test`).

1. **Portable.** The folder is copied as-is into other prototypes.
   - Import only from the folder, `react`, `react-dom`, and `modern-screenshot`.
   - Never name an app class or selector in the tool's code. App specifics are
     props: `charts`, `pickGroups`, `chartHoverCards`, `fitSelectors`, `palette`,
     `theme`, `bottomOffset`.
   - A new prop needs a README table row (a test checks).
2. **Light.** It must cost almost nothing when off and little when on.
   - Off: the page pays only for the pen. The pen shimmer and orbit are
     compositor-only (`transform` on a pseudo-element); never animate `mask-position`,
     `background-position`, or `@property` values for something that loops.
   - On: the engine redraws only when something changed (mutation, event,
     resize), never on a free-running loop. Keep `TICK_BUDGET_MS` / `TICK_BACKOFF`
     (a slow redraw makes the engine sit out frames), `ANIMATION_GAP_MS` (style-only
     mutations redraw at most this often), and the settle frames
     (`QUICK_SETTLE_FRAMES` for content swaps, `SETTLE_FRAMES` for class/attribute
     changes that can start CSS transitions).
   - Hit tests (the costliest step) go through `pageElementAt`, which tries
     `elementFromPoint` before the full `elementsFromPoint` stack.
   - `modern-screenshot` loads on the first export, never up front.
   - Source budget is `SOURCE_BUDGET_BYTES` in the test. Raise it deliberately.
3. **Non-invasive.** Nothing in the page is moved, removed, or restyled
   permanently. The engine marks elements with `data-wf*` attributes and
   `restorePage()` removes every one on stop. Everything the tool adds is marked
   `data-wireframe-ui`, and anything appended to `<html>` is cleaned up.

## Files

| File | Owns |
| --- | --- |
| `PrototypeSettings.jsx` | The pen button, docked bar, state, flows, picking, timing of enter/exit |
| `wireframeEngine.js` | `startWireframe()`: classifies elements, draws blocks on `.wf-canvas`, the observer, `stop()` |
| `prototypeSettings.css` | Grayscale flattening via `data-wf*`, bar, pen, marquee, view-transition outro |
| `revealEffect.js` | The outline dissolve in (`playReveal`) and the View Transitions wipe out (`playLeave`) |
| `customPicker.js` | Click-and-drag picking and the marquee |
| `flowPicks.js`, `FlowMenu.jsx`, `FlowDialog.jsx`, `DiscardDialog.jsx` | Saved flows |
| `exportScreenshot.js` | Grayscale PNG export (lazy `modern-screenshot`) |
| `palette.js` | Colors and theme derived from the page |
| `mount.jsx` | `mountPrototypeSettings()` for entries that don't import the app |

## Rules that are easy to break

- **Layering.** The bar sits above the pen (`.ps-bar { z-index: 1 }`,
  `.ps-trigger { z-index: 0 }`). The `.ps-grayscale` overlay is a backdrop-filter
  at `z-index: 2147483000`, over the whole page: picked content returns at full
  fidelity but is still gray. Anything that must stay *colored* (the dissolve
  `.wf-fx`, the marquee) is appended to `<html>` **after** that overlay.
- **The bar host is a child of `<html>`**, outside `<body>`. `html[data-ps-bar]`
  plus the registered `--ps-bar-h` reserve the bar's height on `<body>`.
- **Leaving wireframe** (`stopWireframe` then `playLeave`) is sequenced: the bar slides
  (`BAR_EXIT_MS`), then the View Transition wipes the wireframe snapshot away. A view
  transition ends when its CSS animations end, and ends early if a named element
  unmounts, so the ring is a CSS animation (`ps-leave-ring`) and the bar is not
  named. Keep `.ps-grayscale` rendered while `docked`, or it vanishes at the commit.
- **Reduced motion.** Every animation has a `prefers-reduced-motion` branch
  (CSS block at the end of `prototypeSettings.css`, `prefersReducedMotion()` in JS).
- **Saved state** is two `localStorage` keys prefixed by `storageKey`. Changing the
  stored shape means bumping the `-v1` suffix and handling old data.

## Checking a change

Run `npm test`. Then put the tool in a real React app (copy `src/` in as described in
[add-wireframe-mode](../add-wireframe-mode/SKILL.md)) and look at it light and dark with
wireframe on, picking, done, and off. For anything that could affect weight, measure
instead of guessing: a Playwright CDP session (`Performance.getMetrics`: `TaskDuration`,
`ScriptDuration`, `RecalcStyleCount`, `LayoutCount`) over a few idle seconds in three
states (tool dormant, wireframe off, wireframe on), on a page that animates continuously.
A change that makes a number clearly worse needs a reason.

## When you change the tool

Update `README.md` (behavior, props, limits), and this file if a rule above changes.
If a change adds a prop or a new way to apply the tool, update
[add-wireframe-mode](../add-wireframe-mode/SKILL.md) too. Do not commit or push unless asked.

## Consumers

This repository is the source of truth. Anything that mounts the tool holds a synced
copy of `src/`, this README, `scripts/wireframeMode.test.mjs` and these two skills, and
refreshes it from a checkout of this repo. After a change here: run `npm test`, commit,
push, then run each consumer's sync script. Never fix a bug in a synced copy; fix it here.
`mount<Name>.jsx` files are a host's own wiring and live only in the host.
