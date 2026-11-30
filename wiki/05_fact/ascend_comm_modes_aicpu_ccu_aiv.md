---
title: "Fact: 昇腾三种通信展开模式原理总结（AICPU/CCU/AIV）"
tags: [status/stable, category/fact, domain/hccl, domain/ascend]
last_updated: 2026-11-26
source: WIKI 集合通信知识库（蔡鑫 00664093），三个页面：
  - AICPU: https://wiki.huawei.com/domains/195528/wiki/415892/WIKI2026082512451922
  - CCU: https://wiki.huawei.com/domains/195528/wiki/415892/WIKI2026082512451963
  - AIV: https://wiki.huawei.com/domains/195528/wiki/415892/WIKI2026082512451974
confidence: high
status: active
open_questions:
  - CCU Memory Slice 数量 1526 为 WIKI 原文，数量级存疑（1526 个 × 4KB ≈ 6MB，是否为 512/1024 级取整值待芯片手册确认）
  - CCU 更详细架构 wiki（https://wiki.huawei.com/domains/76578/wiki/385093/WIKI2026061511466814）未读取，若需 CCU_MS/CCU_SCHED 模式差异需补读
contradictions: []
---

# Fact: 昇腾三种通信展开模式原理总结（AICPU/CCU/AIV）

> HCCL 集合通信在 Device 侧有三种任务展开/执行载体：**AICPU 模式**（Host 下发单算子任务、AICPU 做算法编排展开）、**CCU 模式**（UB 子系统内 CCU 硬件单元直接执行集合通信）、**AIV 模式**（AI Vector Core 以共享内存 + MTE 搬运直驱通信）。对应 `HCCL_OP_EXPANSION_MODE` 的 AICPU_TS / CCU_MS / CCU_SCHED / AIV 等取值。

## 1. 核心事实 (Core Fact)

### 1.1 AICPU 通信模式：算法编排从 Host 下沉到 Device 侧 AICPU

**HostCPU 模式 vs AICPU 模式的本质区别是"算法编排/任务展开"发生在哪一侧**（两页对比图佐证）：

| 维度 | HostCPU 任务展开 | AICPU 任务展开 |
|---|---|---|
| HCCL-Host 职责 | 算法编排/任务展开 + 任务下发（展开在 Host 完成） | 仅算子任务下发（每算子一个 AICPU 任务） |
| 任务队列 | Host 直接把任务序列下发到 Device 的 Stream（通信 Task 队列） | 算子任务先进通信算子 Kernel 队列，AICPU 执行后展开的任务再进通信 Task 队列 |
| 算法编排/任务展开位置 | Host 侧 HCCL-Host | Device 侧 AICPU 上的 HCCL-Device 入口函数 |
| 共同点 | 硬件调度器 TS（STARS）从 Stream 取任务，按任务类型调度给不同执行引擎（UB 引擎、RS、AR、AG、RDMA 引擎等） | 同左 |

**AICPU 模式算子主流程（8 步，Host 4 步 + Device 4 步）**：
1. Host 侧：计算通信资源诉求 —— 每个算法按自身逻辑计算所需通信资源。
2. Host 侧：创建通信资源 —— 主流程调用 RTS 接口创建。
3. Host 侧：通信资源 H2D 拷贝 —— 资源信息从 Host 拷贝至 Device 侧储存。
4. Host 侧：算子任务下发 —— 下发算子的 AICPU 任务至 Device 侧。
5. Device 侧：TS 调度 AICPU 任务，AICPU 执行进入 HCCL-Device 函数入口。
6. Device 侧：AICPU 根据通信算法做算法编排/任务展开，展开为一系列任务。
7. Device 侧：AICPU 批量下发任务。
8. Device 侧：调度器按任务类型调度给不同硬件单元（SDMA/UDMA 等）执行。

### 1.2 CCU 通信模式：UB 子系统内的硬件通信单元

**CCU 位置与数量**：CCU 位于 Union Die 中的 UB 子系统内；每个 David 芯片有 2 个 Union Die，因此每芯片有 2 个 CCU 单元。（芯片架构图佐证：Union Die 的 UB 子统含多 UB 实例（B00/B01/B02），每实例带 SLLC/SIOE、UBOE、TP_AA、SP_AA、CS、MMU、IMP 及 CCU 单元。）

