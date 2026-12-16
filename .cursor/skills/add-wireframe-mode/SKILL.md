---
name: add-wireframe-mode
description: Add the wireframe-mode tool (pen button, docked bar, click-and-drag reveal, flows, screenshot export) to a React prototype. Use when a user wants wireframe mode, the prototype settings, or "the wireframe toggle" in their own prototype or UI, or points you at this repository. Not for editing the tool inside this repository.
---

# Add wireframe mode to a prototype

The tool is the `src/` folder of this repository. It works on any React UI: it
reads computed styles, so the target app needs no matching components. Read
`README.md` here first; it documents every prop and limit.

Run this from the **target** project (not from this repository). If a copy needs
app-specific edits to work, that is a bug in the tool: report it rather than
patching the copy.

## Steps

1. **Check the target.** Confirm it is a React app with a bundler, and find its
   entry (`main.jsx`/`index.jsx`) and any extra HTML entry points. Note the
   prototype's name for the storage key. If it isn't React, stop and say so.
2. **Copy the tool.** Get this repository (`git clone --depth 1 <this repo's url> /tmp/wireframe-mode`,
   or use the checkout you were pointed at) and copy its `src/` folder into the
   target as `src/prototype-settings/`:
   `cp -R /tmp/wireframe-mode/src <target>/src/prototype-settings`.
   Do not copy anything else from this repository, and do not edit the copy's internals.
3. **Install the dependency.** `npm install modern-screenshot` (loaded only on the first export).
4. **Mount it once.** Render it inside the app's root, after the app content:

   ```jsx
   import PrototypeSettings from './prototype-settings/PrototypeSettings';

   <PrototypeSettings storageKey="<prototype-name>" surface="<prototype-name>" />
   ```

   `storageKey` is required in practice: without it, prototypes on the same
   origin share saved flows. For an extra HTML entry that shouldn't import the
   app, use `mountPrototypeSettings({ ... })` from `mount.jsx`.
5. **Run it and look.** Start the dev server, click the pen button (it turns wireframe on and opens the bar),
   check that the bar sits below the whole page, pick a few things, press Done,
   and try Export screenshot. Check a light and a dark page if the app has both.
   Fix only what looks wrong, using props (never by editing the tool):
   - Charts or widgets that should be picked as one unit: `charts`, `pickGroups` (CSS selectors).
   - A hover card that renders in a portal: `chartHoverCards`.
   - Content cut off or hidden under the docked bar (anything sized with `h-screen` or `100vh`): list it in `fitSelectors`.
   - A fixed footer or bar covering the pen button while wireframe is off: `bottomOffset`.
   - Wrong detected colors: pass `palette` and `theme` (see the README).
   - A dark bar or card that loses its edge: the optional `data-wireframe-*` attributes in the README, added to the app's markup.
6. **Keep the app unchanged otherwise.** Do not change the app's design tokens
   or behavior for the tool. The only app edits are the mount, the dependency,
   and any optional attributes above.
7. **Report.** Say what was copied, the `storageKey` used, any props or
   attributes added, and any limits that showed up (README "Known limits").

Requirements: React (developed on 19) and a bundler that handles `import './x.css'`
and dynamic `import()`; a browser with CSS `@scope` (Chrome 118+, Safari 17.4+).

Do not commit or push unless the user asks.
