# pi-actions

Shared GitHub Actions reusable workflow for apps deployed to `pi.markusjohansen.no`
via forced-command `pi-deploy`. Kept in a dedicated public repository so private
app repositories can call it without exposing private host infrastructure docs.

## Usage

After your repo's CI/test workflow passes on `main`:

```yaml
name: deploy

on:
  workflow_run:
    workflows: [CI]
    types: [completed]
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  packages: write

concurrency:
  group: deploy
  cancel-in-progress: false

jobs:
  deploy:
    if: >-
      github.event_name == 'workflow_dispatch' ||
      (github.event.workflow_run.conclusion == 'success' && github.event.workflow_run.event == 'push')
    uses: MarkusJohansen/pi-actions/.github/workflows/deploy-app.yml@main
    with:
      app: pappligaen
      image: ghcr.io/markusjohansen/pappligaen
      ref: ${{ github.event.workflow_run.head_sha || github.sha }}
    secrets: inherit
```

## Inputs & secrets

| Name | Required | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `app` | yes | — | Folder under `/opt/apps/<app>` on the Pi (`^[a-z0-9-]+$`) |
| `image` | yes | — | Lowercase GHCR image path |
| `ref` | no | `github.sha` | Commit SHA/ref to build |
| `context` | no | `.` | Primary Docker build context |
| `extra_context` | no | `""` | Optional second build context (two-container apps) |
| `extra_image` | no | `""` | Lowercase GHCR path for `extra_context` |
| `platforms` | no | `linux/arm64` | Target platform(s) |
| `runs_on` | no | `ubuntu-latest` | Runner (`ubuntu-24.04-arm` for public repos) |
| `pi_host` | no | `pi.markusjohansen.no` | SSH host running `pi-deploy` |
| `PI_DEPLOY_KEY` (secret) | yes | — | Private SSH key authorized for `deploy@<pi_host>` |
| `PI_KNOWN_HOSTS` (secret) | yes | — | Host key entry for `<pi_host>` |

Every build pushes `:main` and `:sha-<7>` and passes `<app> sha-<7>` to
`pi-deploy`. Compose files using `${IMAGE_TAG:-main}` deploy the immutable SHA;
files pinned to `:main` continue to work unchanged.

Licensed under the [MIT License](LICENSE).
