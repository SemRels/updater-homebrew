# updater-homebrew

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-homebrew?label=version&color=blue)](https://github.com/SemRels/updater-homebrew/releases/latest)
[![CI](https://github.com/SemRels/updater-homebrew/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-homebrew/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-homebrew)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-homebrew/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-homebrew)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-homebrew)](https://api.reuse.software/info/github.com/SemRels/updater-homebrew)

Updates a Homebrew formula for the new release.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-homebrew`. semrel starts the binary and talks to it over the
semrel gRPC plugin protocol (see [Protocol](#protocol)). Install the binary in
`~/.semrel/plugins/` or anywhere on your `$PATH`.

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

Every option can be set as an entry under `args` in `.semrel.yaml`; semrel
passes the entries to the plugin as plugin configuration. You can also set the
environment variable shown in the table (for example as a CI secret) instead of
using `args`. When both are set, `args` wins.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `formula_file` | `SEMREL_PLUGIN_FORMULA_FILE` | Required | Path to the Homebrew formula file to update. | None |
| `url_template` | `SEMREL_PLUGIN_URL_TEMPLATE` | Optional | Template used to build the download URL for the new release. | None |
| `sha256` | `SEMREL_PLUGIN_SHA256` | Optional | SHA256 checksum to write into the formula. | None |

## Release context used

semrel sends the release context with every call. The plugin reads these
values only from the release context, never from the process environment.

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Example behavior

The plugin updates the formula version metadata and, when configured, also
refreshes the tarball URL and SHA256 checksum.

## Usage

Configure the plugin in `.semrel.yaml` (see [Configuration](#configuration))
and run `semrel release` or `semrel release --dry-run`. To try the plugin on
its own, call it through semrel:

```sh
semrel plugin call ./bin/plugin --phase pre-tag --version 1.2.3 --arg file=Formula/my-tool.rb --dry-run
```

`semrel plugin call` starts the plugin like a release does, calls
`FilesUpdaterPlugin.UpdateFiles` and prints the plugin output (`--json` prints
the full response). Running the binary directly only supports `--version` and
`--info`; anything else prints a hint and exits with code 2.

## Protocol

The plugin speaks only the semrel gRPC plugin protocol ([ADR-001]). It needs a
semrel core with gRPC plugin support ([SemRels/semrel#432]); the legacy
environment-variable/stdout protocol is no longer supported. It serves
`FilesUpdaterPlugin.UpdateFiles` (the changed files in `updated_files`, the
diff or result message in `report.output`) and `MetadataPlugin.GetInfo`.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-homebrew/
[ADR-001]: https://github.com/SemRels/semrel-api#readme
[SemRels/semrel#432]: https://github.com/SemRels/semrel/pull/432
