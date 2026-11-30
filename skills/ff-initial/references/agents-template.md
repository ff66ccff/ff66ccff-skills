# AGENTS.md 精简模板参考（ff-initial）

新建项目时，可按以下精简骨架生成仓库根目录的 `AGENTS.md`（老项目则按此维度增量补齐）：

```markdown
# 项目协作指南

## 常用命令（已实测通过）
- 安装依赖：`<install-cmd>`
- 本地开发：`<dev-cmd>`
- 类型检查 / Lint：`<lint-cmd>`
- 运行测试：`<test-cmd>`
- 生产构建：`<build-cmd>`

## 目录与规格索引
- `src/`：<核心业务源码职责一句话说明>
- `tests/`：<测试目录说明>
- `docs/specs/<feature>/`：需求设计、技术规格与任务清单（文档首行标 `Status: draft|approved (YYYY-MM-DD)`）
- `docs/architecture/`：架构拓扑地图（由 `ff-visualize` 生成）

## 编码约定
1. 不确定需求或存在歧义时先提问，不靠猜写代码。
2. 只写满足当前需求的最简实现，不做提前抽象。
3. 只改动与当前任务直接相关的代码行，顺手清理自己引入的无用引用。
4. 动手前先确定可运行的测试或验收命令。

## 常用工作流技能
- `ff66ccff`：工作流导航、恢复进度（resume）、写交接单（handoff）、阶段复盘（retro）
- `ff-design` / `ff-specwrite`：想法收敛出 `design.md`、开源选型与模块解耦出 `spec.md`
- `ff-develop` / `ff-debug`：拆任务按 TDD 实现、系统化复现与根因排障
- `ff-review` / `ff-update`：代码审查与等价简化、清理与安全提交交付
- `ff-perf` / `ff-visualize`：性能基准与调优闭环、架构拓扑可视化
```
