# Pi coding agent

工具 ID：`pi`；命令：`pi`。当前原项目：[earendil-works/pi](https://github.com/earendil-works/pi/tree/main/packages/coding-agent)。旧 `badlogic/pi-mono` 项目入口已重定向；不能继续假定旧 npm 包名就是当前新装方法。

## 安装与配置

按 npm 的 `latest` 安装。2026-11-25 核验为 `1.6.0`。[官方安装说明](https://docs.pi.dev/latest/quickstart) · [Pi 发布记录](https://pi.dev/changelog)

```sh
npm install -g --ignore-scripts @earendil-works/pi-coding-agent@latest
```

`--ignore-scripts` 来自上游建议。npm 发行包的最低 Node 要求是 `>=22.19.0`。执行时用 `npm view @earendil-works/pi-coding-agent@latest engines` 再核对，选择满足所选项目约束的受支持 Node。若 Node 被排除或版本不足，按依赖和冲突策略处理。

也有 [pi.dev](https://pi.dev/) 官方安装渠道；采用时先核验当期说明，不与 npm 双装。启动 `pi` 后通过 `/login` 选择账户；保留用户/项目 `.pi` 配置、扩展和已有提供方。不自动安装第三方扩展。

## 验证与维护

`pi --version`，核对命令路径、npm prefix 与实际 package 名称。npm 渠道维护使用同一确认过的包：`npm install -g --ignore-scripts @earendil-works/pi-coding-agent@latest`。

`auto` 下发现旧包，保留兼容可用版本。需要迁移时先检查两个包的 `pi` 命令冲突与官方迁移说明；不能为了 npm 安装成功而强制覆盖旧链接。无法无损迁移则记录跳过，继续其他工具。

已有环境按[选择与冲突规则](../guides/selection-and-conflicts.md)处理。
