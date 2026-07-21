# Codexminusminus

<p align="center">
  <img src="docs/images/codex-plus-plus.png" alt="Codexminusminus 图标" width="160">
</p>

<p align="center">
  中文 | <a href="README_EN.md">English</a>
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/github/v/release/hajimi-kun/Codexminusminus">
  <img alt="Stars" src="https://img.shields.io/github/stars/hajimi-kun/Codexminusminus">
  <img alt="License" src="https://img.shields.io/github/license/hajimi-kun/Codexminusminus">
  <img alt="Rust" src="https://img.shields.io/badge/rust-1.85%2B-orange">
  <img alt="Tauri" src="https://img.shields.io/badge/tauri-2.x-24C8DB">
</p>

Codexminusminus 是 [CodexPlusPlus](https://github.com/BigPizzaV3/CodexPlusPlus) 的社区二开版本，目标是移除不必要的推广内容、修复实际使用中遇到的配置问题，并逐步提高供应商切换和本地配置管理的可靠性。

本项目不是 OpenAI、ChatGPT、Codex 或 CodexPlusPlus 的官方项目。

## 当前状态

`v0.1.0` 是首个源码预览版，尚未提供经过完整验证的安装包。

- 已完整移除广告、赞助、推荐页面和远端广告列表拉取。
- 已归档每模型上下文窗口功能的设计与实现资料。
- 已定位供应商切换可能破坏 `config.toml` 的问题，源码修复仍在进行。
- 应用名、安装包名、部分状态目录和自动更新逻辑暂时仍沿用上游 Codex++，后续逐步解耦。

在配置切换修复完成前，请备份 `~/.codex/config.toml`、`~/.codex/auth.json` 和 `~/.codex-session-delete/settings.json`，不要把本预览版直接用于唯一的日常配置。

## 与上游的主要差异

- 无广告、无赞助商卡片、无推荐内容和赞赏入口。
- 使用 `model_catalog_json` 支持按模型配置上下文窗口与自动压缩阈值。
- 将二开调研、设计、计划和完成报告集中归档在 `docs/codexminusminus/`。
- 以配置安全、可恢复写入和个人日常使用体验为后续开发重点。

## 核心能力

- 官方登录、混合 API、纯 API 和聚合供应商配置。
- Responses / Chat Completions 协议与本地转换。
- 模型列表、模型测试、上下文窗口和自动压缩阈值。
- MCP Server、Skill 和 Plugin 的管理与按供应商选择。
- 会话扫描、批量删除、Markdown 导出、Token 用量和备份。
- Codex 界面增强、用户脚本、项目移动和诊断工具。

真实 API Key 只应保存在本机。请勿将 `auth.json`、完整配置、日志中的凭据或包含密钥的截图提交到仓库和 Issue。

## 已知问题

供应商切换可能生成 Codex 无法加载的配置，已确认的根因包括：

- `model_catalog_json` 被写成官方 Codex 不接受的相对路径。
- 已污染的 `node_repl` MCP 配置被持久化后反复写回 live 配置。

完整分析和临时止血方法见：[config.toml 切换崩溃问题](docs/codexminusminus/research/02-config-toml-切换崩溃问题.md)。

## 开发

前端：

```bash
cd apps/codex-plus-manager
npm ci
npm run check
npm test
npm run vite:build
```

Rust：

```bash
cargo fmt --all -- --check
cargo test
cargo build --release
```

主要结构：

```text
apps/
  codex-plus-launcher/          桌面应用启动入口
  codex-plus-manager/           React + Tauri 管理工具
assets/inject/
  renderer-inject.js            Codex 渲染端增强脚本
crates/
  codex-plus-core/              配置、启动、注入、更新与桥接逻辑
  codex-plus-data/              会话数据、导出与 Provider 同步
docs/codexminusminus/           本 fork 的调研、设计、计划与报告
```

## 项目文档

- [二开文档索引](docs/codexminusminus/README.md)
- [每模型上下文窗口调研](docs/codexminusminus/research/01-调研结果.md)
- [config.toml 切换崩溃问题](docs/codexminusminus/research/02-config-toml-切换崩溃问题.md)
- [完全移除广告与赞助内容报告](docs/codexminusminus/reports/2026-07-21-完全移除广告与赞助内容.md)

## 上游与许可证

本项目保留上游 Git 历史，以便审计改动和同步安全修复。原始项目版权归 BigPizzaV3 及其贡献者所有；Codexminusminus 的新增修改由本项目贡献者维护。

项目继续使用 [GNU Affero General Public License v3.0](LICENSE)，SPDX 标识为 `AGPL-3.0-only`。分发修改版本或通过网络提供服务时，应按 AGPLv3 提供对应源代码。

许可证不授予 OpenAI、ChatGPT、Codex 或其他第三方商标及资源的权利。

## 兼容性说明

本项目依赖官方 Codex 桌面应用的页面结构、CDP 行为和本地数据格式。官方应用更新后，部分功能可能需要同步适配；修改供应商配置或本地会话数据前请保留备份。
