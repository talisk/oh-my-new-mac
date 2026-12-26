# Vibe Usage

工具 ID：`vibe-usage`；别名/命令：Vibe Usage、`Vibe Usage.app`、伴随 CLI `vibe-usage`（`@vibe-cafe/vibe-usage`）。收录状态：已核验。用途：自动追踪 AI 编程工具的 Token 用量、缓存消耗、活跃时长与订阅配额的 macOS 菜单栏应用。

## 来源与支持范围

- GitHub 原项目：macOS 应用 [vibe-cafe/vibe-usage-app](https://github.com/vibe-cafe/vibe-usage-app)；命令行同步工具 [vibe-cafe/vibe-usage](https://github.com/vibe-cafe/vibe-usage)（npm 包 [`@vibe-cafe/vibe-usage`](https://www.npmjs.com/package/@vibe-cafe/vibe-usage)）。
- 官方安装 / 发布 / 仪表盘：[GitHub Releases](https://github.com/vibe-cafe/vibe-usage-app/releases/latest) · [稳定版 Sparkle appcast](https://github.com/vibe-cafe/vibe-usage-app/releases/latest/download/appcast.xml) · [Web 仪表盘](https://vibefriends.com/usage)。
- 核验日期与范围：2026-12-26。核验 `vibe-usage-app` 最新正式版为 `v0.10.4`（bundle ID `ai.vibecafe.vibe-usage`），伴随 npm 包 `@vibe-cafe/vibe-usage` 最新版为 `0.15.23`。当日核验不存在官方 Homebrew `vibe-usage` cask，不猜测 `brew install --cask` 命令。
- 平台、架构、版本限制：macOS 14 (Sonoma) 或更高版本（支持 Apple Silicon 与 Intel）。桌面 App 内置官方 Node.js 24 用于运行同步工具；内置运行时不可用时回退至系统 Node.js（`v20+`）或 Bun。独立使用 CLI 需要 Node.js `>=20`。

## 安装前检查与依赖

检查 `/Applications/Vibe Usage.app`（核对 bundle ID `ai.vibecafe.vibe-usage` 与版本）、`~/Applications/` 及 `~/.vibe-usage/` 配置目录；若通过 CLI 使用，另检查 `whence -a vibe-usage` 与既有 launchd 后台同步任务。

桌面 App 无须额外安装 Node.js 或 Homebrew；仅选择无头 CLI 渠道时需要 [Node.js](../base/node.md)（`>=20`）。订阅配额读取会复用本机已登录的 AI 工具客户端（如 [Codex CLI](../ai-tools/codex.md)、[Claude Code](../ai-tools/claude-code.md)、[Kimi Code](../ai-tools/kimi-code.md)、[Grok CLI](../ai-tools/grok.md)、[OpenCode](../ai-tools/opencode.md)、[Google Antigravity CLI](../ai-tools/antigravity-cli.md) 等），但不因此暗中增装未选或黑名单中的工具。名单与冲突遵循 [选择与冲突规则](../guides/selection-and-conflicts.md)。

## 安装与配置

### macOS 桌面 App（推荐）

从 [vibe-usage-app Releases](https://github.com/vibe-cafe/vibe-usage-app/releases/latest) 下载 `VibeUsage.dmg`（或 `VibeUsage.zip`），核对官方发布页后将 `Vibe Usage.app` 拖入 `/Applications/`。

### 伴随 CLI（仅无头/命令行场景可选）

如在无桌面环境或只需命令行汇总时使用，可通过 `npx` 运行（首次装机若不需要自动注册开机后台同步，务必附加 `--no-daemon`）：

```sh
npx @vibe-cafe/vibe-usage --no-daemon
```

本地配置与缓存位于 `~/.vibe-usage/`（含 `config.json`、`state.json`、`quota-cache.json` 等）。安装过程保留既有配置目录，不读取或输出账号 Key，不默认开启开机自启或云端同步。

## 基本使用

- 桌面版：打开 `Vibe Usage.app`，在菜单栏查看用量与已启用的订阅配额；如需同步至 Web 仪表盘，由用户手动点击「登录并链接数据」并在浏览器确认验证码（默认同步至 `vibefriends.com`，可配自定义服务器；仅上传按半小时汇总的统计数字，不含对话、命令和文件内容）。
- CLI 常用命令：`npx @vibe-cafe/vibe-usage summary`（查看本地汇总）、`npx @vibe-cafe/vibe-usage status`、`npx @vibe-cafe/vibe-usage sync`（需先完成账号链接）。
- 账号登录、云端数据同步与后台常驻守护进程均属于外部/持久操作，不作为自动安装验收步骤。

## 已有环境与冲突

- `ask` 模式：若已有不同版本的 `Vibe Usage.app` 或已独立启用 CLI `daemon` 与桌面 App 定时同步重叠，先展示现状并询问是否保留既有渠道与同步方式。
- `auto` 模式：核对 bundle ID 匹配 `ai.vibecafe.vibe-usage` 后保留已有可用 App、更新通道（稳定版/预览版）与 `~/.vibe-usage/` 配置，不强制覆盖；同名但 bundle ID 不符的应用跳过处理。

## 验证、维护与回滚

- 验证：分别核对 `/Applications/Vibe Usage.app` 的 bundle ID（`ai.vibecafe.vibe-usage`）、版本及系统签名；GUI 面板展示与账号链接同步在用户本机操作后单独验收。
- 维护：桌面 App 通过内置 Sparkle 自动更新（可在「设置 → 关于 → 更新」切换稳定版/预览版或关闭自动检查）；CLI 按 `npx @vibe-cafe/vibe-usage` 实时拉取或按所用包管理器维护。
- 回滚：移除本次安装的 `/Applications/Vibe Usage.app` 即可，保留 `~/.vibe-usage/` 数据与历史统计；若曾手动安装 CLI 后台服务，可执行 `npx @vibe-cafe/vibe-usage daemon uninstall` 停用。
