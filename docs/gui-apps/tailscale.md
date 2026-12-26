# Tailscale

工具 ID：`tailscale`；别名/命令：Tailscale、`Tailscale.app`、`tailscale`、`tailscaled`。收录状态：已核验。用途：基于 WireGuard 的零配置点对点组网（Mesh VPN）客户端与命令行工具。

## 来源与支持范围

- GitHub 原项目：[tailscale/tailscale](https://github.com/tailscale/tailscale)（开源核心，BSD-3-Clause）。
- 官方安装 / 变体 / 使用说明：[macOS 下载页](https://tailscale.com/download/mac) · [macOS 三种变体对比（官方文档）](https://tailscale.com/docs/concepts/macos-variants) · [快速上手](https://tailscale.com/docs/how-to/quickstart)。
- Homebrew 渠道：[Homebrew cask `tailscale-app`](https://formulae.brew.sh/cask/tailscale-app)（独立桌面版，旧 token `tailscale`）· [Homebrew formula `tailscale`](https://formulae.brew.sh/formula/tailscale)（开源命令行 `tailscaled` 守护进程，无 GUI）。
- 核验日期与范围：2026-12-26。核验 Homebrew `tailscale-app`（cask）与 `tailscale`（formula）稳定版均为 `1.106.7`。
- 平台、架构、版本限制：macOS 13 (Ventura) 或更高版本（支持 Apple Silicon 与 Intel）。

## 安装前检查与依赖

先检查 `/Applications/Tailscale.app`（核对 bundle ID 与是否来自 Mac App Store）、`pkgutil --pkg-info com.tailscale.ipn.macsys`、`whence -a tailscale tailscaled`、`brew list --cask` / `brew list --formula` 及运行中的守护进程。

macOS 上存在三种官方变体，**选型差异与互斥关系**必须先确认：

1. **Standalone 独立桌面版（官方推荐默认）**：基于 macOS System Extension，含菜单栏 GUI 与 `/usr/local/bin/tailscale` CLI，不依赖 Apple ID；安装 `.pkg` 需要管理员（`sudo`）权限，且首次运行需用户在「系统设置 → 隐私与安全性」批准系统扩展并接受 [Tailscale 条款](https://tailscale.com/terms)。
2. **Mac App Store 版**：基于 App Sandbox + Network Extension；**不可与 Standalone 版在同一台 Mac 共存**，两者并存会导致扩展无法启动。官方要求切换变体时必须先删除旧 `Tailscale.app`、清空废纸篓并重启 Mac。
3. **开源 `tailscaled` CLI 版**：基于内核 `utun` 接口，无 GUI，无法在系统 VPN 设置中管理，但支持无头服务器自启及 Tailscale SSH 服务端（`tailscale up --ssh`）；官方仅建议有经验的系统管理员在无头场景使用。

名单与冲突遵循 [选择与冲突规则](../guides/selection-and-conflicts.md)。

## 安装与配置

### 方案一：Standalone 独立桌面版（推荐默认）

```sh
brew install --cask tailscale-app
```

也可直接从 [tailscale.com/download/mac](https://tailscale.com/download/mac) 下载官方 `Tailscale-<版本>-macos.pkg` 安装，不与 Homebrew Cask 双装。

### 方案二：开源 `tailscaled` CLI 版（仅无头/Tailscale SSH 服务端需求）

```sh
brew install tailscale
```

该渠道不自动启动后台服务；仅当用户明确要求常驻无头节点时，再经管理员确认执行 `sudo brew services start tailscale`。

## 基本使用

- 桌面版：打开 `Tailscale.app`，按系统提示批准 VPN 配置与系统扩展，在浏览器完成账号登录以加入 tailnet。
- 常用命令行检查：`tailscale version`、`tailscale status`、`tailscale ip`、`tailscale ping <主机>`。
- 账号登录（`tailscale up`）、开启 Tailscale SSH（`--ssh`）、出口节点（`--advertise-exit-node`）、子网路由与开机常驻均属于网络/安全敏感变更，不随装机自动启用，也不在未登录时假称已组网。

## 已有环境与冲突

- `ask` 模式：检测到已装 Mac App Store 版、Standalone 版或 Homebrew `tailscaled` 且与本次目标渠道不一致时，说明变体互斥及需重启切换的影响，由用户决定保留或切换。
- `auto` 模式：保留既有可用的 Tailscale 变体与登录态，不跨变体安装第二套（绝不在已有 Mac App Store 版时自动安装 `tailscale-app`，也不静默切换为 `tailscaled`）；系统扩展审批与登录交由用户完成并记为待办。

## 验证、维护与回滚

- 验证：安装层检查包记录、`Tailscale.app` 签名或 `tailscale version`；网络与认证层需用户在完成系统扩展审批及账号登录后通过 `tailscale status` 单独验证。
- 维护：Standalone 版支持应用内自动更新（也可沿 `brew upgrade --cask tailscale-app` 维护，不同时触发）；CLI formula 版使用 `brew upgrade tailscale`。
- 回滚：Standalone 版通过 `brew uninstall --cask tailscale-app`（或官方卸载文档移除 `.app` 与系统扩展）卸载；CLI 版先停止服务（若曾启动）再 `brew uninstall tailscale`。回滚不自动清空 `/Library/Tailscale` 等未确认的持久状态。
