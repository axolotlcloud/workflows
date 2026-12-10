# workflows

Reusable GitHub Actions workflows shared by Axolotl Cloud repositories to build and attest release artifacts.

Each workflow runs signing in a separate `attest` job that holds `id-token: write` and `attestations: write` but never checks out or executes caller code. Because the `build` job has no `id-token` permission, a compromised build step or dependency cannot mint an OIDC token to sign an arbitrary artifact.

`GITHUB_TOKEN` is automatically available inside called workflows with the permissions granted by the caller job, so callers do not need a `secrets:` block.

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
| `ref` | yes | — | Git ref or tag to check out in the caller repository |
| `files` | no | `docker-bake.hcl` | Newline-separated bake definition files in the caller repository |
| `target` | no | `default` | Bake target to build; it must inherit from `docker-metadata-action` |
| `tags` | no | `""` | Newline-separated tag rules passed to `docker/metadata-action` |
| `tag_name` | no | `""` | Optional semver tag (e.g. `v1.2.3`) used to generate `{{version}}` and `{{major}}.{{minor}}` tags |

At least one of `tags` or `tag_name` must be provided. Platforms and the build context come from the bake file; there are no inputs to override them.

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
    uses: axolotlcloud/workflows/.github/workflows/container-image.yaml@<sha> # vX
    with:
      image: ghcr.io/axolotlcloud/jita
      ref: ${{ needs.release-please.outputs.tag_name }}
      tag_name: ${{ needs.release-please.outputs.tag_name }}
```

### `go-binaries.yaml`

Cross-compiles static Go binaries (`CGO_ENABLED=0`, `-trimpath`, `-ldflags="-s -w"`) into `dist/<name>-<os>-<arch>` with `checksums.txt`, uploads them as a workflow artifact, verifies the checksums in an isolated job, and publishes SLSA build provenance attestations covering the binaries and `checksums.txt`.

#### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `ref` | yes | — | Git ref or tag to check out in the caller repository |
| `package` | yes | — | Go package path to build (e.g. `./cmd/jita`) |
| `name` | yes | — | Binary filename prefix (outputs `<name>-<os>-<arch>`) |
| `platforms` | no | `linux/amd64 linux/arm64 darwin/amd64 darwin/arm64` | Space-separated `GOOS/GOARCH` targets |
| `go-version-file` | no | `go.mod` | Path to `go.mod` or `go.work` specifying the Go version |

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
    uses: axolotlcloud/workflows/.github/workflows/go-binaries.yaml@<sha> # vX
    with:
      ref: ${{ needs.release-please.outputs.tag_name }}
      package: ./cmd/jita
      name: jita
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

## License

Apache License 2.0. See [LICENSE](LICENSE).