**CCU 内部架构资源清单**：

| 部件 | 全称/含义 | 数量 | 单位规格 |
|---|---|---|---|
| Instruction | CCU 指令 | 32K | 每个 32B |
| MS | Memory Slice，片上 Buffer，暂存数据 | 1526 | 每个 4KB |
| GSA | GatherScatter addresslist，地址寄存器 | 3072 | 每个 8B |
| Xn | 通用寄存器，存放参数 | 3072 | 每个 8B |
| CKE | Checklist Entry，同步寄存器（多 bit，用以同步） | 1024 | 每个 8B |
| Channel | Channel 映射表（映射到 Jetty） | 128 | 每个 64B |
| LoopEngine | 并发执行实体，自动完成循环展开，不同 LoopEngine 间并发执行 | 200 | — |

内部结构图另示：LoopEngine 接收 STARS（硬件调度器）的调度；SQE/Instr 存放指令。

**CCU 通信原理（以 Reduce / Broadcast 为例，RankSize=5、Root=0）**：

- **单次 Reduce**：Step1 从 5 个 NPU 的 HBM 各读一片数据存入 MemorySlice；Step2 在 CCU 内部从 MemorySlice 读数据做 Reduce 并写回 MemorySlice；Step3 将 Reduce 结果从 MemorySlice 搬入目标 HBM。
- **单次 Broadcast**：Step1 将 Root 的待广播数据从 HBM 搬入 MemorySlice；Step2 将 MemorySlice 数据搬运到其它 NPU 的 HBM。
- 示意图组件：Mission Commander（任务指挥器）、Mission/Program、Checklist Board（对应 CKE）、Logical Bus、Reduce Actor、INST 指令序列 ×8、底部各 NPU 的 HBM。

### 1.3 AIV 通信模式：共享内存 IPC + MTE 搬运的 Vector Core 直驱

**基本原理**：基于共享内存的 IPC（Inter-Process Communication）机制 + AICore 内 MTE（Memory Transfer Engine）的数据搬运能力实现集合通信。MTE 搬运依赖**内存语义**，A5 代际称为 **UBMem 协议**。

**核心实现流程**：
1. 将 CclBuffer 注册成为共享内存，所有 rank 间的 CclBuffer 可被任意 rank 访问和读写（Load/Store 语义）。每 rank 的内存布局为 cclBuffer + Sync（同步信号区）+ Flag 三段。
2. 通过 AscendC 编程，以 **AI Vector Core 为并行粒度**，利用 MTE 的数据搬运能力实现数据跨卡搬运。

**MTE 引擎三种 DMA 流水线**：

| PIPE 类型 | 含义 | 作用 |
|---|---|---|
| MTE1 | DMA 流水线 | L1 → {L0A/L0B, UBUF} |
| MTE2 | DMA 流水线 | {DDR/HBM/L2} → {L1, L0A/B, UBUF}（数据搬入） |
| MTE3 | DMA 流水线 | UBUF → {DDR/HBM/L2, L1}（数据搬出） |

**DataCopyGm2Gm 跨卡搬运原理**（自定义函数，非 Ascend 原生接口，基于 DataCopy/DataCopyPad 实现）：
1. DataCopy 将一块 HBM 数据（Global Mem）搬入核内 UBuf（Local Mem）。
2. DataCopy 将核内 UBuf 数据搬出到另一块 HBM。
3. Local HBM 和 Remote HBM 均为共享内存，通过内存搬运方式实现跨卡通信（MTE2 搬入 / MTE3 搬出，经 BIU 出入核）。

**软同步机制（Record/Wait，非硬件同步）**：
1. AIV 通信时额外申请一块 HBM Buffer 存放同步信号。
2. 每个 AIV kernel 下发时携带 tag 参数（整形，一定次数内不重复，视为 kernel 唯一标识）。
3. **Record**：通知方 Core 将当前 kernel 的 tag 值经 MTE3 写入同步 Buffer 的指定偏移（偏移由算法规划）。
4. **Wait**：等待方 Core 经 MTE2 从同步 Buffer 固定偏移循环读取 tag，与当前 kernel 的 tag 比较，相等则同步到达、结束等待，否则持续等待。

