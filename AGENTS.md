# ff66ccff-skills 仓库维护指南

本仓库维护一套以 **DeepSeek Harness (`dsh`)** 为主要目标宿主、同时 100% 跨 Harness 通用的轻量化个人开发工作流。每个技能保持主文档清晰易读、关键细节按需下沉到 `references/`，不依赖外部校验脚本或重型运行时。

---

## 1. 目录职责

- `skills/`：10 个可直接平铺安装到任意 Agent Skills 宿主的自包含技能（10 份 `SKILL.md` + 5 份按需加载的 `references/*.md` + `ff-visualize/assets/map-template.html`）
  - 1 个工作流地图与会话管家：`ff66ccff`（路由导览、`resume` / `handoff` / `retro`）
  - 7 个开发阶段入口：`ff-initial`、`ff-design`、`ff-specwrite`、`ff-develop`、`ff-debug`、`ff-review`、`ff-update`
  - 2 个按需工程支线：`ff-perf`、`ff-visualize`
- `docs/install-guide.md`：跨宿主 Agent 自主安装纯文本指南（含 `dsh`、Claude Code、Codex、Antigravity、Gemini CLI、Cursor、OpenCode 等官方目录与安全替换规范）
- `adapters/claude-code/`：可选的 Claude Code 插件外壳配置，不侵入 `skills/` 核心

---

## 2. 技能编写与维护原则

1. **跨 Harness 标准 Frontmatter**：`SKILL.md` 顶部仅保留单行 `name`（匹配 `^[a-z0-9]+(?:-[a-z0-9]+)*$` 且与目录名一致）与 `description`（以 `Use when ` 开头，只写触发条件与前置信号，不复述内部步骤）。
2. **软约束区分触发面**：阶段管控型技能（`ff66ccff`、`ff-initial`、`ff-specwrite`、`ff-update`）在 `description` 中写明显式请求或上游拍板前置条件以抑制抢跑，同时保留跨技能串联通道（如 `ff-perf` 自动拉起 `ff-specwrite`）；设计型（`ff-design`）与动作型（`ff-develop`、`ff-debug`、`ff-review`、`ff-perf`、`ff-visualize`）技能支持代理按情境自发调用，其中 `ff-design` 先于 `ff-develop`。
3. **契合 `dsh` 执行边界**：向用户提问统一留在主会话，子代理仅做只读事实搜集或接收精简上下文指针执行独立任务；正文按工程能力描述，不硬编码特定宿主私有工具名，不泄漏本机绝对路径。
4. **人类与代理同样好读**：主文档 `SKILL.md` 采用“顶部速览 + 分步清单 + 清晰红线”结构，每行只说清一件事；较长的模板、工具表或细项清单放入同目录 `references/` 按需读取。业务规格文档统一用首行 `Status: draft|approved (YYYY-MM-DD)` 与 `git diff docs/` 跟踪变更。
5. **改动后轻量自检**：修改技能或参考文档后，核对 10 份 Frontmatter（单行 `name`/`description`、`Use when ` 前缀、不复述内部步骤）、相对链接有效性、`docs/install-guide.md` 与 `README.md` 中的分类计数及 `schema.md` 与模板校验的一致性。全仓相对链接一行自检：`python -c 'import pathlib,re; bad=[(str(f),l) for f in pathlib.Path(".").rglob("*.md") for l in re.findall(r"\]\((?!https?://|#)([^)#]+)",f.read_text("utf-8")) if not (f.parent/l).resolve().exists()]; assert not bad, bad; print("links OK")'`
6. **版本控制边界**：未经用户明确要求，不在本仓库执行自动提交、推送或全局宿主配置安装。
