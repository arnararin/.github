# arnararin/.github

Organization-level GitHub defaults for the `arnararin` web-product family.

## Reusable workflows

### `.github/workflows/web-ci.yml`

Standard CI pipeline for web products: install → lint → typecheck → test → build.

Consume it from any repo:

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    uses: arnararin/.github/.github/workflows/web-ci.yml@main
    secrets:
      NODE_AUTH_TOKEN: ${{ secrets.NODE_AUTH_TOKEN }}
```

`NODE_AUTH_TOKEN` is required for repos that consume private `@arnararin/*` packages. Set it as a repo secret with `read:packages` scope. If the secret is unset, the workflow falls back to `GITHUB_TOKEN` (works for public-package install).

#### Inputs

| Input | Default | Purpose |
|---|---|---|
| `node-version` | `22` | Node version. `22.13+` required by pnpm 11.4. |
| `pnpm-version` | `11.4.0` | pnpm version. |
| `typecheck` | `true` | Skip if your repo has no `typecheck` script. |
| `test` | `true` | Skip if your repo has no tests yet. |
| `build` | `true` | Skip for library-only repos with no build step. |
| `working-directory` | `.` | Run pnpm commands from a sub-directory if your monorepo is nested. |

## Profile README

`profile/README.md` is rendered on https://github.com/arnararin as the user profile description.

## Why this repo

GitHub treats a user/org's `.github` repo specially: workflows defined here are reusable via `workflow_call` across all the owner's repos. Less yaml duplication; one place to update CI for every web product.
