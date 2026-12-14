# `trivy-image-scan`

Shared composite action that runs a [Trivy](https://trivy.dev) vulnerability
scan against a container **image**. It:

1. Runs a report scan (`MEDIUM,HIGH,CRITICAL`) and uploads it as an artifact.
2. Runs a second scan that fails the build on `HIGH,CRITICAL` findings.
3. Optionally (`sarif: 'true'`) scans in SARIF format and uploads the results to
   GitHub code scanning, so they show up as alerts in the repository's
   Security tab.

The image must already be built/loaded (or pushed) before this action runs —
building and publishing stays in each repo's own workflow/action. This action
only scans the given `image-ref`.

## Usage

```yaml
steps:
  # ... build and load the image as ghcr.io/org/repo/runtime:tag ...
  - uses: Mobility-Data-Space/.github/actions/trivy-image-scan@main
    with:
      image-ref: ghcr.io/${{ steps.repo.outputs.lowercase }}/${{ matrix.runtime }}:${{ steps.meta.outputs.version }}
      report-name: trivy-${{ matrix.runtime }}
      output-file: trivy-${{ matrix.runtime }}.txt
```

## Inputs

| Input             | Default                | Description                                                              |
|-------------------|------------------------|--------------------------------------------------------------------------|
| `image-ref`       | _(required)_           | Reference of the image to scan (e.g. `ghcr.io/org/repo/runtime:tag`).    |
| `scanners`        | `vuln`                 | Comma-separated Trivy scanners to run.                                   |
| `report-severity` | `MEDIUM,HIGH,CRITICAL` | Severities included in the (non-failing) report scan.                    |
| `fail-severity`   | `HIGH,CRITICAL`        | Severities that cause the failing scan to exit non-zero.                 |
| `ignore-unfixed`  | `true`                 | Whether the failing scan ignores vulnerabilities with no fix available. |
| `trivyignore`     | `.trivyignore`         | Path to a Trivy ignore file applied to the failing scan.                 |
| `report-name`     | `trivy-image`          | Name of the uploaded report artifact.                                    |
| `output-file`     | `trivy-image.txt`      | File the report scan writes to and uploads.                              |
| `fail`            | `true`                 | Whether to run the failing scan.                                         |
| `report`          | `true`                 | Whether to run the report scan and upload it as an artifact.             |
| `sarif`           | `false`                | Whether to scan in SARIF format and upload to GitHub code scanning.      |
| `sarif-category`  | `trivy-image`          | Code scanning category of the uploaded SARIF (use one per image).        |

## Code scanning (SARIF)

With `sarif: 'true'` the action uploads the findings (`report-severity`,
honouring `trivyignore`) to GitHub code scanning. This needs:

- `security-events: write` on the job running the action;
- code scanning to be available on the repository: free on public
  repositories, private ones need GitHub Code Security.

Alerts are tracked per `sarif-category`: keep it stable for a given image (for
example `trivy-image/<image>`), not per tag, otherwise alerts of tags that are no
longer scanned are never closed.

```yaml
permissions:
  contents: read
  security-events: write
steps:
  - uses: Mobility-Data-Space/.github/actions/trivy-image-scan@main
    with:
      image-ref: ghcr.io/org/repo/runtime:1.2.3
      sarif: 'true'
      sarif-category: trivy-image/org/repo/runtime
```

## Pinned versions

Third-party actions are pinned to commit SHAs. When bumping, update both the SHA
and its trailing `# vX.Y.Z` comment.