## 2. 设计背景 (Background & Rationale)

- **AICPU 模式**的意义：任务展开下沉到 Device 侧 AICPU，Host 只下发单算子任务，减少 Host 参与度与 Host-Device 交互次数，避免 Host 侧编排成为大规模 rank 下的瓶颈；AICPU 可就近批量下发任务给 TS 调度。
- **CCU 模式**的意义：通信控制完全硬件化——CCU 作为 UB 子系统内的专用硬件单元，用指令 + LoopEngine 并发 + MemorySlice 暂存的模式执行集合通信原语，摆脱对通用执行引擎的依赖，实现通信与计算更彻底的解耦/卸载。
- **AIV 模式**的意义：通信算子与计算算子同构（都是 AI Core 上运行的 AscendC kernel），以 Vector Core 为并行粒度、共享内存 Load/Store 直驱，省去消息语义开销；配合 UBMem 内存语义统一编址，天然适合总线互联域内的小消息低时延场景。
- 三种模式对应 HCCL 展开模式环境变量取值（AICPU_TS/CCU_MS/CCU_SCHED/AIV），选择逻辑与支持矩阵详见 [[wiki/05_fact/hccl_sw_hw_principles]]。

## 3. 应用场景与约束 (Constraints)

- **AICPU 模式**：Host 侧只做资源准备与单任务下发；算法编排逻辑在 Device 侧 HCCL-Device 入口执行——排查通信任务未下发/下发顺序问题时需区分 Host 侧与 AICPU 侧两段。
- **CCU 模式**：每芯片仅 2 个 CCU（每 Union Die 1 个），LoopEngine 并发上限 200；Reduce 中间数据驻留 MemorySlice（片上 4KB×N），单次可聚合数据量受片上 Buffer 容量约束。
- **AIV 模式**：依赖 CclBuffer 共享内存注册 + 内存语义（UBMem/总线互联域），跨 RoCE 网络域不可用此内存语义路径；同步为软同步（tag 轮询），高竞争下 Wait 自旋可能占用 Vector Core 时间。
- MTE 搬运链固定为 HBM ↔ UBuf 两段式（MTE2 入 / MTE3 出），跨卡数据必经核内 UBuf 中转。

## 4. 相关配置或引用 (References)

```yaml
# 与展开模式相关的 HCCL 环境变量（详见 hccl_sw_hw_principles 第 7 节）
HCCL_OP_EXPANSION_MODE: AICPU_TS | AIV | CCU_MS | CCU_SCHED   # 算子任务展开模式
# AIV 模式配套：CclBuffer 注册共享内存 + tag 软同步（Record/Wait）
# CCU 模式配套：Instruction/MS/GSA/Xn/CKE/Channel/LoopEngine 硬件资源
```

- 来源 WIKI（集合通信知识库 / HCCL / 通信模式详解）：Aicpu通信模式原理、CCU通信模式原理、AIV通信模式原理（均蔡鑫 00664093 创建，2026-08-25）。
- CCU 更详细架构：https://wiki.huawei.com/domains/76578/wiki/385093/WIKI2026061511466814（未读取，待补）。

## 5. 沉淀与关联

- 关联知识点: [[wiki/05_fact/hccl_sw_hw_principles]] —— HCCL 软硬件原理与展开模式支持矩阵（AICPU_TS/AIV/CCU_MS/CCU_SCHED）
- 关联知识点: [[wiki/05_fact/davinci_core_architecture]] —— MTE/UBuf/Davinci Core 结构与 STARS(TS) 调度器
- 关联知识点: [[wiki/05_fact/ascend_a5_nda_nrd_architecture]] —— AIV 直驱 RDMA（NDA）是 AIV 模式向跨机内存语义的延伸
- 关联知识点: [[wiki/05_fact/ub_protocol_base_spec_2_1]] —— UBMem/Load-Store 功能层是 AIV/CCU 模式的协议基础
- 关联知识点: [[wiki/05_fact/ascend_hardware_generations_comparison]] —— 各机型硬件形态与展开模式的对应关系
- 关联知识点: [[wiki/06_ascend_stack/components/hccl-dayu-comm-behaviors]] —— 大禹机型上 CCU/AIV 展开模式的源码行为视角
