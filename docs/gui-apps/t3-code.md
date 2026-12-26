# T3 Code

工具 ID：`t3-code`；别名/命令：T3 Code、`T3 Code (Beta).app`、`T3 Code (Nightly).app`、命令 `t3`。收录状态：已核验。用途：开源多编码 Agent 控制平面与桌面客户端，在一个界面统一调度本机或远端的 AI 编程工具。

## 来源与支持范围

- GitHub 原项目：[pingdotgg/t3code](https://github.com/pingdotgg/t3code)（源码采用 MIT 许可；T3 Code 商标与品牌归 T3 Tools, Inc. 所有）。
- 官方安装 / 配置 / 使用说明：[官网](https://t3.codes/) · [下载页](https://t3.codes/download) · [安装与首启指南](https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md) · [远程访问指南](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md) · [独立 CLI 脚本](https://t3.codes/install.sh)。
- Homebrew Cask：[稳定/Beta 版 `t3-code`](https://formulae.brew.sh/cask/t3-code) · [Nightly 版 `t3-code@nightly`](https://formulae.brew.sh/cask/t3-code@nightly)。
- 核验日期与范围：2026-12-26。核验 Homebrew `t3-code` 为 `0.1.18`（安装 `T3 Code (Beta).app`），`t3-code@nightly` 为 `0.1.19-nightly.20261226.6820`（安装 `T3 Code (Nightly).app`），bundle ID 均为 `com.t3tools.t3code`。
- 平台、架构、版本限制：macOS 13 (Ventura) 或更高版本。独立 `t3` 预编译二进制目前仅提供 Apple Silicon macOS（及 Linux）；Intel Mac 请使用桌面 App 或按官方开发文档从源码构建。

## 安装前检查与依赖

检查 `/Applications/T3 Code (Beta).app`、`/Applications/T3 Code (Nightly).app`（核对 bundle ID `com.t3tools.t3code`）、`whence -a t3`、`~/.t3/` 及 `~/Library/Application Support/` 既有数据。

T3 Code 不转售模型额度，实际发起对话需要本机至少安装并登录一个编码 agent（如 [Codex CLI](../ai-tools/codex.md)、[Claude Code](../ai-tools/claude-code.md)、[OpenCode](../ai-tools/opencode.md)、[Pi](../ai-tools/pi.md)、[Grok CLI](../ai-tools/grok.md)、[Google Antigravity CLI](../ai-tools/antigravity-cli.md) 或其他 ACP agent）。这些 provider 属于按需选配，不能借由安装 T3 Code 暗中补装未选或黑名单中的 CLI。名单与冲突遵循 [选择与冲突规则](../guides/selection-and-conflicts.md)。

## 安装与配置

### 桌面 App（推荐，二选一通道）

稳定通道（默认）：

```sh
brew install --cask t3-code
```

Nightly 通道（仅当用户明确偏好每日构建时选择）：

```sh
brew install --cask t3-code@nightly
```

也可从 [t3.codes/download](https://t3.codes/download) 或 [GitHub Releases](https://github.com/pingdotgg/t3code/releases) 下载官方 `.dmg` 安装，不与 Homebrew Cask 双装。桌面版内置 `t3` 命令，可在首次启动后通过 **Settings → About → t3 command** 管理并加入 PATH。

### 独立 CLI（无头/仅终端场景可选）

官方脚本 `https://t3.codes/install.sh` 仅依赖系统 `sh`/`tar`/`shasum`/`curl`，不自动改写 shell 配置文件，默认安装至 `~/.t3/runtime/` 并在 `~/.local/bin/t3` 建立入口。下载至 `.local/downloads/` 审阅后再执行同一份文件：

```sh
# 可选环境变量：T3CODE_CHANNEL=nightly（默认 stable）、T3CODE_VERSION=<版本>
/bin/sh <已审阅的 install.sh 路径>
```

确认真实 zsh 入口包含 `$HOME/.local/bin`（备份后最小合并，避免重复 PATH）。本地运行数据位于 `~/.t3/`，保留既有线程、配置与凭据。

## 基本使用

- 桌面端：打开 T3 Code，在 **Settings → Providers** 启用并连接本机已登录的编码 agent；命令行可用 `t3 app <目录>` 在桌面端打开项目。
- 命令行模式：`t3`（启动服务并打开 Web UI）、`t3 serve`（仅启动服务）、`t3 doctor`（维护数据库空间）。
- 可选外延功能：`t3 up`（配置跨设备远程访问，可配合 [Tailscale](tailscale.md) 或 T3 Connect）与 `t3 service install`（注册后台常驻服务）均不随全选默认开启，且 provider 登录由用户本人完成。

## 已有环境与冲突

- `ask` 模式：已有稳定版与 Nightly 通道差异、或已有独立 `t3` 命令与桌面版内置 `t3` 并存时，说明当前生效路径与发布通道并由用户决定保留或切换。
- `auto` 模式：保留既有可用的 T3 Code 通道（稳定或 Nightly）与 `~/.t3/` 数据，不自动跨通道覆盖；若 `$HOME/.local/bin/t3` 已指向另一合法入口则不强行覆盖，记录 App 已可用并说明 CLI 路径差异。

## 验证、维护与回滚

- 验证：分别检查 App 路径、bundle ID（`com.t3tools.t3code`）、版本、签名，以及新 shell 中的 `whence -a t3`、`t3 --version`；GUI 线程与 provider 认证在用户登录后单独验收。
- 维护：桌面版支持内置自动更新（`auto_updates: true`，不与 `brew upgrade --cask` 同时执行）；独立 CLI 使用 `t3 update`。
- 回滚：按实际安装渠道卸载（`brew uninstall --cask t3-code` / `t3-code@nightly` 或 `t3 uninstall`），不自动删除 `~/.t3/` 下的线程与配置数据，不用 `--zap` 清理用户目录。
