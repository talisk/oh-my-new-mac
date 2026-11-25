# OpenCode

工具 ID：`opencode`；命令：`opencode`。原项目：[anomalyco/opencode](https://github.com/anomalyco/opencode)，[配置文档](https://opencode.ai/docs/config/)。不要把历史同名项目的安装说明混进来。

## 安装与配置

新装从 OpenCode 2 的发行渠道中选一种。2026-11-25 核验时，官方 tap、npm 和 Homebrew core 的 2.x 版本均为 `2.4.1`。[官方安装说明](https://opencode.ai/docs/) · [官方 tap](https://github.com/anomalyco/homebrew-tap/blob/master/opencode-v2.rb) · [Homebrew core](https://formulae.brew.sh/formula/opencode)

选择官方 Homebrew tap 时执行下面的命令。

```sh
brew install anomalyco/tap/opencode-v2
```

选择 npm 时执行下面的命令。安装后脚本负责选择平台二进制，执行前核对已有脚本许可策略。

```sh
npm install -g @opencode/cli@latest
```

Homebrew core 的 `brew install opencode` 也是独立渠道。旧 tap `anomalyco/tap/opencode` 和 npm 包 `opencode-ai` 仍对应 1.x。

运行时仍按官方层级读取全局 `~/.config/opencode/opencode.json`、JSONC 和项目配置，macOS 企业管理设置优先。2.x 的终端界面设置位于 `~/.config/opencode/cli.json`，首次启动可迁移受支持的 1.x 全局 `tui.json` 设置。仅合并已选择的设置，保留模型、提供方、权限、MCP 和主题。首次连接由用户登录。[配置层级](https://opencode.ai/docs/config/) · [1.x 迁移指南](https://opencode.ai/docs/migrate-v1/)

## 验证与维护

用 `opencode --version`、新 shell 路径和安装记录确认生效渠道。2.x 的官方 tap 用 `brew upgrade anomalyco/tap/opencode-v2`，Homebrew core 用 `brew upgrade opencode`，npm 用 `npm install -g @opencode/cli@latest`。继续维护旧 tap 或旧 npm 已装的 1.x 时，分别用 `brew upgrade anomalyco/tap/opencode` 或 `npm install -g opencode-ai@latest`。若原渠道即将跨主版本，先核对插件和终端配置迁移影响，再确认升级范围。

`auto` 模式保留当前兼容渠道；若只缺一处初始化则备份后修复，不卸载另一套、不覆盖项目权限设置。未验证的认证或模型请求在交接中单列。

已有环境按[选择与冲突规则](../guides/selection-and-conflicts.md)处理。
