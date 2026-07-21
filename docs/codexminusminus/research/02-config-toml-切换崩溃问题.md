# 供应商切换导致 config.toml 崩溃问题说明

> 状态：已定位，**源码未修**（供二开修复参考）
> 日期：2026-07-21
> 关联现象：官方 Codex / Codex CLI 切换供应商后无法启动，报 `config could not be loaded`
> 上游项目：BigPizzaV3/CodexPlusPlus
> 本仓库：Codexminusminus（fork）

---

## 1. 现象

### 1.1 用户侧表现

- 在 **Codex++ 管理工具** 中切换供应商（relay profile）后，官方 Codex 桌面端 / CLI 打不开。
- `codex doctor` 失败：`config could not be loaded`。
- 典型错误信息（CLI）：

```text
Error: C:\Users\<user>\.codex\config.toml:…: invalid transport

Caused by:
    AbsolutePathBuf deserialized without a base path
    in `model_catalog_json`
```

或：

```text
invalid transport
```

（MCP `node_repl` 结构被写坏时也会触发。）

### 1.2 旁证

- `~/.codex/backups/codex-plus-live-<timestamp>/` 每次切换都会留下 live 快照。
- 对比多次备份可见：
  - `model_catalog_json` 在「相对路径 / 绝对路径 / 缺失」间抖动；
  - `[mcp_servers.node_repl]` 时好时坏（`command` 丢失、env 键平铺到父表）。

### 1.3 与「只修 live config.toml」的关系

只改 `~/.codex/config.toml` **不够**。
切换时会从 `~/.codex-session-delete/settings.json` 重新组装并 **整文件覆盖** live 配置。
若 `settings.json` 里的 context / profile 已污染，下次一切换又会写坏。

---

## 2. 架构背景（写 config 的路径）

### 2.1 关键模块

| 文件 | 职责 |
|------|------|
| `crates/codex-plus-core/src/relay_switch.rs` | 切换入口：备份 live → 回填旧 profile → 应用新 profile |
| `crates/codex-plus-core/src/relay_config.rs` | 合并 common/context、生成 catalog、原子写 `config.toml` / `auth.json` |
| `crates/codex-plus-core/src/settings.rs` | `RelayProfile` / `BackendSettings` 与 settings 持久化 |
| `crates/codex-plus-core/src/model_catalog.rs` | 读取 catalog（**自己**会把相对路径 `home.join`） |
| `crates/codex-plus-core/src/paths.rs` | settings 默认路径：`~/.codex-session-delete/settings.json` |
| `crates/codex-plus-core/src/codex_home.rs` | Codex home：`CODEX_HOME` 或 `~/.codex` |

### 2.2 切换流水线

```text
switch_relay_profile_in_home
  ├─ LiveFilesSnapshot(config.toml, auth.json)
  ├─ backfill 旧 active profile（从 live 扣 common 后写回 profile）
  ├─ SettingsStore.save
  └─ apply_relay_profile_to_home_with_switch_rules_and_computer_use_guard
        ├─ complete_relay_profile_config(profile)
        ├─ merge_common_config_into_config(profile + common/context)
        ├─ preserve_unmanaged_live_context_entries
        ├─ apply_context_limits_to_config
        ├─ apply_model_catalog_to_config          ← Bug A
        └─ write_codex_live_atomic               ← 覆盖 ~/.codex/config.toml
```

### 2.3 配置分层（设计意图）

| 存储字段（settings.json） | 含义 |
|---------------------------|------|
| `relayProfiles[].configContents` | 该供应商独立 TOML（model / provider / base_url 等） |
| `relayCommonConfigContents` | 跨供应商通用根配置（sandbox、tui、otel…） |
| `relayContextConfigContents` | 托管的 MCP / skills / plugins |
| `relayProfiles[].contextSelection` | 该 profile 选用哪些 context id |

设计是合理的；崩溃来自 **写入细节** 和 **被污染的 context 快照**。

---

## 3. 根因 A：`model_catalog_json` 写相对路径

### 3.1 源码位置

`crates/codex-plus-core/src/relay_config.rs` → `apply_model_catalog_to_config`

核心逻辑（摘要）：

```rust
let catalog_relative = format!(
    "model-catalogs/{}.json",
    sanitize_catalog_filename(&profile.id)
);
// 文件写到 home.join(&catalog_relative) —— 磁盘路径正确
// 但 config.toml 里写入的是相对路径：
doc["model_catalog_json"] = toml_edit::value(catalog_relative);
```

### 3.2 为何 Codex++ 自己没事、官方 Codex 会炸

| 组件 | 行为 |
|------|------|
| Codex++ `model_catalog.rs::resolve_config_path` | 相对路径 → `home.join(path)`，能读 |
| 官方 Codex CLI（如 0.145.x） | 将 `model_catalog_json` 反序列化为 `AbsolutePathBuf`，**拒绝相对路径** |

错误：`AbsolutePathBuf deserialized without a base path in model_catalog_json`。

