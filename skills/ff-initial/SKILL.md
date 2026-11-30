---
name: ff-initial
description: Use when the user asks to initialize a new repository, set up engineering conventions for an existing project, scaffold directory structure, write or update AGENTS.md, or configure git worktrees. 中文触发：项目初始化、AGENTS.md、git worktree 配置；已有规范直接写业务代码用 ff-develop。
---

# 项目初始化与工作区配置（ff-initial）

- **适用时机**：新仓库从零起步、给老项目补齐工程约定与 `AGENTS.md`，或建立 `.worktrees/<feature>` 隔离工作树。
- **核心原则**：先查本地事实再提问；先向用户列出改动清单，获确认后再落盘。
- **最终产出**：最小目录结构、精炼版 `AGENTS.md` 与（按需）隔离工作树。

---

## 第一步：先扫描本地事实，不问能自己查到的问题

动手或向用户提问前，先静默检查三类信息：

1. **技术栈与工具链**：检查 `package.json`、`pyproject.toml`、`Cargo.toml`、`go.mod`、`Makefile`、CI 配置、Linter 与测试配置。
2. **已有协作文档**：检查是否已有 `AGENTS.md`、`CLAUDE.md`、`GEMINI.md` 以及规格目录（如 `docs/specs/`）。
3. **Git 现场**：运行 `git status --short --branch` 与 `git worktree list`，确认当前是非 Git 目录、尚无 `HEAD` 提交的新仓，还是已有分支的仓库。

本地能读到的事实一律自行核实；仅在技术栈选型、目录归属或是否建隔离工作树存在分歧时，在主会话向用户确认。

---

## 第二步：规划目录结构，确认后再创建

- **老项目（存量仓库）**：尊重原有目录、命名与工具链，只增量补齐缺失的文档入口（默认 `docs/specs/`、`docs/architecture/`）、`.gitignore` 规则与 `AGENTS.md`。
- **新项目（空白仓库）**：按对应语言生态惯例，只建“最小可测闭环”（源码目录、包管理配置、Lint/类型检查、1 个能跑绿的最小测试样例、`.gitignore`），不为尚未开发的功能提前建空目录。
- **确认门禁**：先列出准备新建或合并的文件清单、拟写入的验证命令及 Git/Worktree 操作，**获用户确认后再落盘**。

---

## 第三步：生成或增量更新 `AGENTS.md`

如果仓库已有 `AGENTS.md`，完整保留原有业务规则，只做增量合并。推荐结构模板见 [references/agents-template.md](references/agents-template.md)。

内容保持精炼，只写 AI 靠扫一遍目录看不出来的信息：

1. **实测通过的核心命令**：安装、开发、构建、类型检查、Lint、单测命令（写入前必须亲手跑通核实，不写猜测命令）。
2. **目录与规格路径索引**：用一句话标明各核心模块职责，以及工作流文档默认位置 `docs/specs/<feature>/`（文档首行标 `Status: draft|approved (YYYY-MM-DD)`）。
3. **4 条默认编码约定**：
   - 不确定需求时先提问，不靠猜写代码；
   - 只写满足当前需求的最简实现，不做提前抽象；
   - 只改与任务直接相关的代码行，顺手清理自己引入的无用引用；
   - 动手前先确定可运行的测试或验收命令。
4. **技能速查**：简列 `ff66ccff` 与各 `ff-*` 技能的一句话职责。

> 如果用户使用 Claude Code 或 Gemini CLI 且项目尚无对应入口文件，可按需建一个仅含 `@AGENTS.md` 的薄跳转文件（如 `CLAUDE.md`），不要复制第二份全文。

---

## 第四步：配置 Git 与 `.worktrees/<feature>`（按需）

仅在用户确认需要时执行：

1. 若无 `.git`，执行 `git init`，确保 `.gitignore` 包含常见构建产物、`.env*`（保留 `.env.example`）和 `/.worktrees/`。
2. 建工作树前先确认两件事：
   - 运行 `git check-ignore -q .worktrees/`，确保忽略规则已生效；
   - 确认仓库至少已有一次提交（无 `HEAD` 时，先询问用户是否提交初始骨架）。
3. 创建隔离工作树：
   ```sh
   git worktree add ".worktrees/<feature>" -b "feat/<feature>"
   ```
   修缺陷用 `fix/<slug>`，性能调优用 `perf/<feature>`。进入工作树跑通基线测试后，向用户汇报路径与分支名。
