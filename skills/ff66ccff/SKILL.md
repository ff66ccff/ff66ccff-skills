---
name: ff66ccff
description: Use when the user explicitly invokes ff66ccff, asks which workflow skill fits the current situation, or asks to resume progress, write a session handoff, or run a retrospective. 中文触发：工作流导航、恢复进度（resume）、交接单（handoff）、阶段复盘（retro）；仅需绘制架构图时用 ff-visualize。
---

# 工作流导航与会话管家（ff66ccff）

- **适用时机**：不确定当前该用哪个技能、需要跨会话恢复进度（Resume）、写交接单（Handoff）或做阶段复盘（Retro）。
- **操作原则**：你是工作流路由器，不只是复述列表；在推荐某个技能或建议跳过某一步之前，先读取目标技能的 `SKILL.md`。
- **文档约定**：所有业务规格文档首行用 `Status: draft (YYYY-MM-DD)` 或 `Status: approved (YYYY-MM-DD)` 标明状态，变更统一用 `git diff docs/` 核对。

---

## 一、按当前场景与规模选技能

### 主干开发流（可按任务规模 S / M / L 裁剪）

> 明确需求可直接进 `ff-develop` 按 **S / M / L** 规模裁剪步骤（涉及鉴权、加密、数据迁移等高风险改动自动升档，规则见 `ff-develop`）；方向模糊则先走 `ff-design`。

| 你现在的情况 | 推荐技能 | 核心产出 |
| :--- | :--- | :--- |
| 新仓库起步、补齐规范或建隔离工作树 | `ff-initial` | 目录骨架、`AGENTS.md`、`.worktrees/<feature>` |
| 想法还模糊，有多种产品或交互走法 | `ff-design` | `docs/specs/<feature>/design.md` |
| 方向已拍板，需要开源选型与模块解耦 | `ff-specwrite` | `docs/specs/<feature>/spec.md` |
| 规格明确或 S/M 档明确改动，准备写代码 | `ff-develop` | `docs/specs/<feature>/tasks.md`（按需）与代码实现 |
| 遇到报错、测试失败或线上回归 | `ff-debug` | 复现命令、根因定位与回归测试修复 |
| 代码写完，准备合并前审查与简化 | `ff-review` | 审查结论、P0/P1 修复与等价简化 |
| 开发收尾，要清理、提交、推 PR 或删工作树 | `ff-update` | 干净提交、PR 或清理后的工作区 |

### 两条按需支线

| 你现在的情况 | 推荐技能 | 核心产出 |
| :--- | :--- | :--- |
| 刚接手陌生代码库，想看清模块架构与数据流 | `ff-visualize` | `docs/architecture/<scope>-map.html` 离线交互网页 |
| 要跑性能基准测试，或排查卡顿并提速 | `ff-perf` | `bench/` 脚本、`perf.md`，拍板后自动联动 `ff-specwrite` 与 `ff-develop` |

---

## 二、阶段边界：什么时候换会话方式

每完成一个阶段（设计拍板、任务实现、审查结束），**默认原地继续**；仅在满足以下情况之一时切换方式：

- **下一步与当前完全独立**（例如转去处理另一个不相关任务）→ 清空当前会话上下文（使用宿主提供的清空或新会话能力）；
- **要跨会话、换工作区或移交他人** → 按下文写 `handoff.md` 交接单；
- **子任务边界清晰、只需要结果回传** → 派发独立子代理执行；
- **对话过长、开始变慢或开始遗忘前文（接近上下文上限约 70–80%）** → 在阶段边界压缩上下文（不要在阶段中途压缩；具体命令按宿主提供的能力执行）。

---

## 三、会话管理三动作

### 1. 恢复进度（Resume）
当用户说“继续 / resume / 恢复现场”时：
1. 静默运行 `git status --short --branch`、`git worktree list` 与 `git log -n 5 --oneline`；
2. 扫描 `docs/specs/` 下活跃特性的 `handoff.md`、`design.md`、`perf.md`、`spec.md`（看首行 `Status:`）及 `tasks.md` 中首个未勾选项 `- [ ]`（若 `AGENTS.md` 指定了其他规格目录，按其路径扫描）；
3. 用 3–5 行向用户汇报当前现场与下一步动作，直接加载对应 `ff-*` 技能续接。

### 2. 跨会话交接（Handoff）
当上下文逼近上限、需切换工作区或暂停交接时，写入 `docs/specs/<feature>/handoff.md`：
- **只写指针，不抄全文**：记录当前分支/工作树、最新 Commit、关联文档路径及首行状态、已完成与待办任务编号、未决问题，以及一条可复现的验证命令；
- 明确写清**下一会话建议优先调用的 `ff-*` 技能**；
- 严格把所有 API Key、Token、密码和隐私数据替换为 `<REDACTED>`。

### 3. 阶段复盘（Retro）
交付完成后（尤其是经历反复返工或排障后），回顾本次会话摩擦，针对**代理工作环境**（而非业务代码）提出 1–3 条改进建议，按需写入 `docs/specs/<feature>/retro.md`：
- **重复犯机械错误** → 优先补 Linter、类型检查、测试或脚本门禁，而不是写更长的文档；
- **找文件绕弯路** → 在项目 `AGENTS.md` 补一行精准的路径索引；
- **反复出现判断偏差** → 只把机器无法判定的取舍，沉淀进编码规范供 `ff-review` 执行。
