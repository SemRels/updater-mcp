# updater-mcp

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-mcp?label=version&color=blue)](https://github.com/SemRels/updater-mcp/releases/latest)
[![CI](https://github.com/SemRels/updater-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-mcp/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-mcp)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-mcp/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-mcp)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-mcp)](https://api.reuse.software/info/github.com/SemRels/updater-mcp)

Updates the release version in [Model Context Protocol
(MCP)](https://modelcontextprotocol.io) registry
[`server.json`](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/generic-server-json.md)
manifests and, optionally, pinned references to your server in MCP client
configurations (`.mcp.json`, `mcp.json`, `.vscode/mcp.json`).

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-mcp`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/updater-mcp
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-mcp/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-mcp:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-mcp:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-mcp/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

Minimal setup — update `server.json` in the repository root:

```yaml
plugins:
  - uses: "@semrel/updater-mcp"
    phase: pre-tag
```

Multiple manifests, only some packages, and pinned client configs:

```yaml
plugins:
  - uses: "@semrel/updater-mcp"
    phase: pre-tag
    args:
      files:
        - "server.json"
        - "servers/**/server.json"
        - ".mcp.json"
        - ".vscode/mcp.json"
      update_packages: "true"
      package_identifiers:
        - "@acme/weather-mcp"
        - "ghcr.io/acme/*"
      pin_references: "true"
      package_name:
        - "@acme/weather-mcp"
        - "ghcr.io/acme/weather-mcp"
      optional: "true"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`. List options accept a YAML list, a JSON array, or
comma, semicolon or newline separated values.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `files` | `SEMREL_PLUGIN_FILES` | Optional | Paths or [doublestar](https://github.com/bmatcuk/doublestar) globs to update. Files with a top-level `mcpServers`/`servers` object are treated as MCP client configs, everything else as `server.json`. Globs skip `node_modules` and `.git`. `file` is accepted as a single-file alias. | `server.json` |
| `update_packages` | `SEMREL_PLUGIN_UPDATE_PACKAGES` | Optional | Update `packages[].version` and the tag of OCI `packages[].identifier` (`ghcr.io/acme/srv:1.2.3`). | `true` |
| `package_identifiers` | `SEMREL_PLUGIN_PACKAGE_IDENTIFIERS` | Optional | Only update packages whose `identifier` matches one of these exact values or globs. OCI identifiers are matched without their tag. | all packages |
| `pin_references` | `SEMREL_PLUGIN_PIN_REFERENCES` | Optional | Rewrite pinned references to your server in MCP client configs. When disabled, client configs listed in `files` are skipped with a warning. | `false` |
| `package_name` | `SEMREL_PLUGIN_PACKAGE_NAME` | Optional | Package names / image references whose pins are rewritten. | identifiers of matching `server.json` packages |
| `strip_prefix` | `SEMREL_PLUGIN_STRIP_PREFIX` | Optional | Strip `SEMREL_TAG_PREFIX` and a leading `v` from the release version. Existing values with a `v` prefix (e.g. image tag `v1.2.3`) keep it. | `true` |
| `optional` | `SEMREL_PLUGIN_OPTIONAL` | Optional | Skip files/globs that match nothing with a warning instead of failing. | `false` |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. Must be a valid [SemVer 2.0.0](https://semver.org) version. |
| `SEMREL_NEXT_VERSION` | Fallback when `SEMREL_VERSION` is empty. |
| `SEMREL_TAG_PREFIX` | Stripped from the version when `strip_prefix` is enabled. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Example behavior

### `server.json` (MCP registry manifest)

| Field | Updated when |
| --- | --- |
| `version` (top level) | Always. A missing or non-string `version` is an error. |
| `packages[].version` | `update_packages` is true and the package matches `package_identifiers`. |
| `packages[].identifier` tag (`registryType: oci`) | Same as above and the identifier carries a concrete version tag. `latest` and digest references (`@sha256:…`) are left untouched. |

`_meta`, `remotes` and all other fields are never modified. `mcpb` packages keep
their download URL because it is bound to `fileSha256`; a warning is printed
when the URL contains the old version so your build can regenerate both.

Before / after with version `1.2.3`:

```diff
-  "version": "1.0.0",
+  "version": "1.2.3",
   "packages": [
     {
       "registryType": "npm",
       "identifier": "@acme/weather-mcp",
-      "version": "1.0.0",
+      "version": "1.2.3",
       "transport": { "type": "stdio" }
     },
     {
       "registryType": "oci",
-      "identifier": "ghcr.io/acme/weather-mcp:v1.0.0",
+      "identifier": "ghcr.io/acme/weather-mcp:v1.2.3",
       "transport": { "type": "stdio" }
     }
```

### MCP client configs (`pin_references: true`)

Inside `mcpServers` (Claude Code, Claude Desktop, Cursor) or `servers` (VS
Code), the plugin rewrites `command` and `args` tokens that pin one of the
configured package names to a concrete version:

| Form | Example |
| --- | --- |
| npm / `npx` | `@acme/weather-mcp@1.0.0` → `@acme/weather-mcp@1.2.3` |
| PyPI / `uvx` | `weather-mcp==1.0.0` or `weather-mcp@1.0.0` |
| OCI / `docker run` | `ghcr.io/acme/weather-mcp:1.0.0` (Docker Hub names match with or without `docker.io/`) |

Unpinned (`@latest`), range (`^1.0.0`, `>=1.0`) and digest references, other
servers' packages and `env` values are never modified. `package.json`'s
`mcpName` is a server name, not a version, and is not touched.

### Formatting

Edits are applied as in-place replacements of the affected JSON string literals.
Key order, indentation (spaces or tabs), line endings, escapes and a missing
final newline are preserved byte-for-byte; only the version strings change.

## Dry-run

With `SEMREL_DRY_RUN=true` the plugin writes nothing, prints a unified diff of
every change on stdout, `[dry-run]` log lines on stderr and a machine-readable
`plugin_dry_run_summary={...}` line listing each file, its kind and the changed
JSON paths.

## Errors

The plugin exits non-zero when the version is missing or not valid SemVer, a
configured file or glob matches nothing (unless `optional: true`), a file is not
a JSON object, a `server.json` has no string `version`, or `pin_references` is
enabled without `package_name` and without any `server.json` package to derive
it from.

## Local development

```bash
go test ./...
go vet ./...
golangci-lint run
go test ./internal/plugin -run TestGolden -update   # regenerate golden files
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-mcp/
