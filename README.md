# SecretSweep CLI releases

Release archives and checksums for `secretsweep-cli`, the SecretSweep command-line tool. This repository holds no source code. Archives are attached to releases here starting with 0.5.0, each a byte for byte copy of the file published at https://get.secretsweep.com, with its SHA-256 sidecar.

## Install

```sh
curl -sSL https://get.secretsweep.com/install.sh | sh
```

The installer picks the archive for your platform, verifies its SHA-256 checksum before extracting, and writes `secretsweep-cli` to `/usr/local/bin` or `~/.local/bin`. Set `INSTALL_DIR` to choose another directory and `SECRETSWEEP_CLI_VERSION` to pin a version. Local scanning works without an account.

## Manual download

Each version has five archives, served from `https://get.secretsweep.com/cli/<version>/`: Linux (amd64, arm64) and macOS (amd64, arm64) as `.tar.gz`, Windows (amd64) as `.zip`. Verify before extracting:

```sh
VERSION=0.5.0
BASE=https://get.secretsweep.com/cli/$VERSION
curl -fsSLO "$BASE/secretsweep-cli_${VERSION}_linux_amd64.tar.gz"
curl -fsSLO "$BASE/secretsweep-cli_${VERSION}_linux_amd64.tar.gz.sha256"
sha256sum -c "secretsweep-cli_${VERSION}_linux_amd64.tar.gz.sha256"
tar -xzf "secretsweep-cli_${VERSION}_linux_amd64.tar.gz"
./secretsweep-cli version
```

When a version is also attached to a release here, the checksums must match in both places.

## What the CLI does

- `scan --staged`, `scan --file <path>`, `scan --dir <path>`: scans for leaked credentials with text, JSON, or SARIF output and a severity threshold.
- `install`: writes a git pre-commit hook that runs the scan on staged changes.
- `doctor workstation`: finds plaintext credentials, unencrypted keys, and exposed credential files on the local machine.
- `doctor mcp`: reviews MCP and AI agent configuration files for risky declared access.
- `dependencies scan`: matches lockfiles and CycloneDX inventories against OSV advisories, after showing the exact package coordinates and asking for consent to query api.osv.dev.
- `workbench sync --report <normalized.json>`: sends a redacted summary of a local check to a Pro or Power account, after showing what it contains.
- `login --api-key-stdin`: verifies an API key for a Pro or Power account; set `SECRETSWEEP_API_KEY` to have the installer store it.
- `version`: prints the version, commit, and build date.

The doctor and dependency checks read their inputs locally. Only the dependency sweep sends package coordinates to api.osv.dev, after consent. A summary reaches SecretSweep only when you run a sync.

Documentation: https://secretsweep.com/docs/cli
Tool pages: https://secretsweep.com/tools
Changelog: https://secretsweep.com/changelog

## Reporting problems

- Bugs and questions about the CLI: open an issue in this repository.
- Security reports: `security@secretsweep.com` (see https://secretsweep.com/security).
- Account and billing: `support@secretsweep.com`.

## Terms

Use of the CLI is governed by the SecretSweep Terms of Service (https://secretsweep.com/terms) and Privacy Policy (https://secretsweep.com/privacy).
