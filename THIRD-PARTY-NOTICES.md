# 第三方归属与许可说明

> 本仓库原创内容采用 [CC BY-NC 4.0](LICENSE)（禁止商业使用）；本文件列出的上游部分仍遵循各自许可证。

本仓库的 `skills/`（`ff66ccff` 总路由 + 9 个 `ff-*` 轻量化自包含技能）是基于个人开发工作流需求重新设计与编写的跨 Harness 通用技能集，参考并吸收了四个开源技能项目的工程思想（上游源仓库不在本仓库内保留，仅保留许可原文用于归属声明）。

## 上游灵感来源与已保存的许可原文

| 来源仓库 | 许可证与版权声明 | 本地保留文本 |
| :--- | :--- | :--- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | MIT · Copyright (c) 2026 Matt Pocock | [mattpocock-MIT.txt](LICENSES/mattpocock-MIT.txt) |
| [obra/superpowers](https://github.com/obra/superpowers) | MIT · Copyright (c) 2025 Jesse Vincent | [superpowers-MIT.txt](LICENSES/superpowers-MIT.txt) |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT · Copyright (c) 2025 Addy Osmani | [addyosmani-MIT.txt](LICENSES/addyosmani-MIT.txt) |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 声明 MIT（作者 forrestchang，灵感源于 Andrej Karpathy 公开总结） | [karpathy-inspired-source-notice.md](LICENSES/karpathy-inspired-source-notice.md) |

## 核心思想吸收概览

- **Matt Pocock Skills**：短小高杠杆的技能结构（`writing-for-agents`）、路由地图（`ff66ccff`）、Frontier 前沿决策树轮次提问（`ff-design`）、紧反馈复现回路（`ff-debug`）、双轴并行干净审查（`ff-review`）、稀疏上下文指针交接与环境复盘（`handoff` / `retro`）。
- **Karpathy Guidelines**：先想再写、简单优先、外科手术式改动、目标驱动验证（内联于 `ff-initial` 与 `ff-develop`）。
- **Superpowers**：`.worktrees/<feature>` 隔离工作树、按任务边界派发子代理与先红后绿 TDD 闭环（`ff-develop`、`ff-debug`）。
- **Addy Osmani Agent Skills**：发散-收敛产品探索（`ff-design`）、组件架构/状态管理/设计系统/WCAG a11y 审查与行为等价简化（`ff-review`）、先基准测量后剖析调优（`ff-perf`）。
- **MIT（麻省理工学院）公理设计（Axiomatic Design）**：基于 Nam P. Suh 的独立公理与信息公理构建 `FR × DP` 设计表，通过四条解耦手法保持对角或下三角模块边界（`ff-specwrite`）。
