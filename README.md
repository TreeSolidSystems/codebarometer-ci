# CodeBarometer CI templates

Templates that add the CodeBarometer scan to your CI pipelines. Each one is a thin wrapper: it pulls the signed
CodeBarometer scanner image, verifies its signature and starts it. The scanner image does the actual work (scan,
pull request feedback, quality gate), so the templates stay small and behave the same on every CI system.

| CI system | Folder | How to use it |
|---|---|---|
| Azure Pipelines | [`azure/`](azure/README.md) | `- template: azure/templates/codebarometer.yml@cb` |
| GitHub Actions | [`github/`](github/README.md) | `uses: TreeSolidSystems/codebarometer-ci/github@v1` |

Full product documentation: <https://docs.codebarometer.com/>.

## What you need

- A CodeBarometer platform (for example `https://acme.codebarometer.com`).
- A runner token per repository, created in the CodeBarometer web interface. Store it as a secret.
- An author salt, the same secret value in all repositories, so that pseudonymous author ids match across
  repositories.
- A Linux agent or runner with Docker. The scan runs in its own job, so it can run next to Windows or macOS builds.

## What the templates verify

Before the scan, the templates verify the **cosign signature** of the scanner image (keyless, issued to the release
workflow of CodeBarometer). Without a valid signature the job stops. The scan runs from exactly the verified digest, in
a read-only container without extra privileges. The runner token reaches the container only as an environment
variable, never as an argument.

## Versions and pinning

This repository is published by the CodeBarometer release process: one commit per release, the exact tag `vX.Y.Z` on
that commit and the moving tag `v1` on the newest release of version 1. Direct pushes, force pushes and deleting
branches and tags are blocked. Please send change requests through support, not as pull requests.

| You want | Reference |
|---|---|
| fixes and additions of version 1 automatically | `v1` |
| to review every change yourself and upgrade deliberately | an exact tag such as `v1.2.0` |
| additional protection against a moved tag | an exact tag, and check its commit after upgrading: `git ls-remote https://github.com/TreeSolidSystems/codebarometer-ci.git refs/tags/v1.2.0` |

- Within `v1` only additions are made that do not change existing pipelines. A breaking change ships as `v2`, and `v1`
  keeps receiving fixes for the announced support window.
- The scanner image follows the same pattern: version `1` follows every release of version 1, `1.0.0` stays fixed.
- Deprecations appear as a warning in the pipeline, in the pull request comment and in the web interface.

Security reports: [SECURITY.md](SECURITY.md).

## License

Copyright 2026 TreeSolid Systems GmbH. The files in this repository are licensed under the Apache License 2.0
([LICENSE](LICENSE), [NOTICE](NOTICE)). The license covers the templates only; the CodeBarometer scanner image and
the CodeBarometer platform are licensed separately.
