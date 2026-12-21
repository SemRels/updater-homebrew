# updater-homebrew

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-homebrew?label=version&color=blue)](https://github.com/SemRels/updater-homebrew/releases/latest)
[![CI](https://github.com/SemRels/updater-homebrew/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-homebrew/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-homebrew)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-homebrew/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-homebrew)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-homebrew)](https://api.reuse.software/info/github.com/SemRels/updater-homebrew)

Updates a Homebrew formula for the new release.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-homebrew`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/updater-homebrew
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-homebrew/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-homebrew:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-homebrew:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-homebrew/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/updater-homebrew"
    phase: pre-tag
    args:
      formula_file: "Formula/my-tool.rb"
      url_template: "https://github.com/acme/tool/archive/refs/tags/v{{ .Version }}.tar.gz"
      sha256: "${TARBALL_SHA256}"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `formula_file` | `SEMREL_PLUGIN_FORMULA_FILE` | Required | Path to the Homebrew formula file to update. | None |
| `url_template` | `SEMREL_PLUGIN_URL_TEMPLATE` | Optional | Template used to build the download URL for the new release. | None |
| `sha256` | `SEMREL_PLUGIN_SHA256` | Optional | SHA256 checksum to write into the formula. | None |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Example behavior

The plugin updates the formula version metadata and, when configured, also
refreshes the tarball URL and SHA256 checksum.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-homebrew/
