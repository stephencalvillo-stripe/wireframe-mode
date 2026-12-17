# Wireframe mode

This repository is only the wireframe-mode tool: a pen button that turns any
React prototype into a wireframe, then brings back the parts you pick. The tool
is `src/`. Nothing else here is shipped into other projects.

- To **add it to a prototype**, read
  [add-wireframe-mode](.cursor/skills/add-wireframe-mode/SKILL.md).
- To **change the tool**, read
  [wireframe-mode](.cursor/skills/wireframe-mode/SKILL.md) first, then
  [README.md](README.md) for behavior and props.

**This repository is the source of truth.** Change the tool, its README, its skills and
`scripts/wireframeMode.test.mjs` here and nowhere else. Prototypes and sites that mount
the tool keep a copy and refresh it with their own sync script from a checkout of this
repo; never edit a synced copy. Commit and push here first, then sync the consumers.
How the three repositories relate, and the commands for each step, are in
[docs/how-the-repos-fit.md](docs/how-the-repos-fit.md).

Three promises, enforced where possible by `npm test`: it stays **portable**
(imports only its own folder, `react`, `react-dom`, `modern-screenshot`), **light**
(small source, nothing running while idle), and **non-invasive** (it never
permanently moves or restyles the host page). App specifics are props, never
code in `src/`.

Do not commit or push unless asked.
