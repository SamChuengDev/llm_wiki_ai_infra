---
title: "Fact: 训练框架对硬件错误的感知与容错处理——业界实践综合（PyTorch/Meta/NVIDIA/TorchFT/昇腾）"
tags: [status/stable, category/fact, fault-tolerance, watchdog, checkpoint, training, goodput]
last_updated: 2026-11-27
source: "2026-11-27 web 检索综合：PyTorch 官方 blog/docs（Flight Recorder、TORCH_NCCL_* 环境变量）、昇腾官方文档（TorchNPU WatchDog、MindCluster 断点续训、MindIO TFT/UCE/ARF）、NVIDIA NeMo Resiliency、arXiv 2607.01646（DeadPool）/2605.17821（TierCheck）、Databricks 博客、Meta Llama 3 公开故障统计"
confidence: high
status: active
open_questions: ["昇腾进程级/算子级在线恢复在 A5 万卡规模的实际恢复耗时与成功率公开数据不足", "MindIO TFT 副本显存开销公式（N(B)×12×副本数 GB）对 FP8 训练场景的折减系数待验证"]
contradictions: []
---

# Fact: 训练框架对硬件错误的感知与容错处理（业界最佳实践）

## 1. 核心事实 (Core Fact)

框架层感知建立在驱动 RAS 链路之上（见 [[npu_hardware_error_sensing_chain]]），有五类机制、处理按恢复粒度分层。

### 1.1 感知机制五件套

