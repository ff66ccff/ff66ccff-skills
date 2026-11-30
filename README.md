# ff66ccff — 轻量化跨 Harness 个人开发工作流 Skills

从四个主流 Vibe Coding 技能包（Matt Pocock Skills、Karpathy Guidelines、Superpowers、Addy Osmani Agent Skills）提炼核心工程杠杆，收敛为 **10 个高可读、跨 Harness 通用的轻量化技能**，重点针对 **DeepSeek Harness (`dsh`)** 打磨，同时无缝兼容 Claude Code、Codex CLI、Antigravity、Gemini CLI、Cursor 与 OpenCode。

- **主文档清晰 + 细节按需下沉**：10 个技能共 **16 个文件**（10 份 `SKILL.md` + 5 份按需加载的 `references/*.md` + `ff-visualize` 的 `assets/map-template.html`），主文档聚焦清晰步骤与边界红线，长表格与示例下沉到 `references/`，100% 自包含且零外部依赖。
- **全开放目录 + 精准触发面**：统一标准 `name` + `description` Frontmatter；管控阶段靠前置条件措辞防抢跑，设计型与动作型技能（`design` / `develop` / `debug` / `review` / `perf` / `visualize`）支持代理按意图自发调用与跨技能串联，其中 `design` 先于 `develop`。
- **极简人类可读门禁**：业务规格文档首行统一使用 `Status: draft (YYYY-MM-DD)` → `Status: approved (YYYY-MM-DD)`，用一行 `git diff docs/` 替代繁重的哈希状态机。

---

## 一、工作流全景

```text
  [ff66ccff] 工作流地图 · 跨会话恢复(resume) · 交接指针(handoff) · 环境复盘(retro)
       │
       ▼
  [ff-initial] 先查后问 · 项目脚手架(先审后建) · 精炼 AGENTS.md · .worktrees/<feature>
       │
       ▼
  [ff-design] 2–3 方向发散 → 分轮提问收敛 ──► design.md (draft → approved)
       │
       ▼
 [ff-specwrite] 先搜 GitHub 成熟开源库 + 单向模块依赖表解耦 ──► spec.md (draft → approved)
       │                                                                       ▲
       ▼                                                                       │ (用户拍板方案后自动串联)
  [ff-develop] 按依赖序拆 tasks.md · 干净子代理 TDD 逐项实现 ◄──► [ff-debug] 稳定复现命令 · 可证伪假设 · 外科修复
       │
       ▼
  [ff-review] 双视角干净子代理并行审查(Spec+架构 / 状态+安全+可靠性+前端体验) + 行为等价简化
       │
       ▼
  [ff-update] 结构清理 · 测试门禁 · 密钥扫描 · Commit / Push / PR / Worktree 清理

  按需支线：[ff-perf] 全栈基准工具 → 剖析头号瓶颈 → 权威调研列方案 ──┘
           [ff-visualize] 自顶向下源码拓扑 + 端到端数据流离线交互网页 (map-template.html)
```

---

## 二、十大核心技能一览

