# ff66ccff-skills Agent 自主安装指南（Harness-Agnostic Install Guide）

> **设计原则**：本套技能轻量化、零外部依赖——`skills/` 下共 10 个自包含目录、总计 **16 个文件**（10 份 `SKILL.md` + 5 份按需读取的 `references/*.md` + `ff-visualize/assets/map-template.html`）。将本指南交给任意 AI 代理（**DeepSeek Harness `dsh`**、Claude Code、Codex CLI、Antigravity、Gemini CLI、Cursor、OpenCode、Windsurf 等），代理即可安全完成安装、升级或卸载。

---

## 一、给用户的一句话安装指令

- **全局安装（推荐，跨项目共享）**：
  > 请阅读本仓库的 `docs/install-guide.md`，按其中的 5 个步骤把 `skills/` 下的 10 个技能安装到当前宿主的**用户级（全局）** skills 目录，并完成安装后自检。
- **安装到指定业务仓库（项目级）**：
  > 请阅读本仓库的 `docs/install-guide.md`，将 `skills/` 下的 10 个技能安装到目标仓库 `<target-repo-path>` 的**项目级** skills 目录，并完成自检。

---

## 二、待安装的 10 个技能目录（共 16 个文件）

```text
skills/
├── ff66ccff/SKILL.md                       # 工作流导航 + resume / handoff / retro
├── ff-initial/
│   ├── SKILL.md                            # 项目结构规划、AGENTS.md 与 .worktrees/
│   └── references/agents-template.md       # AGENTS.md 精简模板参考
├── ff-design/SKILL.md                      # 方向发散 + 分轮提问收敛 -> design.md
├── ff-specwrite/
│   ├── SKILL.md                            # 开源复用调研 + 单向模块依赖表 -> spec.md
│   └── references/decoupling-guide.md      # FR×DP 示例表与 4 种解耦招数
├── ff-develop/SKILL.md                     # 任务图拆解 + 干净子代理 TDD 实现 -> tasks.md
├── ff-debug/SKILL.md                       # 稳定复现命令 + 可证伪假设 + 回归修复
├── ff-review/
│   ├── SKILL.md                            # 双视角干净子代理审查 + 行为等价简化
│   └── references/checklist.md             # 7 大类详细审查清单
├── ff-update/SKILL.md                      # 结构清理、测试与密钥门禁、Commit/Push/PR/Worktree
├── ff-perf/
│   ├── SKILL.md                            # 性能基准 + 瓶颈剖析 + 方案选型联动优化
│   └── references/tools.md                 # 全栈跑分与剖析工具速查表
└── ff-visualize/
    ├── SKILL.md                            # 自顶向下源码拓扑与数据流梳理
    ├── references/schema.md                # JSON 字段规范与最小示例
    └── assets/map-template.html            # 零依赖无障碍离线交互地图模板
```

---

## 三、给 AI Agent 的标准安装步骤（共 5 步）

### 步骤 1：核验源仓库完整性
确认本仓库 `skills/` 下上述 10 个技能目录及 16 个文件齐全，无缺失或损坏链接。

### 步骤 2：确定当前宿主目标目录 `<DEST_SKILLS_DIR>`
先核对宿主当前官方文档与版本，确认下表的目录/调用语法仍有效；再检查相关环境变量覆盖，按用户指定的作用域（全局 vs 项目级）确定目标父目录。本表最后更新于 2026-11-30，如与官方文档冲突，以官方文档为准：

