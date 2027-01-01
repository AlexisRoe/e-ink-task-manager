# 0025 Deploy through the Cloudflare GitHub app

## Status
Accepted. Supersedes ADR 0021.

## Context
The repository is connected to Cloudflare through the Cloudflare GitHub app (Workers Builds). Cloudflare builds and deploys every push to `main` and reports the result as the `Workers Builds: task-manager-eink` check. `deploy.yml` was a second way to deploy. It never succeeded, because it needs a `CLOUDFLARE_API_TOKEN` secret that was never set. ADR 0021 changed only that workflow, so merging to `main` kept deploying.

## Decision
Remove `.github/workflows/deploy.yml`. The Cloudflare GitHub app is the only way to deploy, and no Cloudflare API token is stored in GitHub.

## Consequences
- Merging to `main` puts the change live, with or without a version bump, tag or GitHub release.
- Cloudflare does not wait for the GitHub Actions checks, so they must be green before merging.
- The build settings live in the Cloudflare dashboard, not in this repository. `wrangler.jsonc` still defines the Worker name and the static assets.
