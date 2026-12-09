# Usage

Use `v1` for centrally managed, backward-compatible updates, or replace `FULL_COMMIT_SHA` with a reviewed commit when
the caller requires an immutable reference and consumer-side review for every update. The calling workflow must grant
every permission requested by the called workflow; permissions cannot be elevated through a reusable workflow.

## Validate caller workflows

```yaml
jobs:
  actions-policy:
    permissions:
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/validate-actions.yml@FULL_COMMIT_SHA
```

This checks workflow syntax and security posture and rejects mutable external action references, `write-all`, and
`secrets: inherit`.

## Test a Go module

```yaml
jobs:
  go-ci:
    permissions:
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/go-ci.yml@FULL_COMMIT_SHA
    with:
      working-directory: api
      go-version-file: api/go.mod
      goexperiment: jsonv2

  go-security:
    permissions:
      contents: read
      security-events: write
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/security-go.yml@FULL_COMMIT_SHA
    with:
      working-directory: api
      go-version-file: api/go.mod
```

`run-govulncheck` defaults to `true`. Setting it to `false` is an explicit risk acceptance intended only for a
time-bounded exception; dependency review and CodeQL continue to run independently.

## Generate a source-only Go SBOM

```yaml
jobs:
  source-sbom:
    if: github.ref == 'refs/heads/main' || startsWith(github.ref, 'refs/tags/v')
    permissions:
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/source-sbom-go.yml@FULL_COMMIT_SHA
    with:
      component-type: library
      file-prefix: example-${{ github.sha }}
      secure-sbom-signing-key-id: ${{ vars.SECURE_SBOM_SIGNING_KEY_ID }}
    secrets:
      secure-sbom-api-key: ${{ secrets.SECURE_SBOM_API_KEY }}
```

Publication should be a separate dependent job that receives the exact artifact and only the destination-specific
secret. Do not pass all repository secrets to an SBOM workflow.

Set `component-type: library` for a Go module that does not contain a `main` package. The default `application` mode
retains the executable-oriented behavior used by existing callers.

## Scan an SBOM with OSV Scanner

Keep vulnerability policy separate from SBOM generation by passing the generated artifact to the scanner workflow:

```yaml
jobs:
  source-sbom:
    permissions:
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/source-sbom-go.yml@FULL_COMMIT_SHA
    with:
      component-type: library
      file-prefix: example-${{ github.sha }}
      secure-sbom-signing-key-id: ${{ vars.SECURE_SBOM_SIGNING_KEY_ID }}
    secrets:
      secure-sbom-api-key: ${{ secrets.SECURE_SBOM_API_KEY }}

  osv-scan:
    needs: source-sbom
    permissions:
      actions: read
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/scan-sbom-osv.yml@FULL_COMMIT_SHA
    with:
      artifact-name: ${{ needs.source-sbom.outputs.artifact-name }}
      sbom-file: example-${{ github.sha }}.source.cdx.json
```

Scan the unsigned CycloneDX document from the evidence artifact. The signed file is an evidence envelope rather than a
CycloneDX document and is intentionally rejected. The scanner makes a byte-identical temporary copy named `bom.json`
because OSV Scanner v2 detects CycloneDX input by filename, verifies the copy, adds finding counts to the GitHub Actions
job summary, and uploads JSON, HTML, and SARIF reports. Findings are non-blocking by default; malformed input, scanner
failures, and report-generation failures remain terminal. Set `fail-on-vulnerabilities: true` only where a repository
has explicitly adopted a blocking policy.

SARIF is included in the artifact for every repository but is not uploaded to GitHub code scanning by this baseline
workflow. Public repositories can upload it separately, while private repositories require GitHub Code Security to be
enabled and must grant `security-events: write`.
For deployable web assets, set `required-only: true` on `source-sbom-node.yml` so the signed and scanned inventory
describes runtime dependencies rather than local linting and test tools.

## Build, attest, and sign a GAR image

