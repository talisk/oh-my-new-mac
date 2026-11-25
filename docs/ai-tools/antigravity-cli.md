# Google Antigravity CLI

工具 ID `antigravity-cli`，命令 `agy`。这是 Google Antigravity 的终端客户端，可独立于桌面应用和 Gemini CLI 使用。[Google 安装文档](https://antigravity.google/docs/getting-started?tab=cli) · [官方 GitHub](https://github.com/google-antigravity/antigravity-cli) · [Gemini CLI](gemini.md)

官方 GitHub 提供说明、示例和问题跟踪，CLI 由 Google 以二进制形式分发。macOS 安装器支持 Apple Silicon 和 64 位 Intel，通过 `curl`、`shasum` 等系统工具下载并校验原生发行包，无需安装 Node.js 或 Homebrew。2026-11-25 核验时，Google 的两个 macOS 发行清单均为 `1.5.16`，由安装器在执行时解析最新版本。[Apple Silicon 发行清单](https://antigravity-cli-auto-updater-974169037036.us-central1.run.app/manifests/darwin_arm64.json) · [Intel 发行清单](https://antigravity-cli-auto-updater-974169037036.us-central1.run.app/manifests/darwin_amd64.json)

## 安装与配置

先用 `whence -a agy` 和安装记录核对已有命令与来源，并检查默认目标 `~/.local/bin/agy`。以下命令从仓库根目录下载 Google 官方安装器。

```sh
mkdir -p .local/downloads &&
agy_install_dir=$(mktemp -d .local/downloads/antigravity-cli-XXXXXX) &&
curl -fsSL https://antigravity.google/cli/install.sh -o "$agy_install_dir/install.sh" &&
/bin/bash -n "$agy_install_dir/install.sh"
```

审阅下载的脚本后再执行同一份文件。当前脚本对照发行清单校验 SHA-512，将二进制写入 `~/.local/bin/agy`，清除该文件的 macOS 下载隔离属性，再调用 `agy install` 配置 shell。执行前备份可能被修改的 shell 入口。确认真实 zsh 入口后，只在缺少时加入 `$HOME/.local/bin`。安装器若重复写入该目录，合并重复项并保留已有命令的 PATH 顺序。[备份与合并流程](../guides/workflow.md)

```sh
/bin/bash "$agy_install_dir/install.sh"
```

在新终端运行 `whence -a agy` 和 `agy --version`，核对生效路径和版本。需要开始使用时，用户在信任的项目目录运行 `agy`，按提示完成 Google 登录、工作区信任和终端显示设置。用户级设置位于 `~/.gemini/antigravity-cli/settings.json`，可在交互界面用 `/config` 查看。安装验收到命令来源和版本为止。[认证](https://antigravity.google/docs/install/?tab=cli) · [设置](https://antigravity.google/docs/settings)

## 维护与回滚

Google 官方原生版在正常使用时通过内建更新器后台检查并应用更新。安装器发现目标位置已有二进制就会退出，因此维护时沿用现有更新机制，并在新终端复查 `agy --version`。遇到更新失败时检查更新锁和安装目录权限，保留已有更新偏好。[官方排障说明](https://antigravity.google/docs/cli/troubleshooting)

同名命令或安装渠道有冲突时，`ask` 集中确认生效入口，`auto` 保留可用且已确认来源的安装，必要时只修复可回滚的 PATH 差异。来源无法确认时跳过覆盖。回滚时按安装记录恢复备份的入口、二进制和本次 shell 改动，保留已有设置、认证和会话。[选择与冲突规则](../guides/selection-and-conflicts.md)