| 技能目录 | 定位 | 核心杠杆与交付物 |
| :--- | :--- | :--- |
| [ff66ccff](skills/ff66ccff/SKILL.md) | 地图与管家 | 按场景选技能表，以及 `resume`（现场续接）、`handoff`（稀疏指针交接单）、`retro`（工作环境复盘） |
| [ff-initial](skills/ff-initial/SKILL.md) | 阶段（显式） | 盘点现有栈与 Git 状态 → 确认目录规划 → 生成实测命令版 `AGENTS.md`（含参考模板）→ 按需建 `.worktrees/<feature>` |
| [ff-design](skills/ff-design/SKILL.md) | 阶段（按意图自动） | 自己查代码事实、主会话问决策：先发散 2–3 方向，再分轮追问收敛出 `docs/specs/<feature>/design.md` |
| [ff-specwrite](skills/ff-specwrite/SKILL.md) | 阶段（承接/显式） | 先搜 GitHub 评估开源复用与薄 Adapter 隔离，再画单向 `FR × DP` 依赖表（含解耦参考），产出 `spec.md` |
| [ff-develop](skills/ff-develop/SKILL.md) | 动作（可自发） | 按单向依赖序编排 `tasks.md`（隔离共享文件），传精简上下文派发干净子代理 TDD 实现，收尾拉起 `ff-review` |
| [ff-debug](skills/ff-debug/SKILL.md) | 动作（可自发） | 构造稳定报错的复现命令 → 最小化场景与 `git bisect` / 3–5 可证伪假设排查 → 写回归测试并源头最小修复 |
| [ff-review](skills/ff-review/SKILL.md) | 动作（可自发） | 并行派发双视角只读子代理（含详细检查清单），修清 P0/P1 后做 100% 行为等价代码简化 |
| [ff-update](skills/ff-update/SKILL.md) | 阶段（显式） | 清理临时残留、同步文档、跑通全量测试、显式路径 `git add` + 密钥扫描，按指令 Commit / Push / PR / 清理 worktree |
| [ff-perf](skills/ff-perf/SKILL.md) | 按需（可自发） | 区分仅跑分与全程调优两种模式，配全栈工具速查表 → 剖析头号瓶颈 → 调研列方案供拍板并联动复测 |
| [ff-visualize](skills/ff-visualize/SKILL.md) | 按需（可自发） | 自顶向下采集真实源码分层与业务数据流（含 JSON 规范参考），注入内置模板输出离线交互地图 `docs/architecture/<scope>-map.html` |

---

## 三、快速安装（DeepSeek Harness 优先 & 跨宿主通用）

把 [docs/install-guide.md](docs/install-guide.md) 交给你的 AI 代理即可自动完成安全安装与自检：

> 请阅读本仓库的 `docs/install-guide.md`，将 `skills/` 下的 10 个技能安装到当前宿主的用户级全局（或指定项目）skills 目录，并完成自检。

### 常用宿主目录与真实触发方式速查

所有技能命名严格匹配 `^[a-z0-9]+(?:-[a-z0-9]+)*$`，不使用伪造的 `::` 语法：

> 宿主目录、环境变量与调用语法会随产品版本变化；下表最后更新于 2026-11-30。安装前请让代理先以各宿主当前官方文档或 `--help` 为准。

| 宿主（Harness） | 用户级全局目录 / 项目级目录 | 调用示例 |
| :--- | :--- | :--- |
| **DeepSeek Harness (`dsh`)** | `${DSH_HOME:-~/.dsh}/skills`（或 `~/.agents/skills`） / `.dsh/skills`（或 `.agents/skills`） | `/ff-design`、`/ff66ccff` 或由模型自发调用 |
| **Claude Code（平铺，推荐）** | `${CLAUDE_CONFIG_DIR:-~/.claude}/skills` / `.claude/skills` | `/ff-design`、`/ff66ccff` 或自动调用 |
| **Claude Code（插件，与平铺互斥）** | `${CLAUDE_CONFIG_DIR:-~/.claude}/plugins/ff66ccff` | `/ff66ccff:ff-design`（见 [adapters/claude-code/README.md](adapters/claude-code/README.md)） |
| **OpenAI Codex CLI** | `~/.agents/skills` / `.agents/skills` | `$ff-design`、`@ff-design` 或自动调用 |
| **Antigravity (AGY)** | `~/.gemini/config/skills` / `.agents/skills` | `/ff-design` 或按技能名触发 |
| **Gemini CLI / Cursor / Windsurf** | `~/.agents/skills`（或各自专属目录） / `.agents/skills` | 斜杠命令、`@ff-design` 或按 description 自动匹配 |
| **OpenCode** | `${XDG_CONFIG_HOME:-~/.config}/opencode/skills` / `.opencode/skills` | 原生 `skill` 工具加载 `ff-design` / `ff66ccff` |

---

## 四、溯源与许可证

本仓库原创内容采用 [CC BY-NC 4.0](LICENSE) 许可（禁止商业使用）；第三方组件的许可与归属见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) 与 [LICENSES/](LICENSES/)。

演进记录见 [CHANGELOG.md](CHANGELOG.md)。
