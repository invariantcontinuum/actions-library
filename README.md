# actions-library

Reusable GitHub Actions for the **Invariant Continuum** organisation.
Reference them from any org repo as `invariantcontinuum/actions-library/<action>@main`.

## Actions

| Action | Path | Purpose |
|--------|------|---------|
| `compute-version-bump` | `compute-version-bump/action.yml` | Derives major/minor/patch from conventional commits since the last `v*` tag (needs `fetch-depth: 0`). |
| `setup-node-gh-packages` | `setup-node-gh-packages/action.yml` | Node.js setup with npm registry pointed at GitHub Packages for `@invariantcontinuum`, exports `NODE_AUTH_TOKEN`. |
| `build-wasm-package` | `build-wasm-package/action.yml` | Builds the graph WASM crates with wasm-pack and assembles the publishable npm package in `pkg/`. |
| `repo-dispatch` | `repo-dispatch/action.yml` | Sends a `repository_dispatch` event to another repo (release → downstream rebuild fan-out). Needs a PAT. |
| `release` | `release/action.yml` | Generic version-bump → branch → tag → GitHub Release workflow. Supports `node-js` and `pytkinter-app` types (expandable). |
| `download-chromium-asset` | `download-chromium-asset/action.yml` | Detects the runner OS/arch, downloads the matching ungoogled Chromium binary, caches it, and extracts archives. |

## The graph release pipeline

These actions power the automated release chain across the org's repos:

```
graph: PR merged to main
  └─ release.yml    compute-version-bump → npm version → tag → GitHub Release
       └─ publish.yml (on: release)
            ├─ build-wasm-package → publish to GitHub Packages (+ npmjs when NPM_TOKEN is set)
            └─ repo-dispatch "graph-release" {version} ─┬─→ showcase: bump dep, rebuild, deploy Pages
                                                        └─→ docs: rebuild, deploy Pages
```

## Usage examples

### compute-version-bump

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
- id: bump
  uses: invariantcontinuum/actions-library/compute-version-bump@main
  with:
    override: ${{ inputs.bump }}   # optional workflow_dispatch override
- run: npm version "${{ steps.bump.outputs.bump }}"
```

### setup-node-gh-packages

```yaml
- uses: invariantcontinuum/actions-library/setup-node-gh-packages@main
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    cache-dependency-path: package-lock.json
- run: npm ci   # resolves @invariantcontinuum/* from GitHub Packages
```

### build-wasm-package

```yaml
- uses: actions/checkout@v4
- uses: invariantcontinuum/actions-library/build-wasm-package@main
- run: npm publish
  working-directory: pkg
```

### repo-dispatch

```yaml
- uses: invariantcontinuum/actions-library/repo-dispatch@main
  with:
    token: ${{ secrets.GH_PAT }}
    repository: invariantcontinuum/showcase
    event-type: graph-release
    client-payload: '{"version": "1.2.3"}'
```

### Generic Release

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: invariantcontinuum/actions-library/release@v1
        with:
          type: node-js          # or pytkinter-app
          bump: patch            # major | minor | patch
          token: ${{ secrets.GH_PAT }}
```

### Download Chromium Asset

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: invariantcontinuum/actions-library/download-chromium-asset@v1
        with:
          output-dir: packaging/assets
          cache-key: v1
```
