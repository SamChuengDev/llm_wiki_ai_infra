---
title: HCCL 昇腾集合通信库
tags:
  - HCCL
  - communication
  - all-reduce
  - NPU
  - distributed
created: 2026-08-05
updated: 2026-08-05
last_updated: 2026-08-05
source: ["migrated from ascend-llm-wiki"]
---

# HCCL 昇腾集合通信库

## 1. 概述

HCCL（Huawei Collective Communication Library）是华为昇腾平台的集合通信库，类似于 NVIDIA NCCL。它提供多卡多机之间的高效通信能力，是昇腾分布式训练的基础组件。在 [[concepts/dualpipe]] 等流水线并行策略中，HCCL 是实现计算与通信重叠的关键基础设施。

## 2. 核心功能

HCCL 支持以下集合通信操作：

- **all-reduce** — 多卡数据归约并广播
- **all-gather** — 多卡数据收集并广播
- **reduce-scatter** — 多卡数据归约并分散
- **all-to-all** — 多卡间全交换
- broadcast、reduce、scatter 等基础操作

## 3. 关键环境变量最佳实践

推荐设置以下环境变量以保障大规模训练稳定性：

| 环境变量 | 推荐值 | 说明 |
|---------|--------|------|
| `HCCL_CONNECT_TIMEOUT` | `7200` | 连接超时时间（秒），多机场景下建议设置较大值 |
| `HCCL_BUFFSIZE` | `300` | 通信缓冲区大小（MB），影响通信吞吐 |
| `HCCL_EXEC_TIMEOUT` | `7200` | 执行超时时间（秒），防止大模型训练时超时中断 |
| `HCCL_ALG_MULTIPLE_DIMENSION_SPLIT_RATIO` | `0.75` | 多维度拆分比例，优化多卡通信拓扑 |

### 网卡与内部链路变量（2026-11 按开源仓官方文档校正）

> 旧版本页称以下变量"不应手动设置"——**此口径有误**，已按 cann-hccl 开源仓官方文档校正：

- `HCCL_SOCKET_IFNAME` — 官方 Host 建链网卡选择手段（支持 `eth`/`^eth`/`=eth0`/`^=eth0` 四种语法，取最先匹配）。默认按"docker/lo 以外网卡字典序"自动选择，多网段/容器场景**可能选到不通网卡导致建链失败（EI0015/EI0006）**，此时应显式配置。优先级：`HCCL_IF_IP` > `HCCL_SOCKET_IFNAME` > 自动选择。
- `HCCL_INTRA_ROCE_ENABLE` — 仅在使用 **LLM-DataDist** 作为集群管理组件的场景生效（A3），非该场景无需配置；A2 仅 Atlas 200T A2 Box16 支持。
- `HCCL_DISABLE_NHR` — 未出现在开源仓官方文档中，勿使用；控制 Server 间算法请用 `HCCL_ALGO`。

完整环境变量参考（含默认值、取值范围、约束）见 [[../operations/hccl-env-vars-reference|HCCL 环境变量参考]]。

## 4. 常见错误

### `hcclCommInitRootInfoConfig` 失败（error code 4, RootInfoDetect failed）

该错误通常由硬件异常事件引起，例如 NPU 卡出现异常后通信链路被隔离。

## 5. 通信融合算子

为了提升计算与通信效率，HCCL 提供了一系列将矩阵乘与集合通信融合的算子，减少显存搬运和 kernel launch 开销：

- `npu_mm_all_reduce_base` — 矩阵乘 + all-reduce 融合
- `npu_mm_reduce_scatter_base` — 矩阵乘 + reduce-scatter 融合
- `npu_all_gather_base_mm` — all-gather + 矩阵乘 融合

这些算子通常在自动并行或手动并行策略中通过通信拆分（communication splitting）自动插入。

## 6. 故障排查

更多 HCCL 相关错误及排查方法，请参见：
- [[troubleshooting/hccl-errors|HCCL 通信错误排查（RAS/RootInfoDetect 案例）]]
- [[troubleshooting/hccl-fault-diagnosis-ei|HCCL 故障诊断指南（EI 错误码 + 分阶段排查流程）]] — 开源仓官方 34 篇故障诊断文档全量提炼
- [[operations/hccl-perf-analysis|HCCL 性能分析与调优方法]] — profiling task 级判读（RDMASend 耗时 ≠ 通信耗时等三条核心规则）
- [[concepts/hccl-coll-algorithms|HCCL 集合通信算法详解与使用约束]] — 算法原理、约束与算子支持矩阵
- [[hccl-dayu-comm-behaviors|HCCL 大禹（Dayu）机型通信行为]] — mainboard 0x48 机型识别、NDA 判定、对称内存门禁大禹分支、CCU NHR 大禹优先级（开源仓源码视角）