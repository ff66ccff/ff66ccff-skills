---
name: ff-visualize
description: Use when onboarding to an unfamiliar codebase, explaining system architecture top-down, or asked to build an interactive HTML webpage visualizing module topology and data flows. 中文触发：架构可视化、模块拓扑与数据流地图；跨会话续接进度用 ff66ccff。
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

严格遵循内置运行时要求的字段白名单与引用完整性（完整字段约束与最小示例见 [references/schema.md](references/schema.md)）：

- **严禁添加白名单之外的额外字段**（否则内置校验会中止渲染）；
- `meta.lang` 仅支持 `"zh-CN"` 或 `"en"`；所有 `id` 必须以字母或数字开头，仅含 `[a-zA-Z0-9._-]`；
- 所有 `path` 必须使用仓库相对路径；`edges` 与 `flows` 引用的 `id` 必须已声明；
- **不要保留 `is_template_example: true`**。

---

## 第三步：脚本化注入内置模板（严禁全文读入 HTML）

内置模板 [assets/map-template.html](assets/map-template.html) 体积较大（约 66 KB），**不要把整个 HTML 读入上下文再人工重写**，改用本地脚本精准注入，确保 CSS 与 `<script id="atlas-runtime">` 原样不动：

1. 将第二步组装好的纯 JSON 写入系统临时目录（如 `$TMPDIR` / `%TEMP%` 下的 `atlas-data.json`；若写仓库内 `.tmp/` 需先确认已被 `.gitignore` 忽略，交付前删除），先核对 JSON 合法性与白名单字段；
2. 选用当前环境可用的 Python（`python3` / `python` / `py -3`）或 Node 执行一次性替换脚本（Windows `cmd.exe` 下可先写为临时 `.py` 文件运行后删除），仅替换 `<script id="atlas-data" type="application/json">...</script>` 内部并把 `<` 转义为 `\u003c`，直接输出至 `docs/architecture/<scope>-map.html`：
   ```sh
   # 按当前环境将 python 替换为 python3 或 py -3
   python -c '
   import json, pathlib, re, sys
   tpl, data_path, out = map(pathlib.Path, sys.argv[1:4])
   payload = json.dumps(json.loads(data_path.read_text("utf-8")), ensure_ascii=False, indent=2).replace("<", "\\u003c")
   updated, n = re.subn(
       r"(<script id=\"atlas-data\" type=\"application/json\">)[\s\S]*?(</script>)",
       lambda m: f"{m.group(1)}\n{payload}\n{m.group(2)}", tpl.read_text("utf-8"), count=1
   )
   assert n == 1, "atlas-data tag not found"
   out.parent.mkdir(parents=True, exist_ok=True)
   out.write_text(updated, "utf-8")
   ' "<skill-dir>/assets/map-template.html" "<temp-dir>/atlas-data.json" "docs/architecture/<scope>-map.html"
   ```
3. 清理临时文件（无 Python 时用 Node `fs` 等价替换；仅在无脚本环境时回退为定向片段替换）。内置运行时会在浏览器打开时自动校验字段与引用完整性。

---

## 第四步：交付网页与自顶向下文字导览

向用户汇报生成的 HTML 文件路径，并附一段简明文字导览，帮助打开网页前先建立全局认知：
- 系统分哪几层、各层核心职责是什么；
- 主入口在哪里；
- 核心业务数据流如何依次穿过关键模块。
