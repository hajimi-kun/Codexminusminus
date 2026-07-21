# Codexminusminus 文档

本目录集中保存 Codexminusminus 相对上游 CodexPlusPlus 的二开资料。

## 目录

- `plans/`：尚未完成或用于追踪实施过程的计划。
- `specs/`：功能需求、行为约束与技术设计。
- `research/`：问题调研、实验记录与外部资料。
- `reports/`：阶段性完成报告与验证结论。

## 维护约定

1. 上游原有文档保持原位，减少同步上游时的冲突。
2. 新增二开文档放入本目录，并按内容类型归档。
3. 计划完成后保留原计划，同时在 `reports/` 中记录实现与验证结果。
4. Bug 文档应包含复现步骤、根因、修复方案和回归测试。
5. 涉及长期架构取舍时，在文档中明确记录背景、决定与后果。

## 当前主题

- 按模型粒度配置上下文窗口与自动压缩阈值。
- 通过模型列表后缀生成并注入 `model_catalog_json`。
- 保持现有 profile 单值配置兼容，新增能力采用 opt-in 方式。
- 二开 fork 默认 **无广告 / 无强制赞助展示**（见 `reports/2026-07-21-完全移除广告与赞助内容.md`）。

## 已知问题（二开优先）

- `research/02-config-toml-切换崩溃问题.md`：供应商切换后官方 Codex 无法加载 `config.toml`（相对路径 `model_catalog_json`、污染的 `node_repl` context）。