### 3.3 现有「保留」逻辑

同函数内还有：

1. profile / 当前文本里若已有 **不等于** `model-catalogs/<本 profile id>.json` 的指针 → 不覆盖；
2. live 上若是「非本工具管理」的 external catalog → 原样保留；
3. 测试 `apply_relay_profile_preserves_user_model_catalog_json` 锁定了「用户绝对路径不被覆盖」。

因此：

- 用户手写绝对路径时往往正常；
- **本工具自己生成** 的指针仍是相对路径 → 与新版 Codex 不兼容。

### 3.4 建议修复（二开）

1. 写入时改为绝对路径（建议统一 `/`）：

```rust
let catalog_path = home.join(&catalog_relative);
// ... write catalog_json ...
let catalog_abs = catalog_path
    .to_string_lossy()
    .replace('\\', "/");
doc["model_catalog_json"] = toml_edit::value(catalog_abs);
```

2. 比较「是否为本工具管理的 catalog」时，同时识别：
   - `model-catalogs/xxx.json`（相对）
   - `{CODEX_HOME}/model-catalogs/xxx.json`（绝对）

3. 回归测试（`tests/relay_config.rs`）：

   - 生成后 `model_catalog_json` 必须是 absolute（Windows 下含盘符或 UNC）；
   - 磁盘文件仍在 `home/model-catalogs/<id>.json`；
   - 保留用户自定义 external catalog 的行为不变。

4. 可选：启动 / 切换后跑一次「mini validate」：用与 Codex 相近的规则校验 TOML（至少检查 `model_catalog_json` 可解析为绝对路径）。

---

## 4. 根因 B：`node_repl` MCP 结构被污染后反复写回

### 4.1 坏结构 vs 好结构

**坏（会 `invalid transport`）**：

```toml
[mcp_servers.node_repl]
enabled = true
NODE_REPL_NATIVE_PIPE_CONNECT_TIMEOUT_MS = "1000"
NODE_REPL_NODE_PATH = '...'
# env 键平铺在父表；无 command / args
```

**好（官方 Codex 可加载）**：

```toml
[mcp_servers.node_repl]
args = []
command = 'C:\...\node_repl.exe'
startup_timeout_sec = 120

[mcp_servers.node_repl.env]
NODE_REPL_NATIVE_PIPE_CONNECT_TIMEOUT_MS = "1000"
NODE_REPL_NODE_PATH = '...'
# ...
```

### 4.2 污染存放在哪

本机实测污染在：

```text
~/.codex-session-delete/settings.json
  └─ relayContextConfigContents
       └─ [mcp_servers.node_repl]   ← 已是坏结构
```

切换时 `merge_common_config_into_config` 把 context merge 进目标 config，
于是 **每次切换都把坏 node_repl 写回** `~/.codex/config.toml`。

### 4.3 为何会进入 context

可能路径（二开时需再钉死一条主因）：

1. 从 live `config.toml` 采集/同步 context 时，某次 live 已被官方桌面或其它工具改成畸形结构；
2. `list_context_entries` / `table_body_to_string` + 再 upsert 的 round-trip 对嵌套 `[mcp_servers.x.env]` 不够稳；
3. 把 **高度本机路径依赖** 的 `node_repl` 放进「可切换 context」本身就不合适——runtime 路径、pipe 名会变，一回填就脏。

相关代码：

- `list_context_entries_for_table` / `table_body_to_string`
- `upsert_context_entry_in_common_config`
- `merge_common_config_into_config` / `preserve_unmanaged_live_context_entries`

### 4.4 建议修复（二开）

**短期（产品策略）**

- 默认 **不要** 把 `node_repl` 放进 `relayContextConfigContents`；
- 切换时对 `node_repl`：要么完整保留 live 原块，要么按当前 Codex runtime 重建，禁止半残 merge。

**中期（写入校验）**

在 `write_codex_live_atomic` 之前增加 `validate_mcp_stdio_servers`：

- 凡 `mcp_servers.*` 视为 stdio 的，必须有非空 `command`（除非显式 `enabled = false`）；
- 若父表出现 `NODE_REPL_*` / `SKY_CUA_*` / `BROWSER_USE_*` 等 env 风格键，自动挪到 `.env` 子表；
- 校验失败：拒绝写盘并回滚，或自动从「上一份合法 backup」恢复。

**长期（数据迁移）**

- 启动管理器时扫描 `relayContextConfigContents`，修复或剔除畸形 `node_repl`；
- 迁移日志写到 `~/.codex-session-delete/codex-plus.log`。

### 4.5 用户侧临时止血（不改代码）

1. 编辑 `~/.codex-session-delete/settings.json`：
   - 修正 / 删除 `relayContextConfigContents` 中的 `[mcp_servers.node_repl]`；
   - 或从各 profile 的 `contextSelection.mcpServers` 去掉 `node_repl`。
2. 用已知良好的 live 配置恢复 `~/.codex/config.toml`。
3. 再切换供应商验证。

