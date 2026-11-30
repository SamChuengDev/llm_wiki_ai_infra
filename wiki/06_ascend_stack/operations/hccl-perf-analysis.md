---
title: HCCL 性能分析与调优方法（官方 perf_analysis 提炼）
tags:
  - HCCL
  - profiling
  - performance
  - tuning
  - NPU
created: 2026-11-26
updated: 2026-11-26
last_updated: 2026-11-26
source: ["hccl 开源仓 docs/zh/user_guide/perf_analysis/（8 个文档全量）+ recommended_config.md，gitee.com/ascend/cann-hccl"]
---

# HCCL 性能分析与调优方法

来源：cann-hccl 开源仓 `perf_analysis/` 官方文档提炼。带宽口径判读见 [[../../05_fact/npu_supernode_bandwidth_methodology|NPU 超节点带宽计算口径]]。

## 1. 官方分析总流程

**核心前提**：集合通信是**通信域内全局协同行为**，单 rank 的 Profiling 无法定位问题，**必须采集全量 rank 的 Profiling 数据**。

两步：① 采集全量 Profiling（msprof 体系或 HCCL Test）；② 判读瓶颈点，按"下发 / 执行"阶段细分（四典型场景：算子行为分析、典型算子行为、快慢卡、交换机拥塞丢包）。

## 2. 数据采集

- **方式一**：msprof / 性能调优工具体系采集。
- **方式二**：HCCL Test 工具：
  ```bash
  export HCCL_TEST_PROFILING=1          # 默认 0
  export HCCL_TEST_PROFILING_PATH=/home/profiling   # 默认 /var/log/npu/profiling
  ```
- **采集等级要求**：需显示 task 级编排（notify/memcpy）须**至少采集 level 1**。
- 数据解析用 msprof 命令 / MindStudio Insight（CANN 层→Communication(HCCL) 层→task 级详情）。

## 3. Profiling 层级与字段

- **CANN 层**：`AscendCL@OpType::ALLGATHER` 等，一个条目 = 一次算子下发（host 编排下发、device 异步执行，通常互相掩盖；**下发成瓶颈时 device 出现空泡**）。
- **Communication(HCCL) 层**：`Group` = 通信域；`Plane0-X` = 通信流（每 Plane 一条流，多流并发利用 HCCS 链路）；`hcom_allReduce_xx` = 算子执行流程。
- **task 级字段**：耗时、notify_id、src rank、dst rank、size、bandwidth。

## 4. task 类型与三条核心判读规则

| task 类型 | 含义 |
|---|---|
| Notify Record / Notify Wait | 置/等待 notify 寄存器（同步） |
| RDMASend（同步） | 机间 RoCE 同步任务，置**对端** notify |
| Memcpy | 机内/片内拷贝 |
| Reduce_Inline | 拷贝随路归约 |
| RDMASend（数据） | 机间 RoCE 数据通信（WQE 下发） |

**三条官方判读规则（务必记住，防止误判带宽）**：
1. **RDMASend 用数据量区分同步/数据任务：同步任务固定 4 字节，数据任务为实际通信量**。
2. **RDMASend（数据）的耗时 ≠ 实际通信耗时**——它只是把 WQE 敲到 QP 队列的耗时；实际通信耗时 = 数据量/带宽，或参考其后**紧邻的下一个 notify wait 耗时**。
3. **传输耗时 vs 同步等待耗时分开看**：传输看 Memcpy/Reduce_Inline/RDMASend（数据）的耗时与带宽；**同步等待看 Notify Wait**——快慢卡场景下 notify wait 被计入算子总耗时，是"通信慢"的主要假象来源。

**典型双机 AllReduce task 编排**（单 rank）：用户内存→HCCL Buffer 的 Memcpy → 节点内 RS（前同步 + Reduce_Inline + 尾同步）→ 节点间 AR（机间同步 = RDMASend(notify record) + notify wait；机间数据 = RDMASend(数据) + RDMASend(notify record) + notify wait）→ 节点内 AG → HCCL Buffer→用户输出内存。

## 5. 快慢卡分析（slow_fast_card_analysis）

**机理**：通信算子执行前需与对端前同步；对端未执行到同一算子时本端 notify wait 等待被计入算子耗时——**"通信算子慢"多为假象，实为各卡到达时间不一致**。

方法论：横向比对各卡同一算子的到达时间与耗时构成 → 识别快/慢卡 → 排查卡间差异根因。**官方根因清单**：① 前置计算算子性能波动；② 通信算子下发瓶颈（host 侧行为导致慢卡算子未及时下发）。

## 6. 交换机拥塞丢包（switch_congestion_loss，A3/A2）

- **现象**：Profiling 中出现**长达 4 秒左右的 notify wait** → 一般为网络配置问题导致丢包重传。
- **定位**：`hccn_tool -i {DeviceId} -stat -g`，观察 **`roce_new_pkt_rty_num`** 统计值是否在任务执行期间**增加** → 网络丢包重传。
- **处理**：转交换机侧配置排查。

## 7. 通信下发瓶颈优化

1. **CPU 绑核**：下发耗时受 host CPU 调度影响，绑核防切核损耗。
2. **`HCCL_OP_EXPANSION_MODE="AIV"` 提升下发性能**——注意 AIV 支持场景有限，多通信域并发会抢核导致死锁等不可预期行为（官方原文警告）。

## 8. 重执行对整网性能影响（判读方法论）

- **关键通信域**：其性能变化引起整网端到端大幅变化的域（Profiling 对比各 Group 通信占比；PP 的 BatchSendRecv 异步、占比小，非关键）。
- 开重执行后单域由异步展开变**同步展开**；是否劣化整网取决于：① 关键通信域是否开了重执行；② 展开开销能否被计算掩盖（开销 = 前后算子空隙 − 可掩盖计算，如 150us 空隙 − 50us 计算 = 100us 劣化）。
- 实测：TP 在 Server 内（≤16）不开 Server 内重执行 → 无影响；非关键域开 → 0.03%~1%；关键域开且可掩盖 → 0.06%；**关键域开且不可掩盖（跨超节点非亲和）→ 3%**。
- 详见 [[../operations/hccl-env-vars-reference|环境变量参考]] 重执行节。

## 9. 交叉引用

- [[../../05_fact/hccl_sw_hw_principles|HCCL 软硬件原理]] — 7.x 节诊断顺序与调优手段
- [[../../05_fact/npu_supernode_bandwidth_methodology|带宽口径与 algbw/busbw 解读]]
- [[../troubleshooting/hccl-fault-diagnosis-ei|HCCL 故障诊断]] — 超时报错的故障侧对应（EI0002）
- [[../operations/hccl-env-vars-reference|HCCL 环境变量参考]] — 推荐配置（recommended_config）与展开模式
- [[a5-communication-tuning|A5 通信调优]] — 展开模式实践