```yaml
name: Release container

on:
  push:
    branches: [main]
    tags: ['v*.*.*']

permissions: read-all

jobs:
  container:
    permissions:
      attestations: write
      contents: read
      id-token: write
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/build-container-gar.yml@FULL_COMMIT_SHA
    with:
      registry: northamerica-northeast2-docker.pkg.dev
      image-name: example-project/images/example-api
      tags: |
        northamerica-northeast2-docker.pkg.dev/example-project/images/example-api:main-${{ github.sha }}
      context: api
      dockerfile: api/Dockerfile
      workload-identity-provider: projects/123456789/locations/global/workloadIdentityPools/github/providers/github
      service-account: github-builder@example-project.iam.gserviceaccount.com
```

The Google trust policy should constrain the repository, organization, ref, and reusable workflow identity. Do not use
one unrestricted service account across the organization.

Container attestation generation is currently unavailable. Callers must leave `provenance-enabled` false; attempts to
enable it fail closed. BuildKit-native provenance is disabled, and a separately permissioned GitHub Artifact
Attestation workflow can be added later. Cosign signing and verification remain independently enabled by default.

## Verify before deployment

```yaml
jobs:
  verify:
    permissions:
      contents: read
      id-token: write
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/verify-container.yml@FULL_COMMIT_SHA
    with:
      image-ref: ${{ needs.container.outputs.image-ref }}
      attestation-repository: shiftleftcyber/example-api
      signer-workflow: shiftleftcyber/supply-chain-workflows/.github/workflows/build-container-gar.yml
      registry: northamerica-northeast2-docker.pkg.dev
      workload-identity-provider: projects/123456789/locations/global/workloadIdentityPools/github/providers/github
      service-account: github-reader@example-project.iam.gserviceaccount.com
      certificate-identity-regexp: '^https://github\.com/shiftleftcyber/supply-chain-workflows/\.github/workflows/build-container-gar\.yml@(refs/tags/v1|[a-f0-9]{40})$'
```

Make deployment depend on this job and consume only its already verified digest-qualified image reference.

Cosign keyless certificates identify the reusable workflow that executes the signing step, not the caller workflow.
The certificate identity policy must therefore match `build-container-gar.yml` at the reviewed `v1` tag or an immutable
full commit SHA.

## Generate and protect SBOMs

```yaml
jobs:
  sbom:
    permissions:
      contents: read
      id-token: write
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/sbom-lifecycle.yml@FULL_COMMIT_SHA
    with:
      source-directory: api
      go-version-file: api/go.mod
      goexperiment: jsonv2
      image-ref: ${{ needs.container.outputs.image-ref }}
      registry: northamerica-northeast2-docker.pkg.dev
      workload-identity-provider: projects/123456789/locations/global/workloadIdentityPools/github/providers/github
      service-account: github-reader@example-project.iam.gserviceaccount.com
      secure-sbom-signing-key-id: ${{ vars.SECURE_SBOM_SIGNING_KEY_ID }}
      file-prefix: example-api-${{ github.sha }}
    secrets:
      secure-sbom-api-key: ${{ secrets.SECURE_SBOM_API_KEY }}
```

Vendor publication to Interlynk, Sbomify, or another destination belongs in a separate caller-controlled job. It should
download the signed workflow artifact and receive only the secret required by that destination.

## Validate Terraform

```yaml
jobs:
  terraform:
    permissions:
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/terraform-validate.yml@FULL_COMMIT_SHA
    with:
      terraform-version: 1.11.4
      directories-json: '["terraform/envs/qa", "terraform/envs/prod", "terraform/modules/api"]'
```

This workflow never initializes a backend or receives cloud credentials.

## Lint Go and shell code

```yaml
jobs:
  go-lint:
    permissions:
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/go-lint.yml@FULL_COMMIT_SHA
    with:
      working-directory: api
      go-version-file: api/go.mod

  shellcheck:
    permissions:
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/shellcheck.yml@FULL_COMMIT_SHA
    with:
      scan-directory: api
      severity: warning
```

Repository-specific code generation must happen in a separate local job. These lint workflows intentionally do not
accept arbitrary setup commands.

## Publish a checksummed evidence release

Use a caller job to assemble the exact SBOMs, vulnerability reports, deployment manifest, and other evidence into one
flat workflow artifact. After build, deployment, and post-deploy gates succeed, publish an existing draft release:

