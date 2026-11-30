# 可选宿主适配（Adapters）

`skills/` 是唯一且完整的工作流核心，所有 10 个技能（总路由 `ff66ccff` + 9 个 `ff-*` 技能）均为**严格自包含的一级目录**，遵循开放 Agent Skills 规范（仅含 `name` 与 `description`）。

**安装方式**：直接让你的 AI Coding Agent 阅读 [docs/install-guide.md](../docs/install-guide.md) 自主完成安装、环境变量判定与自检（本仓库不提供维护负担高且易过时的 CLI 安装脚本）。

本目录仅存放特定宿主的**可选插件外壳配置**，不改变核心技能内容与自包含结构：

- [claude-code/](claude-code/README.md)：提供 Claude Code 本地插件清单（`plugin.json` 与 `marketplace.json`）及 `claude plugin validate` 校验说明。启用插件模式后，可通过 `/ff66ccff:ff-design`、`/ff66ccff:ff66ccff` 等带单冒号命名空间的命令调用（若使用平铺技能模式则直接用 `/ff-design`；**两种模式严格二选一，切勿同时安装**）。