1. **同步路径**：异步任务下发模型下，硬件错误在下一个 stream 同步点以 RuntimeError 抛出；错误"粘性"（发生后该卡后续任务全部失败）→ 快速 fail-fast。
2. **看门狗（核心）**：NCCL/HCCL 本身无错误检查，硬件 hang 使集合通信无限挂起。PyTorch c10d NCCL watchdog 轮询 Work 对象（CudaEvent 包裹），超时（默认 10min）抛 "Watchdog caught collective operation timeout"；`TORCH_NCCL_ASYNC_ERROR_HANDLING` 控制超时动作（默认 3=tear down 进程）。**昇腾对应**：TorchNPU WatchDog（`HCCL_ASYNC_ERROR_HANDLING=1`，PyTorch≥2.1 默认开），每个 process_group 一线程，支持算子执行异常/通信超时/**ERROR CQE 检测**（对应 HCCL EI0013）。报超时的 rank 往往非根因（与 HCCL EI0002 首报错定界一致）。
3. **心跳与 hang 检测**：`TORCH_NCCL_ENABLE_MONITORING=1` 二级监视线程（watchdog 自身心跳超时也 abort）；NVIDIA Resiliency Extension/`ft_launcher` rank 级心跳（默认 300s）+ 按训练阶段分段超时（setup:600/step:180/ckpt:420）+ hang 自动重启；昇腾集群侧 = Device Plugin+ClusterD+NodeD+Volcano 四组件健康检测。
4. **跨 Rank 遥测**：PyTorch Flight Recorder（`TORCH_NCCL_TRACE_BUFFER_SIZE` 环形缓冲、超时 dump）+ `TORCH_NCCL_DESYNC_DEBUG`（culprit rank）；昇腾对应 HCCL 根节点定位 DFX（CONNECT TIMEOUT DETECT RESULT）+ 集群心跳。
5. **带外健康感知**：dmesg RAS / npu-smi / DCGM 巡检；CE 频度趋势亚健康预警、提前隔离（Databricks fleet 层实践）。

### 1.2 处理机制：恢复粒度金字塔

万卡级故障是常态：Meta Llama 3（16K H100）54 天 **419 次意外中断**（≈每 3h 一次，GPU 占 58.7%）；公开 32K 卡部署 678 次中断，HBM+PCIe+NCCL watchdog 三类占 49.9%；608 卡 H100 实测每 1.9h 一次；1% 年化故障率下 1024 卡跑 30 天故障概率 57%。

| 层级 | 机制 | 代表 | 恢复代价 |
|---|---|---|---|
| L1 | Job 级 fail-fast + ckpt 重启（基线） | 通用 | 重跑 ckpt 间隔工作，万卡重拉小时级 |
| L2 | 异步/分布式 checkpoint | PyTorch DCP（分片并行+跨规模重载）、async_save、MindIO ACP（先内存再落盘） | 分钟级 |
| L3 | Pod 级/进程级重调度（缩小爆炸半径） | 昇腾断点续训五级：Job→Pod→进程级重调度→进程级在线恢复→算子级在线恢复（逐级回退） | 分钟~秒级 |
| L4 | 免重启热替换/在线恢复 | DeadPool（off-critical-path 内存 ckpt+communicator 重建，零开销+<40s）；TorchFT（FT-DDP 多 replica 组）；NVIDIA hot-swap（async TP+延迟梯度同步）；昇腾 MindIO TFT/UCE/ARF（优化器副本+**UCE 当前 Step 恢复**+临终 ckpt） | 秒级近零损失 |
| L5 | 优雅容错（设备原地自恢复，Pod 不动） | 昇腾优雅容错模式；Google TPU 秒级在线恢复 | 最优 |

### 1.3 配套关键实践
- **Checkpoint 频率是第一杠杆**：间隔决定重跑量（一天一存=平均重跑 12h）。方向：分片异步写、分层存储（TierCheck 本地/对端内存差分+远端持久，<10s）、内存 ckpt 与计算重叠（DeadPool 零开销）。
- **临终 checkpoint（last-gasp）**：致命故障退出前抢救保存，损失压缩到个位数 step；MindIO TFT 副本显存开销 ≈ 参数量N(B)×12×副本数 GB。
- **数据管道也要 checkpoint**：只存模型状态，resume 后 sampler 位置错乱会**静默损坏模型**（Databricks）。
- **度量用 goodput**（有效算力占比）而非 throughput；MTBF 越短恢复越慢 goodput 崩得越快。
- **自动诊断闭环**：故障自动分类+遥测聚合（Meta）；昇腾 MS Advisor/EI 码+根节点定位 DFX。

## 2. 设计背景 (Background & Rationale)

- 集合通信的全局同步语义天然放大单点故障，watchdog 超时是"感知挂起"的唯一手段；但 watchdog 自身依赖 CUDA/NCCL API 也可能 hang，故需要二级心跳——感知机制本身也要容错。
- L1 重启在大 MTBF 时代够用；万卡 MTBF 进入小时级后，恢复时间必须压到分钟以下，否则 goodput 不可接受——这是 L2~L5 全部演进的动力。

## 3. 应用场景与约束 (Constraints)

- TorchNPU WatchDog 建议：`init_process_group`/`new_group` 的 timeout 设为大于 `HCCL_CONNECT_TIMEOUT`/`HCCL_EXEC_TIMEOUT`。
- MindIO TFT：ZeRO-1 only、DP Size 为偶数且能被副本数整除、不支持级联故障、需状态正常卡数 > world_size/2；副本显存可能 OOM 需扩容。
- 昇腾进程级在线恢复当前仅支持片上内存故障和网络故障；算子级在线恢复仅支持芯片网络/灵衢网络故障；其余回退重调度。
- ft_launcher hang 检测依赖 Slurm（非 Slurm 需手动设 GROUP_RANK）。

## 4. 相关配置或引用 (References)

```bash
# PyTorch 感知
export TORCH_NCCL_ASYNC_ERROR_HANDLING=3        # 默认；超时 tear down 进程
export TORCH_NCCL_TRACE_BUFFER_SIZE=2000         # Flight Recorder 环形缓冲
export TORCH_NCCL_ENABLE_MONITORING=1           # watchdog 心跳二级监控
# 昇腾感知
export HCCL_ASYNC_ERROR_HANDLING=1              # TorchNPU WatchDog（PyTorch>=2.1 默认开）
export HCCL_EXEC_TIMEOUT=7200                    # HCCL 看门狗（实际超时=设定+20s）
```

## 5. 沉淀与关联
- 前置链路: [[wiki/05_fact/npu_hardware_error_sensing_chain|NPU 硬件错误的万卡训练软件感知链路]]（硬件→驱动 RAS→Runtime 的下半段是本页上半段的输入）
- 关联知识点: [[wiki/06_ascend_stack/troubleshooting/hccl-fault-diagnosis-ei|HCCL 故障诊断]]（EI0002 首报错定界 = watchdog 超时非根因原理）
- 关联知识点: [[wiki/06_ascend_stack/troubleshooting/hccl-errors|HCCL 错误排查]]（EXEC_TIMEOUT 实际超时 +20s）
