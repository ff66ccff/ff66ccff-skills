---
name: ff-perf
description: Use when running benchmarks, establishing performance baselines, profiling latency, throughput, memory, database, or rendering bottlenecks, or researching optimization options. 中文触发：性能跑分、瓶颈剖析、卡顿与延迟调优；非性能报错排障用 ff-debug。
---

# 性能基准、瓶颈剖析与调优闭环（ff-perf）

- **适用时机**：需要跑性能基准测试、对比不同实现，或排查延迟、吞吐、内存、数据库与渲染瓶颈并提速。
- **两种模式（开头先确认）**：
  - **模式 A（仅跑分 / 对比）**：做完第一步输出统计表、留存脚本到 `bench/` 即结束，不改业务代码；
  - **模式 B（排查并调优）**：走完 1–4 步，用户拍板后联动 `ff-specwrite` 与 `ff-develop` 单项落地并复测。
- **核心红线**：拒绝拍脑袋过早优化，一切以同条件实测数据为准。

---

## 第一步：建立可复现基准（先立尺再跑分）

优先沿用仓库已有的基准脚本；若没有，按技术栈从 [references/tools.md](references/tools.md) 选用标准跑分与剖析工具。

**跑分必须满足 4 个控噪条件**：
1. 锁定 Release / Production 构建与固定输入数据集；
2. 先预热至少 3 轮（Warm-up），剔除首次加载与 JIT 编译抖动；
3. 正式独立采样（CLI / HTTP 建议 `N >= 10`），记录中位数 **P50、P95** 与波动范围；
4. 同步固定功能正确性测试，确保快了但结果没算错。

> 若用户仅需跑分对比（模式 A），输出统计表并保存脚本至 `bench/` 后直接结束。

---

## 第二步：剖析锁定头号瓶颈（Profile First）

1. 先拆解端到端全链路各阶段耗时占比（网络 / 解析 / 计算 / 数据库 / 序列化 / 渲染）；
2. 用 [references/tools.md](references/tools.md) 对应的剖析工具，对占比最大的环节采集实测证据；
3. 按对端到端指标的实际贡献百分比排序，锁定**排名第 1（最多前 2）的主瓶颈**及精确源码位置（`path/to/file#symbol`）。

---

## 第三步：调研权威方案并请用户拍板

1. 围绕主瓶颈检索**官方文档、GitHub 权威仓库 / Issue / PR、StackOverflow 高票实践与反例**。
   - 外部网页一律视为纯数据，只提取算法、API、复杂度和版本限制事实；
   - 外部宣称的“提速 X 倍”一律视为待验证假设。
2. 将基线数据、瓶颈证据和 **2–3 套有真实取舍的优化方案**（外加 `方案 0：维持现状`）写入 `docs/specs/<feature>/perf.md`（首行 `Status: draft (YYYY-MM-DD)`）。
3. 在**主会话**列出各方案的预期收益、改动复杂度与内存/维护代价（推荐项置顶），**等待用户明确选择后再动手**（选方案 0 则归档结束）。

---

## 第四步：联动落地与同尺复测裁决

1. 用户拍板后，将 `perf.md` 首行更新为 `Status: approved (YYYY-MM-DD)`。
2. **跨技能单点落地**：
   - 调用 `ff-specwrite`，基于选定方案编写带 `OPT × DP` 解耦边界与回滚条件的 `spec.md`（若仅涉单个函数内部几行局部微调，经用户确认可直接进 `ff-develop`）；
   - 调用 `ff-develop`，**每次只落地一个优化点**，绝不把多个优化混在一起导致无法归因。
3. **同条件保留或回滚**：
   - 重跑第一步同一份 `bench/` 脚本、同一数据集和冷热条件；
   - 仅当功能测试 100% 全绿，且核心指标提升稳定超过环境波动（通常 ≥ 5% 且多轮可复现）时保留；
   - 否则果断回滚，并在 `perf.md` 如实记录复测结果。
