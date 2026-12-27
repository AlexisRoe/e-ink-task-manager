# 0023 Rename the project to e-ink-task-manager

## Status
Accepted.

## Context
The repository and npm package were called `task-manager-eink`. The sibling projects start with `e-ink-` (`e-ink-ui-lib`, `e-ink-game-arcade`), and this one should match. The deployed URL must not change, and tasks stored on devices must survive.

## Decision
The GitHub repository, the npm package and every reference to them are now called `e-ink-task-manager`. These names stay as they are:

- **Daybook**, the product name in the app, the installed PWA and the documentation.
- **`daybook` storage names** (IndexedDB database, persist key). Changing them would make existing tasks unreachable without a data migration.
- **`task-manager-eink` as the Worker name in `wrangler.jsonc`**. Deploying under a new name creates a second Worker, while the custom domain stays attached to the old one.

## Consequences
GitHub redirects the old repository URLs, as long as no new repository takes the old name. The Worker name no longer matches the repository name. To align it later, rename the existing Worker in Cloudflare first, then change `wrangler.jsonc`.
