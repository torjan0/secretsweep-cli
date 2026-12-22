# Changelog

CLI entries only. The full product changelog is at https://secretsweep.com/changelog.

## 0.5.0 (2026-12-21)

- The CLI now includes 644 detection rules for local scans.
- `doctor workstation` and `doctor mcp` now report long credentials, including RSA private keys.
- `secretsweep-cli --help` now lists `doctor mcp` alongside `doctor workstation`.

## 0.4.0 (2026-09-07)

- `secretsweep-cli doctor workstation` now finds plaintext credentials, unencrypted keys, and exposed credential files locally.
- `secretsweep-cli doctor mcp` now reviews MCP and AI agent configuration files for risky declared access.
- `secretsweep-cli dependencies scan` now matches lockfiles and CycloneDX inventories against OSV advisories after consent.
- Summary sync of these checks to a SecretSweep account is available on Pro and Power.

## 0.3.2 (2026-08-13)

- Published at https://get.secretsweep.com; see the product changelog for the entry.