（仓库外可自备 `~/.codex/config.stable.toml` + 修复脚本，但 **挡不住** 带毒 context 的下一次切换。）

---

## 5. 次要问题：切换时 MCP 丢失

### 5.1 机制

- 托管 MCP 只来自 `relayContextConfigContents` + `contextSelection`；
- 未选中的 id 在 `filter_common_config_for_selection` 中被丢掉；
- `preserve_unmanaged_live_context_entries` 只保留「不在 managed 集合」的 live 条目。

因此若 context 里只有 `node_repl` + `fastctx`，而 `zotero` / `time` 只在 live 里且后来也被标成 managed 或被覆盖，切换后会丢。

### 5.2 建议

- 文档/UI 明确：「context 勾选 = 该供应商最终 MCP 白名单（再加 unmanaged live）」；
- 或提供「切换时合并 live 全部 MCP」开关，默认更保守。

---

## 6. 复现步骤（开发机）

1. 准备含 `gpt-5.6-*` 或带后缀窗口的 `model_list`，触发 catalog 生成。
2. 在管理器切换到该 pureApi 供应商。
3. 检查 `~/.codex/config.toml`：
   - 若出现 `model_catalog_json = "model-catalogs/....json"`（相对）→ 复现 A。
4. 在 `settings.json` 的 `relayContextConfigContents` 放入坏 `node_repl`（无 `command`）。
5. 再切换任意供应商 → live 被污染 → 复现 B。
6. 运行：

```powershell
codex doctor
# 或
codex mcp list
```

预期：修复前失败；修复后 `config loaded` 且 MCP 列表正常。

---

## 7. 回归测试清单

| ID | 断言 |
|----|------|
| T1 | `apply_model_catalog_to_config` 写入的 `model_catalog_json` 为绝对路径 |
| T2 | catalog 文件落在 `home/model-catalogs/<sanitized-id>.json` |
| T3 | 用户 external catalog 绝对路径不被覆盖（保持现有测试） |
| T4 | 从「相对指针」升级到「绝对指针」后，仍识别为「本工具管理」并可刷新 |
| T5 | merge 带坏 `node_repl` 的 context 时，写盘前被修复或拒绝 |
| T6 | 合法 `command` + `[env]` 的 `node_repl` round-trip 不丢字段 |
| T7 | 切换 profile 后 `codex mcp list` 风格解析不报 `invalid transport`（可用 fixture 模拟） |

现有相关测试文件：

- `crates/codex-plus-core/tests/relay_config.rs`
  （`apply_relay_profile_preserves_user_model_catalog_json` 等）
- `crates/codex-plus-core/tests/model_catalog.rs`
- `crates/codex-plus-core/tests/relay_switch.rs`

---

## 8. 建议改动优先级

| 优先级 | 项 | 工作量 | 收益 |
|--------|----|--------|------|
| P0 | catalog 写绝对路径 | 小 | 立刻兼容新版 Codex |
| P0 | 写盘前 MCP stdio 校验 / 自动修复 node_repl | 中 | 消灭 invalid transport |
| P1 | settings 启动时迁移清理坏 context | 中 | 老用户一次修好 |
| P1 | `node_repl` 默认不进 context | 小 | 减少脏数据来源 |
| P2 | 切换后可选调用 `codex doctor` 或内置 validate | 中 | 失败可自动回滚 |

---

## 9. 相关路径速查

```text
# 本仓库
crates/codex-plus-core/src/relay_switch.rs
crates/codex-plus-core/src/relay_config.rs   # apply_model_catalog_to_config, merge_*, write_codex_live_atomic
crates/codex-plus-core/src/model_catalog.rs  # resolve_config_path
crates/codex-plus-core/src/settings.rs
crates/codex-plus-core/tests/relay_config.rs

# 运行时（用户机器）
~/.codex/config.toml
~/.codex/auth.json
~/.codex/model-catalogs/
~/.codex/backups/codex-plus-live-*/
~/.codex-session-delete/settings.json        # 毒源常在这里
~/.codex-session-delete/codex-plus.log
```

---

## 10. 决策记录（二开时注意）

1. **不要假设** Codex 会像本工具一样把相对 `model_catalog_json` 接到 `CODEX_HOME` 上；以官方反序列化约束为准。
2. **profile 供应商配置** 与 **本机 MCP runtime** 应严格分层；后者不宜整坨放进可切换 context。
3. 任何「整文件覆盖 config.toml」的路径，写盘前必须有 **与 Codex 对齐的校验**，失败应回滚到 `LiveFilesSnapshot`（`relay_switch.rs` 已有失败回滚骨架，可复用）。
4. 修 catalog 路径时同步改测试；避免只改生产逻辑导致 `preserves_user_model_catalog_json` 类测试误报。

---

## 11. 变更历史

| 日期 | 说明 |
|------|------|
| 2026-07-21 | 初稿：根据 live 崩溃、`codex doctor`、settings.json 与源码对照完成根因分析 |
