# release

Generic release action for Invariant Continuum projects.

## Supported types

| Type | Behaviour |
|------|-----------|
| `node-js` | Bumps `package.json` (+ `Cargo.toml` `[workspace.package]` if present), commits to a release branch, pushes a tag, and creates a GitHub Release. |
| `pytkinter-app` | Bumps `pyproject.toml`, commits, tags, and creates a GitHub Release. Useful for PyInstaller-based desktop apps. |

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `type` | yes | — | Project type (`node-js`, `pytkinter-app`). |
| `bump` | no | `''` | Semver bump (`major`, `minor`, `patch`). Leave empty to skip bumping and use the current tag. |
| `token` | yes | — | GitHub token with `contents:write`. A PAT is recommended so the pushed tag can trigger downstream workflows. |
| `files` | no | `''` | Comma-separated list of additional files to perform a simple version-string replacement on. |
| `artifact-path` | no | `''` | Glob path to artifacts to attach to the GitHub Release (e.g. `artifacts/*`). |
| `draft` | no | `false` | Create a draft release. |
| `generate-notes` | no | `true` | Auto-generate release notes. |
| `branch-prefix` | no | `release` | Prefix for the release branch name. |

## Outputs

| Name | Description |
|------|-------------|
| `version` | Released version without the leading `v`. |
| `branch` | Release branch name. |
| `tag` | Git tag (e.g. `v1.2.3`). |

## Example – Node.js library

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          token: ${{ secrets.GH_PAT }}
      - uses: invariantcontinuum/actions-library/release@v1
        with:
          type: node-js
          bump: patch
          token: ${{ secrets.GH_PAT }}
```

## Example – PyInstaller app (tag already exists)

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    needs: build-matrix
    if: startsWith(github.ref, 'refs/tags/v')
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with:
          path: artifacts
          merge-multiple: true
      - uses: invariantcontinuum/actions-library/release@v1
        with:
          type: pytkinter-app
          token: ${{ github.token }}
          artifact-path: artifacts/*
```
