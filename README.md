# 你好，我是 hea1 👋

这些项目由我从实际需求出发，与 AI 一起实现和迭代——近期围绕**大模型在线推理性能剖析与算力系统可靠性**在 96GB Blackwell 真机上完成了两组闭环实测与流式网关/路由实现，也做过顺手的本地 MCP 工具和几个把**建模、可视化与交互**规则拆开来玩的浏览器实验。

**[个人主页 hea1.org →](https://hea1.org/)** · [实验笔记](https://hea1.org/notes/)

## 大模型推理与算力可靠性实测

- **[SLO-Guard (`llm-serving-guard-96g`)](https://github.com/TH0RGOODMAN/llm-serving-guard-96g)** [![CI](https://github.com/TH0RGOODMAN/llm-serving-guard-96g/actions/workflows/ci.yml/badge.svg)](https://github.com/TH0RGOODMAN/llm-serving-guard-96g/actions/workflows/ci.yml)（MIT）— 面向单节点高密度推理（`vLLM` + 非量化 `Qwen3-32B` BF16 / Blackwell 原生 `FP8 KV Cache`）的 Roofline 标定、`@triton.jit` 融合算子剖析与无侵入式 OpenAI SSE 双车道流控降级网关。

  实测摘要：单并发解码达物理显存带宽上限 `94.9%`；`FP8 KV` 扩容上下文池 `1.88×`（`173,056` Tokens）；手写 Triton 单遍融合 `RMSNorm` 较 Eager 提速 `7.3×–10.5×`（片外稳态 `1,522.8 GB/s`）；3 随机种子混合突发下短查询 P95 TTFT 压缩 `22.4×`（`3.48s → 0.156s`），短查询 SLO 与重型任务完成率双 `100%` · 含 `pytest` 套件与零显卡回放 `src/demo_local.py`
- **[Sentinel-Router (`llm-gray-failure-sentinel`)](https://github.com/TH0RGOODMAN/llm-gray-failure-sentinel)** [![CI](https://github.com/TH0RGOODMAN/llm-gray-failure-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/TH0RGOODMAN/llm-gray-failure-sentinel/actions/workflows/ci.yml)（MIT）— 面向多副本 `vLLM` 推理集群隐性“亚健康灰故障”（`/health` 仍返回 `200 OK` 但尾延迟劣化）的跨层物理指纹解耦与被动流式遥测自愈负载均衡器。

  实测摘要：融合轻量级 NVML 功耗与显存控制器利用率消除纯延迟重叠模糊性（112 条流式样本四工况识别准确率 `91.1%`）；同卡双独立 `vLLM` 副本测试下故障期慢卡用户流量泄漏压降 `80.5%`（`48.7% → 9.5%`），P90 首字延迟压缩 `4.6×`（`432ms → 93ms`），故障消除约 `2s` 内经金丝雀探测自动恢复均衡负载 · 含 `pytest` 套件与零显卡回放 `src/demo_local.py`

## 近期工具

- **[北航云盘 MCP / CLI](https://github.com/TH0RGOODMAN/buaa-drive-local-mcp)**（MIT）— 让支持 MCP 的 AI 在指定同步目录内查找、读取和更新 Markdown / TXT 文本。

  前提：非官方 Windows Alpha；需已登录官方客户端和指定同步目录 · [Alpha 发布页](https://github.com/TH0RGOODMAN/buaa-drive-local-mcp/releases/tag/v0.2.0-alpha.1)
- **[FlClash Control](https://github.com/TH0RGOODMAN/flclash-control)**（GPL-3.0-or-later）— 为运行中的 FlClash GUI 提供命令行与 stdio MCP 控制，直接切换监听与代理模式。

  前提：实验性 Windows x64 / 0.8.93；需先构建安装带控制桥的兼容版，wheel 仅为控制端 · [安装说明](https://github.com/TH0RGOODMAN/flclash-control/blob/main/docs/usage.md) · [v0.2.0 发布页](https://github.com/TH0RGOODMAN/flclash-control/releases/tag/v0.2.0)

## 交互实验

| 作品 | 可以试什么 | 入口 |
| --- | --- | --- |
| [机械装配实验室](https://github.com/TH0RGOODMAN/assembly-training-lab) | 爆炸拆解与分步动画、五件三维装配、空间引导和训练 / 考核 | [在线体验](https://hea1.org/assembly-training-lab/) |
| [寻路与风险实验室](https://github.com/TH0RGOODMAN/evacuation-pathfinding-lab) | 编辑地图与风险权重，比较最短路和加权路，导出可复现结果 | [在线体验](https://hea1.org/evacuation-pathfinding-lab/) |
| [双机调度实验室](https://github.com/TH0RGOODMAN/engineering-optimization-examples) | 修改工时与权重，用甘特图比较直观派单和精确最优安排 | [在线体验](https://hea1.org/engineering-optimization-examples/) |

## 实验笔记

- [谁先加工，为什么要看权重？](https://hea1.org/notes/scheduling-priorities/) —— 加权完工目标、排序规则和可复现小模型。
- [最短的路，为什么可能要绕一绕？](https://hea1.org/notes/shortest-and-risk/) —— 路径长度与风险代价的取舍。
- [位置对了，为什么还是装不上？](https://hea1.org/notes/assembly-rules/) —— 顺序、位置、姿态与有解释力的反馈。

实验原型不构成现实安全或技能认证；各项目适用范围与许可证以对应仓库为准（个人主页与北航云盘 MCP 为 MIT，FlClash Control 为 GPL-3.0-or-later）。

---

Practical local tools and small browser experiments in modeling, visualization, and interaction, built from everyday needs with AI.
