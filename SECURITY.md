# Security

This repository is written only by the CodeBarometer release process: one commit per release, the tag `vX.Y.Z` on
exactly that commit, the moving tag `v1` on the newest release of version 1. Direct pushes, force pushes and deleting
branches and tags are blocked.

## What the templates verify

The templates pull the scanner image and, before the scan, verify its **cosign signature** (keyless, issued to the
release workflow `TreeSolidSystems/codebarometer/.github/workflows/release.yml` on `main` or a tag `vX.Y.Z`). Without
a valid signature the job stops, and the scan runs from exactly the verified digest. Do not turn off the signature
check (`verifySignature` in Azure Pipelines, `verify-signature` in GitHub Actions) unless you pull the image from a
mirror of your own that you have verified.

## Pinning

- `v1` (`ref: refs/tags/v1` in Azure Pipelines, `@v1` in GitHub Actions) receives fixes and non-breaking additions
  within version 1.
- An exact tag such as `v1.2.0` never changes. If you want to review every change yourself, pin like this and upgrade
  deliberately.
- Stricter still: after upgrading, check that the tag points to the expected commit
  (`git ls-remote https://github.com/TreeSolidSystems/codebarometer-ci.git refs/tags/v1.2.0`). In Azure DevOps you
  can import the repository into Azure Repos if your pipelines should only access repositories of your own; in GitHub
  Actions you can reference the commit SHA instead of the tag.

## Reporting a vulnerability

Please do not open a public issue: use "Report a vulnerability" (tab "Security", private report) in this repository.
