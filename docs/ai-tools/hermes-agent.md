# Hermes Agent

工具 ID：`hermes-agent`；别名/命令：Hermes Agent、Hermes、`hermes`。收录状态：已核验。用途：Nous Research 开发的自进化终端与多平台网关 AI Agent，支持技能沉淀、持久化记忆、定时自动化与子代理编排。

## 来源与支持范围

- GitHub 原项目：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)（MIT）。
- 官方安装 / 配置 / 使用说明：[官网](https://hermesagent.com/) · [安装指南](https://hermesagent.com/docs/getting-started/installation) · [桌面端下载页](https://hermesagent.com/desktop) · [官方引导脚本](https://hermesagent.com/install.sh)（仓库源码 [`scripts/install.sh`](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh)）。
- Homebrew 渠道：[Homebrew core `hermes-agent`](https://formulae.brew.sh/formula/hermes-agent)（当日核验无官方 Homebrew cask）。
- 核验日期与范围：2026-12-26。核验 Homebrew core `hermes-agent` 稳定版为 `0.22.4`；官方 `install.sh` 支持 `--channel stable|main`、`--non-interactive`、`--no-gateway-service`、`--skip-browser`、`--skip-computer-use` 等参数。
- 平台、架构、版本限制：CLI 支持 macOS（Apple Silicon 与 Intel）及 Linux/WSL2；官方预打包 macOS 桌面应用（`Hermes Agent.app`）仅支持 macOS 13 (Ventura) 或更高版本的 Apple Silicon（`arm64`），Intel Mac 需使用 CLI 渠道。

## 安装前检查与依赖

检查 `whence -a hermes`、`~/.hermes/`、`brew list --formula hermes-agent` 及 `/Applications/Hermes Agent.app`。

不同渠道的依赖范围差异较大，安装前须对照黑名单与 [选择与冲突规则](../guides/selection-and-conflicts.md) 核验：

- **官方引导脚本（`install.sh`）**：克隆仓库并在用户目录内通过 `uv` 隔离管理其自有 Python 运行环境与工具依赖，不覆盖系统 Python；使用 `--skip-browser` 可跳过下载 Chromium。
- **Homebrew core formula**：当日核验配方声明依赖 `python@3.14`、`node`、`ripgrep`、`cryptography`、`libheif`、`pillow`、`pydantic`、`rpds-py`、`tirith`、`certifi`（语音/TTS 可选依赖 [FFmpeg](../cli-tools/ffmpeg.md)）。若用户黑名单排除了 Node、Python 或 ripgrep，不得通过 Brew formula 间接绕过黑名单。

## 安装与配置

新装从以下渠道中二选一，不双装：

### 渠道一：官方引导脚本（上游推荐）

先将 `https://hermesagent.com/install.sh` 下载到 `.local/downloads/` 审阅来源、写入路径与参数，再使用 `/bin/bash` 运行该文件。受控装机建议关闭交互向导与登录网关服务，由用户后续按需启用：

```sh
/bin/bash <已审阅的 install.sh 路径> --channel stable --non-interactive --no-gateway-service
# 如不需要自动安装浏览器组件，可追加：--skip-browser
```

安装前备份可能被修改的 shell 配置文件，安装后审阅 diff 并确保 PATH 仅合并一次且不破坏既有版本管理器顺序。

### 渠道二：Homebrew core

在确认依赖图不触碰黑名单时执行：

```sh
brew install hermes-agent
```

### 可选桌面端

Apple Silicon macOS 13+ 用户如需要图形界面，可从 [hermesagent.com/desktop](https://hermesagent.com/desktop) 下载官方 DMG 安装 `Hermes Agent.app`（核验时无 Homebrew cask，不猜测 cask 名称）。

默认配置与数据目录为 `~/.hermes/`（可通过 `HERMES_HOME` 覆盖，含 `config.yaml`、记忆、技能与会话）。保留既有目录与配置，不读取或输出模型 API key。

## 基本使用

- 环境诊断：`hermes --version`、`hermes doctor`（输出安装来源与存储/环境健康状态）。
- 首次认证与使用：由用户在终端运行 `hermes setup` 或 `hermes` 选择模型提供方（如 Nous Portal、OpenRouter、OpenAI 等）并完成鉴权；随时可用 `hermes model` 切换模型。
- **外部影响边界**：安装不自动执行 `hermes setup` 绑定凭据、不启用多平台常驻 gateway 后台服务（`--no-gateway-service`）、不创建内置定时 cron 任务，也不发起付费推理请求。

## 已有环境与冲突

- `ask` 模式：同时存在脚本安装与 Homebrew 安装（或桌面打包版自带 CLI），或 `HERMES_HOME` 指向非默认目录时，先以 `hermes doctor` 和 `whence -a hermes` 确认归属，再由用户选择主入口。
- `auto` 模式：保留既有可用渠道与 `~/.hermes/config.yaml`，不跨渠道强行重装或重置配置；仅修复可回滚的 PATH 缺失。

## 验证、维护与回滚

- 验证：在新登录及非登录交互 shell 检查 `whence -a hermes`、`hermes --version` 与 `hermes doctor`；模型认证、gateway 常驻及定时任务在用户自行配置后再单独验证。
- 维护：严格沿实际安装渠道更新——官方脚本安装使用 `hermes update`（纳入无人值守脚本前须先确认非交互行为），Homebrew 安装使用 `brew upgrade hermes-agent`，桌面打包版使用应用内更新器；不要跨渠道混用更新命令。
- 回滚：Homebrew 渠道执行 `brew uninstall hermes-agent`；脚本渠道移除本次安装目录、命令符号链接及新增 shell 片段（若曾手动启用 gateway 服务需先停用）。回滚保留 `~/.hermes/` 下的既有配置、记忆与自定义技能。
