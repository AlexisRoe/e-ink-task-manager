# 0024 Move to Node 26 and TypeScript 7, remove the font plugin

## Status
Accepted. Supersedes ADR 0010.

## Context
Node 26 is the current LTS line and TypeScript 7 is the current stable release. `e-ink-ui-lib` has emitted its fonts as separate files since 1.4.0, which is the condition ADR 0010 set for removing the font extraction plugin.

## Decision
- `.nvmrc` and `engines.node` are set to 26.15.1. CI reads the version from `.nvmrc`.
- `typescript` is pinned to 7.1.2 and `@types/node` follows the Node major version. Type checking still runs as `tsc --noEmit`; Vite and Biome do not use the TypeScript package.
- `e-ink-ui-lib` is updated from 1.2.0 to 1.8.1, and the remaining dependencies and GitHub Actions to their current releases.
- `plugins/extract-inline-fonts.plugin.ts` is removed. Vite emits the library's fonts to `/assets/`.

## Consequences
- Contributors need Node 26.15.1 or newer (`engine-strict=true`).
- The CSP is unchanged: the built CSS contains no `data:font` URIs, and the service worker still precaches the fonts.
- The moderate build-time `glob` and `minimatch` advisories from ADR 0014 remain, because `workbox-build` has no fixed release.