| 宿主（Harness） | 用户级全局目录（含环境变量覆盖） | 项目级目录 | 兼容共享路径 | 调用方式示例 |
| :--- | :--- | :--- | :--- | :--- |
| **DeepSeek Harness (`dsh`)** | `${DSH_HOME:-~/.dsh}/skills`（默认 `~/.dsh/skills`） | `<project>/.dsh/skills` | `~/.agents/skills`、`<project>/.agents/skills` | `/ff-design`、`/ff66ccff` 或模型自发加载 |
| **Claude Code（平铺模式，推荐）** | `${CLAUDE_CONFIG_DIR:-~/.claude}/skills` | `<project>/.claude/skills` | — | `/ff-design`、`/ff66ccff` 或自动调用 |
| **Claude Code（插件模式，互斥）** | `${CLAUDE_CONFIG_DIR:-~/.claude}/plugins/ff66ccff` | `<project>/.claude/plugins/ff66ccff` | — | `/ff66ccff:ff-design` |
| **OpenAI Codex CLI** | `~/.agents/skills` | `<project>/.agents/skills` | `${CODEX_HOME:-~/.codex}/skills` | `$ff-design`、`@ff-design` 或自动调用 |
| **Antigravity (AGY)** | `~/.gemini/config/skills` | `<project>/.agents/skills` | 兼容旧路径 `~/.gemini/antigravity/skills` | `/ff-design` 或按技能名触发 |
| **Gemini CLI** | `~/.gemini/skills` | `<project>/.gemini/skills` | `~/.agents/skills`、`<project>/.agents/skills` | 按 description 自动激活或点名 |
| **Cursor** | `~/.cursor/skills` | `<project>/.cursor/skills` | `~/.agents/skills`、`<project>/.agents/skills` | `/ff-design` 或自然语言触发 |
| **OpenCode** | `${XDG_CONFIG_HOME:-~/.config}/opencode/skills` | `<project>/.opencode/skills` | `~/.claude/skills`、`~/.agents/skills` | 原生 `skill` 工具激活 |
| **Windsurf / Devin Local** | `~/.config/devin/skills` | `<project>/.devin/skills` | `~/.agents/skills`、`<project>/.agents/skills` | `@ff-design` 或自动触发 |

> **关键路径注意事项**：
> 1. **多宿主通用目录**：若用户同时使用 `dsh`、Codex、Cursor、Gemini CLI 或 OpenCode，可询问是否统一安装到 `~/.agents/skills`（或项目级 `.agents/skills`），一份安装多端生效；注意在 `dsh` 中项目级 `.dsh/skills` 优先级高于 `.agents/skills`，切勿在同一宿主扫描范围内重复安装两份。
> 2. **Claude Code 严禁双装**：平铺模式与插件模式严格二选一（详见 [adapters/claude-code/README.md](../adapters/claude-code/README.md)）。

### 步骤 3：复制前安全检查
1. **防误伤源仓库**：解析 `<DEST_SKILLS_DIR>` 的真实路径（`realpath`），确认它不等于、不位于本源仓库内部，也不是本仓库的祖先目录。
2. **防双层嵌套**：必须是 `<DEST_SKILLS_DIR>/ff-design/SKILL.md`，禁止出现 `.../skills/skills/ff-design`。
3. **备份与暂存严禁放进被扫描的 skills 目录内**：`dsh` 等目录扫描器会扫描 `<DEST_SKILLS_DIR>` 下的所有一级子目录（包括 `.bak-*`、`.tmp-*` 隐藏目录）。若覆盖升级旧版，备份与暂存目录**必须放在系统临时目录（`/tmp` 或 `%TEMP%`）**，绝不在 `<DEST_SKILLS_DIR>` 内留备份文件夹。
4. **不跟随符号链接递归删除**：若目标同名目录是 symlink 或 Windows Junction，向用户确认后仅移除链接本身（unlink），绝不递归删除其指向的目标。
5. **旧版清理**：若目标目录存有早期 v1 裸名目录（`initial`、`design`、`specwrite` 等或 `_shared`），升级替换时先移出旧版目录再落位新版目录，避免残留旧文件。

### 步骤 4：实体复制 10 个技能目录
将 `skills/` 下的 10 个目录完整复制到外部暂存区核对无误后，原子替换至 `<DEST_SKILLS_DIR>/`（保留各技能自带的 `references/` 与 `assets/`，排除 `.DS_Store`、`Thumbs.db` 等系统杂项；若为 Claude Code 插件模式，按 `adapters/claude-code/README.md` 组装 `.claude-plugin/` + `skills/` 并运行 `claude plugin validate`）。

### 步骤 5：安装后自检与汇报
1. 确认 `<DEST_SKILLS_DIR>` 下 10 个 `<skill>/SKILL.md`、5 个 `references/*.md` 与 `ff-visualize/assets/map-template.html` 均已就位；
2. 确认 `<DEST_SKILLS_DIR>` 内无 `.bak-*`、`.tmp-*` 等暂存目录；
3. 向用户汇报实际安装路径，并提示刷新或新开会话即可通过 `/ff66ccff`、`/ff-design` 等命令或自然语言触发。

---

## 四、升级与卸载

- **升级**：重跑步骤 1–5，通过外部临时目录安全替换 10 个 `ff66ccff` / `ff-*` 文件夹。
- **卸载**：向用户确认后，仅删除 `<DEST_SKILLS_DIR>/` 下的 `ff66ccff` 与 9 个 `ff-*` 目录，不触碰用户的其他自定义技能。
