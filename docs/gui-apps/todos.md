# Todos (todos.dev)

工具 ID：`todos`；别名/命令：todos.dev、Todos、`Todos.app`、CLI `tds`（`@todos-dev/cli`）。收录状态：已核验。用途：面向人类与 AI 编码 Agent 的任务驱动协作工作区，提供原生桌面应用与本地执行机守护 CLI。

## 来源与支持范围

- GitHub 原项目：**未确认公开 GitHub 实现仓库**（npm 包 `@todos-dev/cli` 元数据中的 `https://github.com/sycworks/todos` 截至核验日返回 HTTP 404，为非公开仓库）。本条目以官方站点、官方文档与官方发布包为来源，不用其他同名开源 todo 项目替代。
- 官方安装 / 配置 / 使用说明：[官网](https://todos.dev) · [安装文档](https://todos.dev/docs/install) · [CLI 参考](https://todos.dev/docs/cli) · [下载页（需登录）](https://todos.dev/download) · [桌面端更新清单](https://assets.todos.dev/desktop/latest-mac.yml)。
- npm 包：[`@todos-dev/cli`](https://www.npmjs.com/package/@todos-dev/cli)（提供 `tds` 命令）。
- 核验日期与范围：2026-12-26。核验桌面端最新版本为 `0.1.32`（bundle ID `dev.todos.desktop`，`latest-mac.yml` 提供经 Apple 签名公证的 `Todos-0.1.32-arm64.dmg` 与 `Todos-0.1.32-x64.dmg` 及 SHA-512 摘要）；`@todos-dev/cli` 最新版为 `0.1.79`。当日核验不存在 Homebrew `todos` cask，不猜测 cask 安装命令。
- 平台、架构、版本限制：macOS（Apple Silicon `arm64` 与 Intel `x64` 均提供独立桌面包）。独立 CLI `@todos-dev/cli` 要求 Node.js `>=22.19.0`。

## 安装前检查与依赖

检查 `/Applications/Todos.app`（核对 bundle ID `dev.todos.desktop` 与版本）、`whence -a tds`、`npm list -g --depth=0 @todos-dev/cli` 及本地数据目录 `~/.tds/`。

- **桌面版**：内置 `tds` 运行环境，无需单独安装 Node.js；本地克隆仓库与构建任务依赖 [Git](../base/git.md)，并需用户配置至少一个本机 agent 或模型提供方。
- **独立 CLI（可选）**：依赖 [Node.js](../base/node.md)（`>=22.19.0`）与 [Git](../base/git.md)。若白名单/黑名单排除了 Node，不得暗中补装 Node 来安装独立 CLI。

名单与冲突遵循 [选择与冲突规则](../guides/selection-and-conflicts.md)。

## 安装与配置

### macOS 桌面 App（推荐）

从官方 [下载页](https://todos.dev/download)（登录后自动识别架构）下载对应 Apple Silicon 或 Intel 的 `.dmg` 安装包（亦可在执行当日读取官方 [latest-mac.yml](https://assets.todos.dev/desktop/latest-mac.yml) 核对版本与 SHA-512 校验值后下载对应 DMG），挂载后将 `Todos.app` 复制到 `/Applications/`。

### 独立 CLI `tds`（无头/仅终端执行机可选）

在确认目标 Node 满足 `engines.node`（`npm view @todos-dev/cli@latest version engines`）后执行：

```sh
npm install -g @todos-dev/cli@latest
```

本地状态、机器注册信息、日志与默认工作区目录位于 `~/.tds/`（默认工作区 `~/.tds/workspaces`）。安装时保留已有 `~/.tds/` 目录，不读取设备凭据或聊天记录。

## 基本使用

- 桌面版：打开 `Todos.app`，通过 GitHub 或 Google 登录，按页面引导创建/加入团队、绑定本机为执行机并连接代码仓库。
- CLI 常用只读与管理命令：`tds version`、`tds status`、`tds logs`、`tds home`、`tds --help`。
- **外部影响与防休眠边界**：执行 `tds start` 会引导登录注册执行机、在后台常驻运行，并且**默认开启防休眠（`--keep-awake`）**。安装流程不自动运行 `tds start`、不自动绑定团队，也不自动启用防休眠；如需在后台运行但允许系统正常休眠，应显式传入 `tds start --no-keep-awake`。

## 已有环境与冲突

- `ask` 模式：检测到桌面 App 内置运行器与独立 `tds` 守护进程同时配置、或存在多个 Node 渠道的 `tds` 时，说明当前生效进程与工作区目录并由用户确认保留方案。
- `auto` 模式：保留已有匹配的 `Todos.app`（`dev.todos.desktop`）或已生效的 `tds` 渠道及 `~/.tds/` 注册状态，不重复启动第二个 worker，不移动已有克隆仓库。

## 验证、维护与回滚

- 验证：桌面版核对 `/Applications/Todos.app` 的 bundle ID（`dev.todos.desktop`）、版本与系统签名；CLI 版在新 shell 核对 `whence -a tds`、`tds version` 与 `npm prefix -g`。账号登录、团队接入与执行机上线均由用户操作后单独验收。
- 维护：桌面版通过应用内自动更新器升级（更新源 `https://assets.todos.dev/desktop`）；独立 CLI 使用 `tds upgrade` 或 `npm install -g @todos-dev/cli@latest`。
- 回滚：移除本次安装的 `/Applications/Todos.app`，或按 npm 渠道执行 `npm uninstall -g @todos-dev/cli`；若此前已启动后台执行机，先由用户确认后执行 `tds stop`（必要时 `tds logout`），不自动删除 `~/.tds/workspaces` 中的本地代码目录。