```yaml
jobs:
  release:
    needs: [post-deploy, evidence]
    permissions:
      actions: read
      contents: write
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/release-evidence.yml@FULL_COMMIT_SHA
    with:
      release-tag: ${{ inputs.release-tag }}
      expected-sha: ${{ github.sha }}
      evidence-artifact-name: release-evidence
      make-latest: true
```

The artifact must contain only non-empty files in its root and must include `release-manifest.json` with
`release.tag` and `release.commit` fields matching the inputs. The workflow verifies an existing tag or creates a
missing tag at the expected commit only for a draft release, generates
`SHA256SUMS.txt`, uploads all evidence, and publishes the draft. An already published release is accepted only when all
assets are byte-identical, making safe reruns possible without accepting drift. Use GoReleaser instead when the product
actually distributes compiled Go binaries or archives.

## Publish a Go release

```yaml
jobs:
  release:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: source-sbom
    permissions:
      attestations: write
      contents: write
      id-token: write
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/release-go.yml@FULL_COMMIT_SHA
    with:
      go-version-file: api/go.mod
      working-directory: api
      config: .goreleaser.yaml
      evidence-artifact-name: ${{ needs.source-sbom.outputs.artifact-name }}
      evidence-file: ${{ needs.source-sbom.outputs.signed-sbom-file }}
      update-major-tag: true
```

The caller must protect release tags and require human review. The workflow currently publishes through GoReleaser and
then creates provenance from its checksum manifest. Optional evidence must be a single named file from a workflow
artifact produced earlier in the same run. The major compatibility tag moves only after the release, provenance, and
optional evidence upload succeed. Consumers must verify provenance before trusting downloaded artifacts.

## Deploy a static site to Firebase Hosting

```yaml
jobs:
  sbom:
    permissions:
      contents: read
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/source-sbom-node.yml@FULL_COMMIT_SHA
    with:
      environment: prod
      node-version: "24"
      file-prefix: example-site
      artifact-name: site-sbom
    # Replaced by the prod environment's secret inside the workflow.
    secrets:
      SECURE_SBOM_API_KEY: ${{ secrets.SECURE_SBOM_API_KEY }}

  deploy:
    needs: sbom
    permissions:
      contents: read
      id-token: write
    uses: shiftleftcyber/supply-chain-workflows/.github/workflows/deploy-firebase-hosting.yml@FULL_COMMIT_SHA
    with:
      environment: prod
      node-version: "24"
      build-script: build
      build-env: |
        VITE_APP_ENV=prod
      build-env-vars: |
        VITE_API_URL=API_URL
      hosting-site: example-site
      evidence-artifact-name: site-sbom
```

`source-sbom-node.yml` signs in the same environment. It must define the `SECURE_SBOM_API_URL` and
`SECURE_SBOM_SIGNING_KEY_ID` variables and the `SECURE_SBOM_API_KEY` secret; the job fails if any is missing. Pass
`SECURE_SBOM_API_KEY` by name as shown: a reusable workflow only sees secrets its caller passes, and the environment's
secret then replaces the passed value. A protected
environment asks for approval once for each job that enters it, so a production release is approved twice.

The deploy job reads its settings from the GitHub environment named by `environment`, because inputs are evaluated in
the calling job before any environment applies. The environment must define `FIREBASE_PROJECT_ID`,
`FIREBASE_WORKLOAD_IDENTITY_PROVIDER` and `FIREBASE_SERVICE_ACCOUNT`, plus every variable named in `build-env-vars`
(`VITE_NAME=VARIABLE_NAME`). The job fails, naming the variable, if any of them is missing or invalid. Do not define
the same names as repository or organization variables: GitHub would use those when the environment lacks them.

The workflow never creates Hosting sites; manage them with infrastructure code. `build-env` accepts only `VITE_*`
variables because every value is compiled into the public site bundle; never pass secrets. The federation binding
should be scoped to the caller repository, the GitHub environment, and the caller's deploy workflow on protected refs.
The optional evidence artifact is published under `evidence-path` (default `.well-known/sbom`) so visitors can verify
the site's own SBOM.
