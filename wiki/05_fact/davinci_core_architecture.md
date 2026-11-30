---
title: "Fact: 达芬奇（Davinci）芯片架构知识——昇腾训练调优硬件底座"
tags: [status/stable, category/fact, topic/davinci, topic/ascend, topic/aicore, topic/kernel]
last_updated: 2026-11-26
source: [raw/docs/2026-11-26-davinci-core-architecture-sources.md, Davinci基本架构讲解.pptx, https://wiki.huawei.com/domains/195528/wiki/415892/WIKI2026090712737976]
confidence: high
status: active
open_questions: [WIKI《芯片架构》页 Union Die 图内标注（SLLC/SIOE 等模块）OCR 噪声较大，精确名称待人工核对 raw/docs/davinci-chip-arch-wiki-content.png]
contradictions: []
---

# Fact: 达芬奇（Davinci）芯片架构知识——昇腾训练调优硬件底座

> 面向"昇腾上模型训练调优"的知识储备：把训练/算子调优中常见的概念（tiling、UB、双流水、Cube/Vector 精度差异、MTE 搬运）对应回硬件本源。本文按 310/910 世代口径整理；A5 等新世代在规格上有扩展，机制框架同源。

## 1. 核心事实 (Core Fact)

### 1.1 层级关系：Davinci 架构 = AICore 架构

昇腾芯片 = AICore（Davinci 架构主体）+ AICPU + L2 Buffer/Cache + BUS + DDR/HBM。**"Davinci 架构"特指 AICore**，AICore 内部才是 Cube/Vector/Scalar/Buffer/流水线机制那一套。复杂标量运算由 AICPU 兜底。

芯片级拆分（来自内部 WIKI《芯片架构》页）：
- **DDie = David Die = 计算 Die**；**UDie = Union Die = IO Die**（DavidV100/V120 两代芯片架构图见 raw/docs 截图）
- **STARS** = System Task and Resource Scheduler，HCCL 语境称 TS（如 CPU_TS、AICPU_TS）
- STARS 调度两类资源：**计算资源（AIC、AIV、AICPU）** 与 **数据搬运资源（SDMA、PCIEDMA、UBDMA、CCU）**

### 1.2 设计动机：99% 计算量是矩阵乘

从计算量角度，99% 以上计算都是矩阵乘（卷积/全连接均归结为矩阵乘）；其余向量运算（Pooling、ReLU、BatchNorm、Softmax、RPN 等）占比小但种类多。由此形成 DSA 三计算单元分工：

| 单元 | 角色 | 关键事实 |
|---|---|---|
| **Cube** | 算力担当（矩阵乘） | 一拍完成 fp16 的 16×16 与 16×16 矩阵乘；int8 输入则一拍 16×32 × 32×16。支持累加器（C=A*B+C，可随路加 bias） |
| **Vector** | 多面手（向量运算） | 一拍完成 2×128 长度 fp16 或 2×64 个 fp32/int32 向量加/乘；支持连续/固定间隔/VA 寄存器寻址（不规则向量运算） |
| **Scalar** | 司令部（小 CPU） | 循环控制、分支判断、Cube/Vector 指令的地址与参数计算；32 个 GPR + SPR（CoreID/BlockID/VA/STATUS/CTRL 等） |

Cube 数据类型组合（310/910）：fp16×fp16→fp16/fp32、int8/uint8×int8→int32、uint8×uint8→uint32、fp16×u2→fp16 等。

### 1.3 存储层次（310/910 规格）

| Buffer | Size | 最小访问粒度 | 用途 |
|---|---|---|---|
| L1 Buffer | 1MB | 32B | 数据中转/复用；**img2col 等格式转换要求源数据在 L1** |
| L0A/L0B | 64KB | 512B/128B | 矩阵乘左/右矩阵输入 |
| L0C | 256KB | 512B/1024B | 矩阵乘结果与累加中间结果 |
| Unified Buffer (UB) | 256KB | 32B/2B | Vector 源/目的操作数，**要求 32Byte 对齐** |
| Scalar Buffer (SB) | 16KB | 2B | Scalar 堆栈（310 借 UB 一部分，910 专配 SB） |

- L2 Buffer/Cache：**同一介质两种模式**——Buffer 模式程序员可见可直接读写（地址空间与 DDR/HBM 不重合）；Cache 模式作为 DDR/HBM 缓存，程序员不可见。
- DDR（带宽低/价格低）vs HBM（高带宽/高成本）。
- Scalar Unit **不能直接访问 DDR/HBM**，需预留 UB 一部分（310）或 SB（910）作堆栈。

### 1.4 搬运与指令流水（训练调优最常打交道的部分）

- **MTE**（Memory Transfer Unit，又称 LSU）：AICore 内部 Buffer 间数据搬运 + 随路格式转换（padding、转置、img2col、解压等）。**L0C→UB 需经 Vector Unit 中转，且可随搬运完成 ReLU/格式转换等随路计算**。
- **BIU**（Bus Interface Unit）：AICore "大门"，与总线交互，L2/DDR/HBM ↔ AICore 的读写进出口。
- 指令通路：I Cache（带预取）→ Scalar PSQ（Scalar 指令处理，地址/参数配置好）→ Instr Dispatch 按**指令类型分发到独立队列**——同一队列内顺序执行，**不同队列间并行**。

| PIPE | 含义 | 数据方向 |
|---|---|---|
| PIPE_S | 标量流水线 | Scalar 执行 |
| PIPE_V | 向量流水线 | Vector 执行、Vector 写 UB、L0C↔UB |
| PIPE_M | 矩阵流水线 | Cube 执行 |
| PIPE_MTE1 | DMA 流水线 | L1 → {L0A/L0B, UB} |
| PIPE_MTE2 | DMA 流水线 | {DDR/HBM, L2} → {L1, L0A/B, UB} |
| PIPE_MTE3 | DMA 流水线 | UB → {DDR/HBM, L2, L1} |

### 1.5 同步机制：barrier / set_flag / wait_flag

- **流水线内部**：队列内顺序执行，用 `barrier` 防同一流水内数据踩踏（最常用 PIPE_V），例如计算 a+b+c 需在两条 vadd 之间插 `pipe_barrier(PIPE_V)`。
- **流水线之间**：软件用 `set_flag.PIPE_dst.PIPE_src` / `wait_flag.PIPE_dst.PIPE_src` 显式同步；**每组流水线对之间有 4 个 EVENT_ID**（Event Sync 模块管理依赖与等待）。
- System Control：接收外部 Task Scheduler 配置（PC、Para_base、BlockID 等），负责 Block 执行控制、完成后中断与状态申报。

### 1.6 架构优势与短板（310/910 世代官方口径）

优势：同等功耗面积下 Cube 极致算力高于竞品（功耗面积相近时昇腾 910 算力为 Nvidia V100 的 2.1 倍）；Cube/Vector/MTE 并行 + 丰富片上 Buffer 高效发挥算力并控功耗；硬件 img2col/格式转换等随路计算指令。
短板：对编程人员要求高（事件同步、Buffer 使用），易用性待提升；**大 Cube 处理小网络/小 channel 时效率受影响**；软件生态起步期（配套工具、Debug 手段、PMU 不够丰富）。

### 1.7 架构图图解（PPT 渲染图 OCR 提取，原始图片见 raw/docs/davinci-pptx-images/）

以下内容来自对 PPT 架构图渲染页的 OCR 识别，补充文字层未覆盖的图内细节。

**昇腾 310/910 芯片结构示意图**（[ascend310-910-chip-structure.png](raw/docs/davinci-pptx-images/ascend310-910-chip-structure.png)）：芯片内多个 AI Core（内含 Vector/Cube/Scalar/LSU/Cache-Buffer）+ AICPU + ARM CPU + Image Codec + FHD Video + L2 Buffer/Cache + System Cache/Buffer + Peripherals/IO，全部挂 BUS，外接 DDR/HBM。

**Davinci Core 总体结构图**（[davinci-core-overview.png](raw/docs/davinci-pptx-images/davinci-core-overview.png)）：L0A/L0B/L0C Buffer + Unified Buffer + Scalar Buffer + Cube + Vector Unit + Scalar Unit/AGU/Mask Gen + I Cache + Scalar PSQ + Instr Dispatch + Cube Queue / Vector Queue / MTE1/MTE2/MTE3 Queue + Event Sync + System Control，经内部 BUS 连接 L2/HBM/DDR。图中可见 FP32↔FP16 精度转换单元。这是把 1.3~1.5 各节组件拼成完整图的"全家福"。

**指令样例**（[instruction-control-queues.png](raw/docs/davinci-pptx-images/instruction-control-queues.png)）：图中贴了一段真实 Ascend C/指令汇编，展示 Scalar 指令与 Cube/Vector/MTE 指令混排形态：`load`/`mov`（Scalar 寻址配置）→ `set_flag.mte1.m` / `wait_flag`（跨流水同步）→ `mad.f16.f32`（Cube 矩阵乘累加）。直观体现"Scalar 先行配置参数 + 各流水并行 + flag 同步"的编程模型。

**卷积典型数据流**（[conv-dataflow-formula.png](raw/docs/davinci-pptx-images/conv-dataflow-formula.png) / [conv-dataflow-pingpong.png](raw/docs/davinci-pptx-images/conv-dataflow-pingpong.png)）：
- 计算公式：`Y = act(im2col(X) × W + bias)`，卷积被拆成 im2col + GEMM + 激活三段
- 完整搬运链：DDR/HBM --(3D load flow)--> L1 --LOAD--> L0A/L0B（**ping-pong 双缓冲**）→ **MMAD**（Cube）→ L0C →（Vector 中转，ping-pong）→ MOV UB → MOV OUT；权重 Weight 2D→3D flow 单独通路
- 两张图并排展示 AI Core0/AI Core1 各自独立执行同一套流程

**流水线重叠时间轴**（[pipeline-overlap-timeline.png](raw/docs/davinci-pptx-images/pipeline-overlap-timeline.png)）：以时间轴展示 Load L0A/L0B(r1) 与 Cube GEMM1 / Vector Pooling0 / Cube GEMM2 的**时间重叠**——即双缓冲让"下一块的搬运"与"当前块的计算"并行，这正是 tiling + 异步搬运（DOUBLE BUFFER/PIPELINE 重叠）调优的硬件原理图证。

**WIKI《芯片架构》页图**（[davinci-chip-arch-wiki-content.png](raw/docs/davinci-chip-arch-wiki-content.png)，裁剪自全页截图）：
- David Die（计算 Die）：AICore ×N、AICPU、管理子系统（识别出 HISS、IMU、PPU、&PMC 等部件，OCR 噪声较大仅作参考）
- Union Die（IO Die）：**NOC**（片上网络）、**PCIE**、UB 子系统、BUS 子系统、SLLC0/1/2、SIOE0/1/2、SDMA 等模块——IO Die 承担片外互连与数据搬运，与 HCCL 视角的 SDMA/PCIEDMA/UBDMA/CCU 资源分类互证
- DavidV100/V120 两代芯片架构图也在该页（图中标注经 OCR 噪声较多，细节请直接看图）

## 2. 设计背景 (Background & Rationale)

- 深度学习基础理论早熟但几十年踟蹰不前，2012 年后才爆发——硬件算力供给是关键变量之一，这解释了昇腾押注专用 AI 架构的行业背景。
- DSA 设计哲学：深度学习负载高度集中在矩阵乘（AlexNet 720M / VGG16 15.3G / Inception-v3 5G 计算量），专用 Cube 单元性价比远高于通用 GPU SM 里的 Tensor Core 外围逻辑。
- 存储设计同样服务负载特征：多层次片上 Buffer（L1/L0A/L0B/L0C/UB/SB）+ 大数据通路，本质是用软件可控的显式数据编排（而非纯硬件 Cache 自动性）换取算力供应的确定性——代价是编程模型复杂（见 1.6 短板）。
- HCCL/通信视角的芯片级事实（STARS/TS、AIC/AIV/AICPU、SDMA/PCIEDMA/UBDMA/CCU 资源分类）是理解集合通信展开模式（AICPU 模式 vs AIV 直驱）与卡间数据搬运调度的硬件底座。

## 3. 应用场景与约束 (Constraints)

训练/算子调优中可直接引用的约束：
- **UB 必须 32Byte 对齐**：tiling/切分后向量边界不齐 32B 会出问题（写自定义算子与量化 layout 时的常见坑）。
- **Scalar 不能直接访问 DDR/HBM**：控制流数据需经 UB/SB 中转。
- **img2col 要求源数据位于 L1**：Conv 特征图搬运路径规划时需先把数据落到 L1。
- **L0C→UB 必须经 Vector 中转**（可随路做 ReLU/格式转换）：Cube 结果不会自动出现在 UB，需要一条 Vector 搬运指令，编排时这条依赖不能漏。
- **流水线间同步靠软件 set_flag/wait_flag**（每对流水线 4 个 EVENT_ID）；同一流水线内靠 barrier——异步双流水/多级 overlap 的正确性根基，漏 flag 会出现读旧数据/数据踩踏。
- **大 Cube 在小网络/小 channel 场景效率受限**：小算子 tiling 填不满 Cube 是算子耗时异常偏高的常见根因之一。
- 调优目标画像：**让 MTE（搬运）与 Cube/Vector 计算充分并行**，即数据供应跟上算力（"丰富的片上存储单元+大数据通路保证 CUBE/Vector 数据供应"是设计初衷，也是 tiling/异步搬运优化的验收标准）。

## 4. 相关配置或引用 (References)

```yaml
# 来源
pptx: D:\O1培训材料\ForA5Skill\Davinci基本架构讲解.pptx   # 31 页，310/910 口径
wiki: https://wiki.huawei.com/domains/195528/wiki/415892/WIKI2026090712737976  # 《芯片架构》 DavidV100/V120、DDie/UDie、STARS
raw_dump: raw/docs/2026-11-26-davinci-core-architecture-sources.md
slide_images: raw/docs/davinci-pptx-images/   # 13 张 PPT 架构图渲染页（PowerPoint 导出 PNG）
screenshot: raw/docs/davinci-chip-arch-wiki-fullpage.png   # WIKI《芯片架构》全页截图
screenshot_cropped: raw/docs/davinci-chip-arch-wiki-content.png   # 裁剪后正文区（去左侧导航树）
# 常用同步原语
intrapis:
  - pipe_barrier(PIPE_V)      # 流水线内序
  - set_flag.PIPE_dst.PIPE_src
  - wait_flag.PIPE_dst.PIPE_src
```

## 5. 沉淀与关联

- 关联知识点: [[wiki/06_ascend_stack/architecture/a5-kernel-dev|A5 算子开发指南]]（A5 世代 Cube/Vector/MTE 实操）
- 关联知识点: [[wiki/06_ascend_stack/architecture/ascend-software-stack|昇腾软件栈总览]]（AICore 之上的 CANN/PyTorch 层级）
- 关联知识点: [[wiki/05_fact/hccl_sw_hw_principles|昇腾 HCCL 集合通信软硬件原理]]（AIC/AIV/AICPU 展开模式与本页 STARS/TS 资源口径互证）
- 关联知识点: [[wiki/06_ascend_stack/concepts/ascend-data-types|昇腾数据类型]]（本页 Cube 数据类型组合的完整谱系）
- 关联知识点: [[wiki/05_fact/ubx_950pr_hardware_specs|950PR UBX 机型硬件规格]]（A5 世代整机侧对应）
- 关联知识点: [[wiki/05_fact/ascend_hardware_generations_comparison|Fact: 昇腾硬件全代际对比（910B→950DT）]]（芯片代际全景与本页架构的对照）
