# 依赖安全审计（2026-12-07）

本次检查项目的 npm 锁文件和 Tauri/Rust 锁文件，使用 npm 官方漏洞服务，并刷新 RustSec 数据库。数据库最新提交为 `7720381ba9643c278c87f0a39c94c5e129d1522d`（2026-12-05），包含 1617 条公告。结论仅覆盖已公开的依赖漏洞，不代表应用没有其他安全问题。

## 审计结果

| 检查 | 修复前 | 修复后 |
| --- | --- | --- |
| `npm audit` | 0 个已知漏洞 | 0 个已知漏洞 |
| `cargo audit` 漏洞条目 | 13 条（`cookie` 1、`libsqlite3-sys` 1、`openssl` 8、`quinn-udp` 1、`rsa` 1、`url` 1） | 0 条 |
| RustSec 提示 | 6 条停止维护提示、2 条不健全性提示（`glib`、`rustix`）、2 条已撤回提示（`async-executor`、`pin-project-lite`） | 4 条停止维护提示（`chrono`、`zbus_names`、`zvariant`、`zvariant_derive`）、0 条不健全性提示、0 条已撤回提示 |

表格中的 Rust 结果均为**不忽略任何公告**的完整审计，`src-tauri/.cargo/audit.toml` 保持 `ignore = []`，没有手工删除 Cargo 锁文件中的可选依赖。

## 更新内容

### 安全漏洞修复

| 依赖 | 原版本 | 当前锁定版本 | 涉及公告 |
| --- | --- | --- | --- |
| `cookie` | 0.18.1 | 0.18.3 | RUSTSEC-2026-0594 |
| `libsqlite3-sys` | 0.30.1 | 0.40.0 | RUSTSEC-2026-0459 |
| `openssl` | 0.10.75 | 0.10.82 | RUSTSEC-2026-0463、0473、0474、0475、0476、0477、0478、0479 |
| `quinn-udp` | 0.5.14 | 0.5.16 | RUSTSEC-2026-0538 |
| `rsa` | 0.9.10 | 已移除 | RUSTSEC-2023-0071 |
| `url` | 2.5.8 | 2.5.9 | RUSTSEC-2026-0592 |

### 同步消除的 RustSec 提示

| 依赖 | 原版本 | 当前锁定版本 | 涉及公告 / 类型 |
| --- | --- | --- | --- |
| `glib` | 0.18.5 | 0.22.11 | RUSTSEC-2024-0429（不健全性） |
| `rustix` | 1.1.4 | 1.1.6 | RUSTSEC-2026-0486（不健全性） |
| `proc-macro-error` | 1.0.4 | 已移除 | RUSTSEC-2024-0370（停止维护） |
| `pin-utils` | 0.1.0 | 已移除 | RUSTSEC-2026-0441（停止维护） |
| `async-executor` | 1.14.0 | 1.14.1 | yanked |
| `pin-project-lite` | 0.2.17 | 0.2.19 | yanked |

### Tauri 生态与工具链同步

- `tauri` 升级至 `2.13.0`、`tauri-build` 升级至 `2.8.0`，前端 `@tauri-apps/api` 与 `@tauri-apps/cli` 同步升级至 `2.13.0`；`wry 0.58.2` / `webkit2gtk 3.1.0` 将 Linux GTK 依赖栈升级至 `glib 0.22.11` 并移除了 `proc-macro-error`。
- `tauri-plugin-sql`（及 `@tauri-apps/plugin-sql`）升级至 `2.7.0`，将 `sqlx` 从 `0.8.6` 升级至 `0.9.1`，从而将 `libsqlite3-sys` 升至 `0.40.0` 并彻底移除 `rsa 0.9.10`。
- 其余官方插件同步更新并保持 Rust/JS 版本一致：`tauri-plugin-dialog` `2.9.0`、`tauri-plugin-fs` `2.8.0`、`tauri-plugin-http` `2.10.0`、`tauri-plugin-opener` `2.7.3`、`tauri-plugin-upload` `2.5.0`、`tauri-plugin-websocket` `2.5.1`、`tauri-plugin-window-state` `2.5.1`。
- 因 `tauri-plugin-sql 2.7.0` / `sqlx 0.9.1` 等依赖要求 Rust `>= 1.94`，项目最低工具链要求已更新为 Rust 1.94 或更新的稳定版本，本次在 Rust `1.100.1` 上验证。

另外沿用已有 HTTP 重定向安全约束：普通 HTTP 请求使用 Rust 自定义同源重定向策略，SSE 使用 Tauri HTTP 插件且设置 `maxRedirections: 0`；若以后收紧 HTTP capability 或启用插件自动重定向，应同时开启 `plugins.http.scopeRedirects`。

## 尚未解决的上游提示

当前无已知漏洞与不健全性提示，仅剩余 4 条上游停止维护提示：

- **chrono：RUSTSEC-2026-0543。** `chrono 0.4.45` 由 `tauri-utils 2.11.0 → serde_with 3.25.0` 间接引入，需等待上游替换或移除。
- **zvariant / zbus_names / zvariant_derive：RUSTSEC-2026-0370、0371、0372。** 由 Linux 端 `tauri-plugin-opener 2.7.3 → zbus 5.19.0` 引入；相关功能已并入 `zbus 6`，需等待上游迁移。

## 复查命令

在仓库根目录执行：

```bash
npm ci
npm audit
npm test
npm run build
cargo audit --file src-tauri/Cargo.lock
cargo check --manifest-path src-tauri/Cargo.toml --locked
cargo test --manifest-path src-tauri/Cargo.toml --locked
```

运行 Cargo 审计需要预先安装 `cargo-audit`。审计需更新 RustSec 数据库，不能添加 `--ignore`；使用 JSON 输出时应确认 `settings.ignore` 为空且 `vulnerabilities.count` 为 0。

保留两个锁文件，CI 使用 `npm ci`，Rust 验证使用 `--locked`，确保复验针对相同的依赖版本。

## 本次验证

- `cargo audit --file src-tauri/Cargo.lock`（忽略列表为空）：退出码为 0，0 条漏洞、0 条不健全性提示、0 条已撤回提示，剩余 4 条上游停止维护提示。
- `cargo check --manifest-path src-tauri/Cargo.toml --locked`：macOS 编译检查通过（Rust 1.100.1）。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked`：macOS 上 6 个 Rust 单元测试全部通过。
- `npm ci` 与 `npm audit`：成功，审计为 0 漏洞。
- `npm test`：34 个测试文件、368 个用例全部通过。
- `npm run build`：TypeScript 检查与 Vite 生产构建通过。
- `npm run tauri -- build --debug --no-bundle -- --locked --offline`：macOS 桌面程序构建通过，未生成安装包。
- 未在本地执行 Linux、Windows 构建；跨平台结果仍需项目 CI 确认。
