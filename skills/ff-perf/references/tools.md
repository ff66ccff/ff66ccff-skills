# 全栈性能基准与剖析工具速查表（ff-perf）

仓库没有现成基准脚本时，按技术栈选用以下标准工具：

| 场景层级 | 标准跑分工具（Bench） | 瓶颈剖析工具（Profile） | 核心关注指标 |
| :--- | :--- | :--- | :--- |
| **CLI / 跨进程命令** | `hyperfine`（自带预热与异常值提示） | 阶段计时打点、系统调用追踪 | 端到端耗时 P50 / P95、冷热缓存差 |
| **JS / TS / Node** | `vitest bench`、`tinybench` | `node --cpu-prof`、`--heap-prof` | 每秒操作数（ops/s）、事件循环阻塞、堆内存与 GC |
| **Python** | `pytest-benchmark`、`timeit` | `py-spy`、`cProfile`、`memray` | 函数累计耗时占比、I/O vs CPU、内存峰值 |
| **Rust / Go / 原生** | `criterion`、`go test -bench` + `benchstat` | `pprof`、`perf` + FlameGraph | ns/op、allocs/op、CPU 耗时热点栈 |
| **HTTP / 后端服务** | `k6`、`autocannon`、`wrk` | 链路分段计时 + CPU/内存剖析 | 吞吐 req/s、P50 / P95 / P99 延迟、错误率 |
| **数据库 / SQL** | 固定规模种子数据压测脚本 | `EXPLAIN (ANALYZE, BUFFERS)`、慢查询日志 | 实际扫描行数、缓存命中率、N+1 查询次数 |
| **Web 前端 / 渲染** | `Lighthouse` CLI、Playwright Trace | Chrome DevTools Performance 火焰图 | LCP / INP / CLS、>50ms 长任务、无效重渲染 |
