---
name: ff-visualize
description: Use when onboarding to an unfamiliar codebase, explaining system architecture top-down, or asked to build an interactive HTML webpage visualizing module topology and data flows.
---

# 项目架构拓扑与数据流可视化（ff-visualize）

- **适用时机**：刚接手陌生代码库、需要自顶向下讲清系统架构，或用户要求生成离线可交互的模块拓扑与数据流网页。
- **核心原则**：只画有真实代码依据的依赖与数据流，绝不凭猜测编造模块。
- **最终产出**：零外部依赖、双击即可离线浏览的 `docs/architecture/<scope>-map.html`，以及一段配套文字导览。

---

## 第一步：控制粒度，自顶向下采集真实架构

顺着路由、CLI 或事件入口阅读真实源码：
- 中小型仓库覆盖全局；大型仓库或 Monorepo 按核心业务域分图；
- 单张地图推荐 **3–5 个非空架构层、4–24 个职责模块**，避免把上百个零碎工具文件塞进同一张图导致连线成团。

梳理出 4 类核心要素：
1. **分层（`layers`）**：例如入口交互层 → 应用编排层 → 核心领域层 → 存储与基础设施层（每层至少含 1 个模块）；
2. **职责模块（`nodes`）**：记录仓库相对路径、公开接口与持有状态；
3. **有向调用边（`edges`）**：`label` 用不超过 24 字的精炼动词短语；
4. **核心端到端数据流（`flows`）**：挑 **1–4 条**最关键业务主流程，逐步记录输入、处理、输出与 `文件#符号` 定位。

---

## 第二步：按约定结构组装 JSON 数据

严格遵循内置运行时要求的字段结构（完整字段说明与最小示例见 [references/schema.md](references/schema.md)）：

- 所有 `id` 仅包含字母、数字与 `._-`；
- 所有 `path` 必须使用仓库相对路径；
- `edges` 中的 `from` 和 `to` 必须都已在 `nodes` 中声明；
- **务必删除模板自带的 `is_template_example: true`**。

---

## 第三步：注入内置模板生成离线网页

1. 仅在执行本步时按需读取同目录下的 [assets/map-template.html](assets/map-template.html)；
2. 保持模板的 CSS 与 `<script id="atlas-runtime">` 原样不动；
3. **仅替换** `<script id="atlas-data" type="application/json">...</script>` 内的 JSON：
   - 嵌入前将字符串中的所有 `<` 统一转义为 `\u003c`，防止意外闭合 `</script>` 标签；
4. 写入 `docs/architecture/<scope>-map.html`（内置运行时会在浏览器打开时自动校验字段与引用完整性）。

---

## 第四步：交付网页与自顶向下文字导览

向用户汇报生成的 HTML 文件路径，并附一段简明文字导览，帮助打开网页前先建立全局认知：
- 系统分哪几层、各层核心职责是什么；
- 主入口在哪里；
- 核心业务数据流如何依次穿过关键模块。
