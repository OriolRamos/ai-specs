**Size:** S

## Why
The HAI site (hai-web) gives every module an icon in the logo family: a purple tile with a white line glyph. The
source of truth is hai-web: `pnpm icons:export` writes `assets/module-icons/<slug>.svg` (hai-web PR #27, merge
`cc3f0be`). Workspace ADR-023 says each module repo carries a byte-for-byte copy as `assets/icon.svg` and never
redraws it, so READMEs, listings and a later module manifest can show it. This repo is the `specs` module and has no
icon today.

## What Changes
- New file `assets/icon.svg`: a byte-for-byte copy of hai-web `assets/module-icons/specs.svg` at `cc3f0be`.
- **Excludes:** README, docs, packaging and code changes; any other icon; a generator or sync script.

## Not to add
- A README badge or image reference to the icon (only if the owner asks later).
- A script, test or CI step that regenerates or syncs the icon from hai-web (hai-web's drift guard covers the
  export; a sync tool would be a separate change).
- Edits to the SVG (resizing, minifying, recolouring, adding a title or metadata).
- New dependencies.

## Must respect
- Workspace ADR-023: source of truth is hai-web; the module repo holds a copy as `assets/icon.svg`, never redrawn.
- hai-web job 20261209-hai-web-module-icons-explainers SPEC §8 Q6: one small change per repo under its own flow.
