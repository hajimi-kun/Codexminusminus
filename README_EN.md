# Codexminusminus

<p align="center">
  <img src="docs/images/codex-plus-plus.png" alt="Codexminusminus icon" width="160">
</p>

<p align="center">
  <a href="README.md">中文</a> | English
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/github/v/release/hajimi-kun/Codexminusminus">
  <img alt="Stars" src="https://img.shields.io/github/stars/hajimi-kun/Codexminusminus">
  <img alt="License" src="https://img.shields.io/github/license/hajimi-kun/Codexminusminus">
  <img alt="Rust" src="https://img.shields.io/badge/rust-1.85%2B-orange">
  <img alt="Tauri" src="https://img.shields.io/badge/tauri-2.x-24C8DB">
</p>

Codexminusminus is a community derivative of [CodexPlusPlus](https://github.com/BigPizzaV3/CodexPlusPlus). It removes unnecessary promotional content, fixes configuration problems found in daily use, and aims to make provider switching and local configuration management more reliable.

This is not an official project of OpenAI, ChatGPT, Codex, or CodexPlusPlus.

## Current Status

`v0.1.0` is the first source preview. No fully validated installer is available yet.

- Ads, sponsorships, recommendation pages, and remote ad-list fetching have been removed.
- Design and implementation notes for per-model context windows have been archived.
- A provider-switching bug that can corrupt `config.toml` has been diagnosed; the source fix is still in progress.
- Application names, package names, some state directories, and update logic still use the upstream Codex++ naming and will be separated gradually.

Until configuration switching is fixed, back up `~/.codex/config.toml`, `~/.codex/auth.json`, and `~/.codex-session-delete/settings.json`. Do not use this preview as the only copy of your daily configuration.

## Main Differences From Upstream

- No ads, sponsor cards, recommendation content, or donation entry points.
- Per-model context windows and auto-compact limits through `model_catalog_json`.
- Fork-specific research, designs, plans, and reports under `docs/codexminusminus/`.
- Future development prioritizes configuration safety, recoverable writes, and practical daily use.

## Core Capabilities

- Official login, mixed API, pure API, and aggregate provider profiles.
- Responses / Chat Completions protocols and local conversion.
- Model lists, model tests, context windows, and auto-compact limits.
- MCP Server, Skill, and Plugin management with per-provider selection.
- Session scanning, bulk deletion, Markdown export, token usage, and backups.
- Codex UI enhancements, user scripts, project movement, and diagnostics.

Real API keys should remain local. Never commit `auth.json`, complete private configurations, credentials from logs, or screenshots containing keys.

## Known Issues

Provider switching can generate a configuration that Codex cannot load. Confirmed causes include:

- `model_catalog_json` is written as a relative path rejected by the official Codex client.
- A corrupted `node_repl` MCP entry can be persisted and repeatedly written back into the live configuration.

See the Chinese [config.toml switching investigation](docs/codexminusminus/research/02-config-toml-切换崩溃问题.md) for the full analysis and temporary recovery steps.

## Development

Frontend:

```bash
cd apps/codex-plus-manager
npm ci
npm run check
npm test
npm run vite:build
```

Rust:

```bash
cargo fmt --all -- --check
cargo test
cargo build --release
```

Project structure:

```text
apps/
  codex-plus-launcher/          Desktop application launcher
  codex-plus-manager/           React + Tauri manager
assets/inject/
  renderer-inject.js            Codex renderer enhancement script
crates/
  codex-plus-core/              Configuration, launch, injection, update, and bridge logic
  codex-plus-data/              Session data, export, and Provider Sync
docs/codexminusminus/           Fork-specific research, designs, plans, and reports
```

## Project Documentation

- [Fork documentation index](docs/codexminusminus/README.md)
- [Per-model context window research](docs/codexminusminus/research/01-调研结果.md)
- [config.toml switching investigation](docs/codexminusminus/research/02-config-toml-切换崩溃问题.md)
- [Ad and sponsorship removal report](docs/codexminusminus/reports/2026-07-21-完全移除广告与赞助内容.md)

## Upstream and License

The upstream Git history is preserved for auditing changes and synchronizing security fixes. Copyright in the original project remains with BigPizzaV3 and its contributors. New Codexminusminus changes are maintained by this project's contributors.

The project remains licensed under the [GNU Affero General Public License v3.0](LICENSE), SPDX identifier `AGPL-3.0-only`. Modified distributions and network services must provide corresponding source code as required by AGPLv3.

The license does not grant rights to OpenAI, ChatGPT, Codex, or other third-party trademarks and assets.

## Compatibility

This project depends on the official Codex desktop application's page structure, CDP behavior, and local data formats. Official application updates may require compatibility changes. Keep backups before modifying provider configuration or local session data.
