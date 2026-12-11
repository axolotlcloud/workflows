# workflows

Reusable GitHub Actions workflows shared by Axolotl Cloud repositories to build and attest release artifacts and to request releases.

Each build workflow runs signing in a separate `attest` job that holds `id-token: write` and `attestations: write` but never checks out or executes caller code. Because the `build` job has no `id-token` permission, a compromised build step or dependency cannot mint an OIDC token to sign an arbitrary artifact.

`GITHUB_TOKEN` is automatically available inside called workflows with the permissions granted by the caller job, so callers of the build workflows do not need a `secrets:` block.

## Workflows

### `container-image.yaml`

Builds and pushes a container image to GHCR with [Docker Buildx Bake](https://docs.docker.com/build/bake/) and no build cache, then generates an SPDX SBOM, pushes SLSA build provenance and SBOM attestations to the registry, and creates [artifact storage records](https://docs.github.com/en/rest/orgs/artifact-metadata#create-artifact-metadata-storage-record) for the image.

The caller configures the build (context, Dockerfile, platforms, build args) in a bake file in its own repository, so local builds and release builds use the same definition. The workflow supplies tags and OCI labels through the `docker-metadata-action` target from [`docker/metadata-action`](https://github.com/docker/metadata-action#bake-definition), and it always pushes to the registry and clears any `cache-from`/`cache-to` set in the bake file.

#### Bake file

The target must inherit from `docker-metadata-action`. Declare that target empty so `docker buildx bake` also works locally, where the workflow's tags and labels are absent. Naming the build target `default` lets a plain `docker buildx bake` build it:

```hcl
// docker-bake.hcl
target "docker-metadata-action" {}

target "default" {
  inherits   = ["docker-metadata-action"]
  context    = "."
  dockerfile = "Dockerfile"
  platforms  = ["linux/amd64", "linux/arm64"]
}
```

#### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `image` | yes | — | Fully-qualified GHCR image name (e.g. `ghcr.io/axolotlcloud/jita`) |
| `ref` | yes | — | Full 40-character commit SHA to check out in the caller repository |
| `files` | no | `docker-bake.hcl` | Newline-separated bake definition files in the caller repository |
| `target` | no | `default` | Bake target to build; it must inherit from `docker-metadata-action` |
| `tags` | no | `""` | Newline-separated tag rules passed to `docker/metadata-action` |
| `tag_name` | no | `""` | Optional semver tag (e.g. `v1.2.3`) used to generate `{{version}}` and `{{major}}.{{minor}}` tags |

`ref` must be a full commit SHA; the build fails on a branch or tag name, because `actions/checkout` resolves a bare name as a branch before a tag. At least one of `tags` or `tag_name` must be provided. Platforms and the build context come from the bake file; there are no inputs to override them.

#### Outputs

| Output | Description |
| --- | --- |
| `digest` | Container image digest (`sha256:...`) |

#### Permissions required on the caller job

```yaml
permissions:
  contents: read
  packages: write
  id-token: write
  attestations: write
  artifact-metadata: write
```

`artifact-metadata: write` lets `actions/attest` create the storage records. Storage records are only available to organization-owned repositories; elsewhere the step skips them.

#### Caller example

Pin the reusable workflow by full commit SHA with a version comment:

```yaml
jobs:
  image:
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write
      artifact-metadata: write
    uses: axolotlcloud/workflows/.github/workflows/container-image.yaml@ee2d24ada702e522cad29c2e8d28fd22ed03bea4 # v1.0.0
    with:
      image: ghcr.io/axolotlcloud/jita
      ref: ${{ needs.release-please.outputs.sha }}
      tag_name: ${{ needs.release-please.outputs.tag_name }}
```

### `go-binaries.yaml`

Cross-compiles static Go binaries (`CGO_ENABLED=0`, `-trimpath`, `-ldflags="-s -w"`) into `dist/<name>-<os>-<arch>` with `checksums.txt`, uploads them as a workflow artifact, verifies the checksums in an isolated job, and publishes SLSA build provenance attestations covering the binaries and `checksums.txt`.

#### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `ref` | yes | — | Full 40-character commit SHA to check out in the caller repository |
| `package` | yes | — | Go package path to build (e.g. `./cmd/jita`) |
| `name` | yes | — | Binary filename prefix (outputs `<name>-<os>-<arch>`) |
| `platforms` | no | `linux/amd64 linux/arm64 darwin/amd64 darwin/arm64` | Space-separated `GOOS/GOARCH` targets |
| `go-version-file` | no | `go.mod` | Path to `go.mod` or `go.work` specifying the Go version |

`ref` must be a full commit SHA, as for `container-image.yaml`.

#### Outputs

| Output | Description |
| --- | --- |
| `artifact-name` | Name of the uploaded artifact containing the binaries and `checksums.txt` |

#### Permissions required on the caller job

```yaml
permissions:
  contents: read
  id-token: write
  attestations: write
```

Binaries get no storage records: `actions/attest` only creates them for a single image pushed to a registry.

#### Caller example

```yaml
jobs:
  binaries:
    permissions:
      contents: read
      id-token: write
      attestations: write
    uses: axolotlcloud/workflows/.github/workflows/go-binaries.yaml@ee2d24ada702e522cad29c2e8d28fd22ed03bea4 # v1.0.0
    with:
      ref: ${{ needs.release-please.outputs.sha }}
      package: ./cmd/jita
      name: jita
```

### `request-release.yaml`

Asks [axolotlcloud/releases](https://github.com/axolotlcloud/releases) to run release-please for the calling repository. It mints a token from the `axolotl-release-trigger` GitHub App, scoped to `axolotlcloud/releases` with `contents: write`, and sends a `repository_dispatch` event (`event_type: release-please`, `client_payload: {"repo": "<owner>/<name>"}`). The calling repository must be listed in that repository's `repos.yaml`.

It takes no inputs and needs no permissions on the caller job. It reads the org variable `RELEASE_TRIGGER_APP_CLIENT_ID` and needs the trigger app's private key passed as a secret.

#### Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `RELEASE_TRIGGER_APP_PRIVATE_KEY` | yes | Private key of the `axolotl-release-trigger` GitHub App |

#### Caller example

```yaml
jobs:
  request-release:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    permissions: {}
    uses: axolotlcloud/workflows/.github/workflows/request-release.yaml@ee2d24ada702e522cad29c2e8d28fd22ed03bea4 # v1.0.0
    secrets:
      RELEASE_TRIGGER_APP_PRIVATE_KEY: ${{ secrets.RELEASE_TRIGGER_APP_PRIVATE_KEY }}
```

## Verifying attestations

Verify artifacts with the [GitHub CLI](https://cli.github.com/), matching the specific signer workflow in this repository:

```sh
# Container image build provenance
gh attestation verify oci://ghcr.io/axolotlcloud/<repo>@sha256:<digest> \
  --repo axolotlcloud/<repo> \
  --signer-workflow axolotlcloud/workflows/.github/workflows/container-image.yaml

# Container image SPDX SBOM
gh attestation verify oci://ghcr.io/axolotlcloud/<repo>@sha256:<digest> \
  --repo axolotlcloud/<repo> \
  --signer-workflow axolotlcloud/workflows/.github/workflows/container-image.yaml \
  --predicate-type https://spdx.dev/Document/v2.3

# Go binary or checksums.txt build provenance
gh attestation verify <name>-linux-amd64 \
  --repo axolotlcloud/<repo> \
  --signer-workflow axolotlcloud/workflows/.github/workflows/go-binaries.yaml
```

To accept attestations signed by any workflow in this repository instead of naming a single workflow file, use `--signer-repo`:

```sh
gh attestation verify oci://ghcr.io/axolotlcloud/<repo>@sha256:<digest> \
  --repo axolotlcloud/<repo> \
  --signer-repo axolotlcloud/workflows
```

## Releases

[axolotlcloud/releases](https://github.com/axolotlcloud/releases) runs [release-please](https://github.com/googleapis/release-please) for this repository from the Conventional Commits on `main`, using this repository's `release-please-config.json` and `.release-please-manifest.json`. After each push to `main`, the `request-release` job asks it to open or update a release pull request that bumps the version and updates `CHANGELOG.md`. Merging that pull request tags `vX.Y.Z` and publishes a GitHub release. Nobody tags by hand.

Callers pin each workflow by full commit SHA, with the release tag as a comment, so Dependabot can update the pin and the comment together:

```yaml
uses: axolotlcloud/workflows/.github/workflows/container-image.yaml@<full commit SHA> # v1.0.0
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
