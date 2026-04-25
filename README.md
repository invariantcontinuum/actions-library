# actions-library

Reusable GitHub Actions for the **Invariant Continuum** organisation.

## Actions

| Action | Path | Purpose |
|--------|------|---------|
| `release` | `release/action.yml` | Generic version-bump → branch → tag → GitHub Release workflow. Supports `node-js` and `pytkinter-app` types (expandable). |
| `download-chromium-asset` | `download-chromium-asset/action.yml` | Detects the runner OS/arch, downloads the matching ungoogled Chromium binary, caches it, and extracts archives. |

## Usage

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
