# CodeBarometer for GitHub Actions

A composite action for the CodeBarometer scan. It pulls the signed scanner image, verifies its signature and starts
it; the scanner publishes a check run with annotations for new findings, a pull request comment, the job summary and
the quality gate. Pinning and versions: see the [overview](../README.md#versions-and-pinning).

## Getting started

Add `.github/workflows/codebarometer.yml` (complete example: [`examples/codebarometer.yml`](examples/codebarometer.yml)):

```yaml
permissions:
  contents: read
  checks: write
  pull-requests: write

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
        with:
          fetch-depth: 0             # full history: new-code detection and history metrics
          persist-credentials: false
      - uses: TreeSolidSystems/codebarometer-ci/github@v1
        with:
          server-url: https://<instance>.codebarometer.com
          token: ${{ secrets.CODEBAROMETER_TOKEN }}
          author-salt: ${{ secrets.CODEBAROMETER_AUTHOR_SALT }}
```

Prerequisites:

1. **Secrets** `CODEBAROMETER_TOKEN` (runner token from the CodeBarometer web interface, one per repository) and
   `CODEBAROMETER_AUTHOR_SALT` (the same value in all repositories). On the GitHub Free plan, organization secrets do
   not reach private repositories: store them as repository secrets there.
2. **A Linux runner with Docker.** GitHub-hosted `ubuntu-latest` works. The action does not run on Windows or macOS
   runners; build there and scan in a Linux job of its own, which takes the reports over as an artifact
   ([`examples/windows-build.yml`](examples/windows-build.yml)).
3. **Permissions** `checks: write` and `pull-requests: write` for the check run and the comment. Pull requests from
   forks get a read-only token: check run and comment are then skipped with a warning, the gate still applies.

## What the action does

1. Fetch short-lived pull credentials for the scanner image from your platform with the runner token, and log in
   (`docker/login-action`).
2. Pull the image and **verify its cosign signature** (`sigstore/cosign-installer`, then `cosign verify`). Without a
   valid signature the job stops.
3. Start the scanner from exactly the verified digest, in a read-only container without extra privileges. The token
   reaches it only as the environment variable `CB_TOKEN`.
4. Upload the result (JSON, SARIF, Markdown) as the artifact `codebarometer`.

The scan covers the whole repository and reports to the pull request of a `pull_request` event, or of the
`workflow_run` that started it; other events (`push`, `schedule`, `workflow_dispatch`) scan without a pull request.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `server-url` | required | address of your platform |
| `token` | required | runner token (secret) |
| `author-salt` | empty | salt for pseudonymous author ids (secret, the same in all repositories) |
| `github-token` | `github.token` | token for check run and comment |
| `fail-on-gate` | `true` | fail the job when the quality gate fails |
| `fail-on-licence` | `false` | fail the job when the product license does not allow the scan, instead of a warning |
| `comment`, `check-run` | `true`, `true` | pull request comment and check run |
| `coverage`, `imports`, `sboms` | empty | coverage reports, existing reports (SARIF, JUnit, ...) and build SBOMs, one per line |
| `path` | `.` | directory to scan, relative to the repository (one component of a monorepo) |
| `engines` | empty | run only these engines (ids, comma or line separated) |
| `skip-engines` | empty | do not run these engines, for example `duplication, code-metrics` |
| `history-days` | `90` | history window in days for history metrics |
| `backfill-months` | `0` | also measure the last commit of each of the last N months, for trend lines from the first scan |
| `language` | empty | `de` or `en`; empty follows the report language of your organization |
| `scanner-version` | `1` | image tag: a major version or an exact version such as `1.0.0` |
| `image-repository` | empty | your own image repository without a tag (mirror), pulled without the platform login; log in to it before with `docker/login-action` |
| `verify-signature` | `true` | verify the cosign signature |
| `certificate-identity-regexp` | CodeBarometer's release workflow | expected signer; keep the default |

Outputs: `gate` (`passed`, `failed`, `warn`, `skipped`; empty when the platform was not reachable), `readiness`
(AI readiness 0-100), `result-path` (the result JSON on the runner), `result-url` (the result page on the platform).
To feed GitHub code scanning, upload `result.sarif` from the directory of `result-path` with
`github/codeql-action/upload-sarif`.

## Results

| Situation | Job |
|---|---|
| scan transmitted, gate passed | succeeds, check run `success` |
| gate not passed | fails (`fail-on-gate: false` keeps it green), check run `failure` |
| address or token missing, token rejected | fails, with a message |
| platform not reachable | succeeds with a warning: no gate and no comment for this commit, check run `neutral` |
| product license does not allow the scan | succeeds with a warning, `gate` is `skipped` (fails with `fail-on-licence: true`) |

## Configuration in the repository

Settings that belong to the code, not to the pipeline, go into `.cb.yml` at the root of your repository: gate
conditions, excluded paths, engine settings and switching engines on or off for good. The platform's central gate
policy can override the gate for all repositories. Reference: <https://docs.codebarometer.com/>.

Engine ids for `engines` and `skip-engines`: the scan log lists every engine that was
loaded, with its id (`Loaded engines: gitleaks 4, zizmor 1, …`).

## Network

The platform can restrict access by IP address. GitHub-hosted runners have changing addresses; use a self-hosted
runner then.

## License

Apache License 2.0, see [LICENSE](../LICENSE) and [NOTICE](../NOTICE).
