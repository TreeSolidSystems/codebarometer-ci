# CodeBarometer for Azure Pipelines

The template for the CodeBarometer scan in Azure Pipelines. You add it once per repository and reference it by tag:
within version 1, `v1` only receives additions that do not change existing pipelines. Pinning and versions: see the
[overview](../README.md#versions-and-pinning).

The template adds a Linux job of its own (`ubuntu-latest`). It runs next to your other jobs, including Windows
builds; your build itself does not have to change.

## Getting started

```yaml
trigger:
  branches:
    include: [main]
pr:
  branches:
    include: [main]

schedules:
  - cron: "30 2 * * 0"        # weekly, Sunday 02:30 UTC
    displayName: CodeBarometer weekly scan
    branches:
      include: [main]
    always: true              # scan even without a new commit

resources:
  repositories:
    - repository: cb
      type: github
      name: TreeSolidSystems/codebarometer-ci
      ref: refs/tags/v1
      endpoint: codebarometer-github   # GitHub service connection, see below

jobs:
  - template: azure/templates/codebarometer.yml@cb
    parameters:
      serverUrl: https://<instance>.codebarometer.com
```

Examples: [`examples/azure-pipelines.yml`](examples/azure-pipelines.yml) (the scan alone),
[`examples/windows-build-with-sbom.yml`](examples/windows-build-with-sbom.yml) (a Windows build that hands its SBOM to the
scan) and [`examples/windows-dotnet-tests.yml`](examples/windows-dotnet-tests.yml) (a .NET build on Windows that hands
coverage, test results and SBOM to the scan).

Prerequisites:

1. **Secret pipeline variables** (or a variable group, shared only with the scan pipelines):
   `CODEBAROMETER_TOKEN` (runner token from the CodeBarometer web interface, one per repository) and
   `CODEBAROMETER_AUTHOR_SALT` (the same value in all repositories).
2. **GitHub service connection** for `resources.repositories`: Azure Pipelines requires one even for public GitHub
   repositories (Project settings > Service connections > GitHub, read access is enough). If you do not want a
   connection to GitHub, import this repository into Azure Repos and reference it with `type: git` and
   `name: <project>/codebarometer-ci`; you then pull updates yourself. The template path stays
   `azure/templates/codebarometer.yml`.
3. **Permissions for the pull request comment and status:** the build service identity needs "Contribute to pull
   requests". For a blocking gate: branch policy > status check, genre `codebarometer`, name `quality-gate`.

## Scheduled scans

The schedule lives in your pipeline file, because Azure Pipelines accepts `schedules:` only there, not in a template.
Weekly is enough: between scans the platform re-evaluates stored results (new vulnerabilities, end-of-life dates).
`always: true` makes the scan run even without a new commit. The time is UTC; the CodeBarometer web interface
suggests a time per repository that spreads the scans over the night. If a pipeline does not report within the
expected interval, the web interface shows "Pipeline not reporting".

## What the template does

1. Checkout with full history, then your `preSteps`.
2. Fetch short-lived pull credentials for the scanner image from your platform with the runner token, and log in.
3. Pull the image and **verify its cosign signature**. Without a valid signature the job stops.
4. Start the scanner from exactly the verified digest, in a read-only container without extra privileges. The token
   reaches it only as the environment variable `CB_TOKEN`. The scanner posts the pull request comment and status and
   applies the gate; the result is attached as a pipeline artifact.

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `serverUrl` | empty | address of the platform; empty: pipeline variable `CB_SERVER_URL` |
| `tokenVariable` | `CODEBAROMETER_TOKEN` | name of the secret variable holding the runner token |
| `saltVariable` | `CODEBAROMETER_AUTHOR_SALT` | name of the secret variable holding the salt |
| `scannerVersion` | `1` | image tag: a major version (follows every release of that major) or an exact version, e.g. `1.0.0` |
| `imageRepository` | empty | your own image repository without a tag (self-hosted, mirror), pulled without the platform login; log in to it in `preSteps` (for example `Docker@2` with `command: login`) |
| `verifySignature` | `true` | verify the cosign signature |
| `certificateIdentityRegexp` | CodeBarometer's release workflow | expected signer; keep the default |
| `gate` | `fail` | `fail`: pipeline fails when the gate is not passed; `warn`: warning only; `off`: report only |
| `failOnLicence` | `false` | fail the job when the product license does not allow the scan, instead of a warning |
| `comment` | `true` | create or update the pull request comment |
| `status` | `true` | set the pull request status `codebarometer/quality-gate` |
| `path` | `.` | directory to scan, relative to the repository (one component of a monorepo) |
| `engines` | empty | run only these engines (ids, comma or line separated) |
| `skipEngines` | empty | do not run these engines, for example `duplication, code-metrics` |
| `sbomPath` | empty | build SBOM (file, directory or pattern) in the repository, see below |
| `coverage` | empty | coverage reports (LCOV, Cobertura, JaCoCo, ...), one path or pattern per line |
| `imports` | empty | reports of other tools to import (SARIF, JUnit, TRX, Checkstyle, ESLint), one per line |
| `historyDays` | `90` | history window in days for history metrics |
| `backfillMonths` | `0` | also measure the last commit of each of the last N months, for trend lines from the first scan |
| `language` | empty | `de` or `en` for messages, comment and status; empty: pipeline variable `CB_LANG`, else the setting of your organization |
| `preSteps` | empty | steps before the scan, e.g. download an SBOM artifact or log in to your own registry |
| `dependsOn`, `pool` | none, `ubuntu-latest` | job settings |
| `condition` | `succeeded()` | condition of the scan job; `succeededOrFailed()` also scans after failed tests in a job it depends on |

## Language

Messages of the template, the pull request comment and the status follow the parameter `language` or the pipeline
variable `CB_LANG`: `en` for English, `de` for German. Without either the scanner uses the report language of your
organization on the platform; messages the template writes before the scanner runs are German then.

## Configuration in the repository

Settings that belong to the code, not to the pipeline, go into `.cb.yml` at the root of your repository: gate
conditions, excluded paths, engine settings and switching engines on or off for good. The platform's central gate
policy can override the gate for all repositories. Reference: <https://docs.codebarometer.com/>.

Engine ids for `engines` and `skipEngines`: the scan log lists every engine that was loaded, with its id
(`Loaded engines: gitleaks 4, zizmor 1, …`).

## Transitive dependencies from Maven and Gradle (SBOM)

Without an SBOM the scanner reads dependencies from lock files and manifests. Maven and Gradle usually have no lock
file; the list is only complete with a CycloneDX SBOM from your build. Generate it where your build runs and hand it
over with `sbomPath`:

- **Maven:** `mvn org.cyclonedx:cyclonedx-maven-plugin:2.9.1:makeAggregateBom -DoutputFormat=json` writes
  `target/bom.json`, without a change to your `pom.xml`.
- **Gradle:** apply the plugin `org.cyclonedx.bom` and run `cyclonedxBom`; the files are `build/reports/**/bom.json`.
- **From another job** (such as the Windows build): publish the SBOM there as a pipeline artifact and download it into
  the repository in `preSteps`:

  ```yaml
  - template: azure/templates/codebarometer.yml@cb
    parameters:
      serverUrl: https://<instance>.codebarometer.com
      dependsOn: [build]
      preSteps:
        - task: DownloadPipelineArtifact@2
          inputs:
            artifact: sbom
            path: $(Build.SourcesDirectory)/.sbom
      sbomPath: .sbom
  ```

## Results

| Situation | Job |
|---|---|
| scan transmitted, gate passed | succeeds |
| gate not passed | fails (`gate: fail`), succeeds with issues (`gate: warn`) or ignores it (`gate: off`) |
| address or token missing, token rejected | fails, with a message naming the variable |
| platform not reachable | succeeds with issues: no gate and no comment for this commit |
| product license does not allow the scan | succeeds with issues (fails with `failOnLicence: true`) |

## Repository, tags and pinning

Always reference a tag, never `main` or a branch: leaving out `ref:` means the default branch in Azure Pipelines.
`refs/tags/v1` follows version 1, an exact tag such as `refs/tags/v1.2.0` never moves. Details: the
[overview](../README.md#versions-and-pinning) and [SECURITY.md](../SECURITY.md).

## License

Apache License 2.0, see [LICENSE](../LICENSE) and [NOTICE](../NOTICE).
