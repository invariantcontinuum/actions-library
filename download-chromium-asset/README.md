# download-chromium-asset

Detects the current GitHub Actions runner platform (`Linux` / `macOS` / `Windows` × `X64` / `ARM64`), downloads the matching ungoogled Chromium binary from upstream GitHub releases, caches it between workflow runs, and extracts `.tar.xz` archives automatically.

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `output-dir` | yes | `packaging/assets` | Directory to place the downloaded asset. |
| `cache-key` | no | `v1` | Cache-key suffix. Bump when you update Chromium versions. |

## Outputs

| Name | Description |
|------|-------------|
| `asset-path` | Path to the downloaded archive/binary. |
| `extracted-path` | Path to the extracted directory (for `.tar.xz`) or the binary itself. |

## Example

```yaml
- uses: invariantcontinuum/actions-library/download-chromium-asset@v1
  with:
    output-dir: packaging/assets
    cache-key: v1
```
