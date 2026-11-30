---
title: "Fact: 昇腾 HCCL 集合通信软硬件原理（训练 Debug 与性能调优视角）"
tags: [status/stable, category/fact, hccl, collective-communication, ascend, a2, a3, debug, performance]
last_updated: 2026-11-26
source: "华为稼先社区《昇腾集合通信HCCL基本软硬件原理》（程祥乐，2025-10-07）；https://jx.huawei.com/community/comgroup/postsDetails?postId=cdfcde41cdc54f8a9e5666ea9e3b6535"
confidence: high
status: active
open_questions: []
contradictions: []
---

# Fact: 昇腾 HCCL 集合通信软硬件原理

## 1. 核心事实 (Core Fact)

HCCL（Huawei Collective Communication Library）提供单机多卡/多机多卡间数据并行、模型并行等集合通信方案，适用于昇腾 310/A2/A3 系列。HCCL 提供 **3 种通信触发单元（CPU/AICPU/AIV）、3 个数据搬运引擎（SDMA/MTE/RDMA）、2 种传输承载网络（总线互联域/RoCE）** 构建集合通信能力：

- **SDMA**（System DMA）：device 内数据搬移加速器（主存↔主存、主存↔L2、L2↔L2），卸载 CPU 搬运，主要用于总线互联域，配合统一内存编址发挥总线大带宽。
- **RDMA**：跨节点搬移，控制面/数据面分离异步执行，适合大消息（训练）。
- **AIV+MTE**：AIV 核内发 MTE 硬件指令做细粒度内存语义搬运，低时延，适合推理等时延敏感小消息场景；占 AIV 核资源。
- 融合形态：类 IBGDA 的 **NPUDirect**（AIV+RDMA）等多引擎协同。

**HCCL 本质是严格同步架构**：每个 step 的数据发送严格同步对齐、收发两端密切协同（Wait-Notify 机制），并非 NCCL 那种生产者-消费者异步模式；每块数据发送引入大量 task，task 组装/下发/调度有基础耗时 → **消息语义传输对小消息时延不友好**。

## 2. 集合通信原语语义

集合通信是进程/线程组下所有成员都参与的全局通信操作，基础操作（发送、接收、复制、同步）组合成通信模板（原语），由集合通信算子实现。

| 原语 | 语义 | 关键约束/特征（debug 判读用） |
|---|---|---|
| Send / Recv | 点对点收发 | PP stage 间数据传递基本单元 |
| BatchSendRecv | 传入一组 Send/Recv 对 | 自动按收发 RankId 排序配对，Send/Recv 分放两个队列（不同流并发、同队列串行）；一个算子内并发收上一 stage + 发下一 stage，减少流水 Bubble |
| Broadcast | root Rank 数据广播到其他 Rank | **通信域内只能有一个 root** |
| Scatter | root Rank 数据均分散布到其他 Rank | **单 root**；数据均分 |
| Reduce | 全部 Rank 输入归约（sum/prod/max/min）后发到 root 输出 buffer | 只有 root 拿到结果 |
| AllGather | 全部 Rank 输入**按 RankId 从小到大顺序**拼接，汇聚到所有 Rank 输出 | 每 Rank 输出相同 |
| AllReduce | 全部 Rank 输入归约后发到所有 Rank 输出 | 每 Rank 输出相同；DP 梯度规约主力 |
| ReduceScatter | 归约后按 rank 编号均匀分散到各 Rank 输出 | 每 Rank 拿其他 Rank 1/ranksize 份归约结果；TP/ZeRO 常用 |
| AlltoAll | 向所有 Rank 发送**相同数据量**并接收相同数据量 | 输入连续内存切分成特定块数按序发送，接收按 RankId 顺序拼接 |
| AlltoAllV | 向所有 Rank 收发**数据量可不相等** | MoE gating 负载不均的典型流量模式；**耗时取决于数据量最大/传输最慢的卡** |
| AlltoAllVC | AlltoAllV 变体（等长变长兼容） | 与 AlltoAll/AlltoAllV 同用 Pairwise 算法规避多打一 |

## 2b. 并行策略与通信原语映射

| 并行策略 | 通信操作 | 特征 |
|---|---|---|
| DP 数据并行 | AllReduce（梯度规约） | 通信内容为相同模型参数的梯度 |
| TP 张量并行 | AllReduce / ReduceScatter / AllGather | 权重切分后汇聚子矩阵结果 |
| PP 流水并行 | Send/Recv / BatchSendRecv | stage 间点对点；引入 Bubble |
| EP 专家并行 | AlltoAll / AlltoAllV | gating 负载不均 → 数据量不等 |

## 3. 昇腾集群拓扑与亲和部署

### 3.1 A2 集群
- 机内：每 NPU 7 根总线链路 fullmesh 直连；8 卡 fullmesh 并发时每 Rank 可用全部 7 根链路带宽。
- 机间：每卡 1 根 25GB/s RDMA 网卡，单轨组网，机内/机间带宽收敛巨大。
- 部署亲和：**TP/EP（大数据量、难掩盖）放 server 内；PP/DP（小数据量、可掩盖）放 server 间**。
- 跨机并发两种思路：**Pipeline 算法**（机内 RS + 机间同号卡 AR + 机内 AG，chunk 交替机内/机间执行互相流水掩盖；有首尾 bubble）；**anypath 算法**（每次发送切 8 chunk，机内 7 链路 + RDMA 各负责一部分；需精细调控两网络平面负载）。

### 3.2 A3 超节点
- 单卡双 die 合封 + Clos 互联：每 die 7 个总线端口（组成 7 个总线交换平面）+ 1 个 RDMA 端口 + die 间 SIO 链路。
- 超节点最大 48 Node = 384 卡（768 die），多平面 Clos 无收敛互联域；报文自动散列到 7 个平面，无需像 RDMA 多 QP 那样显式 chunk 切分建链。
- 物理环可串成 → 支持 **DoubleRing 双环并行**，每 die 发送带宽 2B（A2 为 B）。
- 分层算法：AllGather/ReduceScatter = 节点内 DoubleRing RS + 节点间同号 die RS（同号 die 间无法利用 SIO）；AllGather 与 ReduceScatter 理论耗时近似一致（历史 RS 不及 AG 的根因是访存带宽瓶颈，ZeroCopy 后消除）。
- AlltoAll：分批 fullmesh 并发；同卡另一 die 走 SIO（带宽大于每 die 总线带宽），其余走总线。通信域越小 SIO 占比越大、耗时越小。
- TP/EP 等大带宽/大通信域低时延诉求流量全部署在超节点内。

### 3.3 310 系列
单卡单芯/双芯、2/4 卡 PCIe 服务器；单卡双芯需经 die0 借道 PCIe 跨卡，die0 出口 PCIe 带宽被 die0/die1 共享；推理部署推荐遵从层次化互联结构。

## 4. HCCL 软件架构与关键机制

### 4.1 调用链与双 OS
PyTorch → PTA（Adaptor）→ HCCL API → Host CPU 侧初始化/算子展开下发 → device 侧 task 由硬件调度器异步调度 → 流同步。HCCL 代码分两部分执行：Host OS 进程（CPU）与 Device OS 进程（CtrlCPU）；HCCP 组件协助 Host 操作 Device 侧 RDMA 网卡（建链/下发 WR）。硬件调度器按 RTSQ 流队列 FIFO 保序调度，流间并发。

### 4.2 通信四阶段（debug 断点定位视角）
1. **通信域初始化**：ranktable 文件 或 自协商（socket 自动收集）两种方式。
2. **建立通信连接**：socket 建链交换通信参数/内存信息；**超时未响应 → 建链超时错误**，上层业务进程退出。
3. **执行通信操作**：等待-通知机制同步设备状态、传递内存数据。
4. **通信域销毁**。

### 4.3 同步机制（2 种）
- **硬件 notify**：硬件门控寄存器，notify task 以硬件方式 check 寄存器比特位，不为 1 则持续 check 阻塞流。把轮询卸载到专门硬件。**Notify 是有限寄存器资源**：几 K Rank 规模 fullmesh 建链可能耗尽 → 需改 HD 等类二分算法或软同步。
- **内存 flag 软同步**：内存 flag 区 + aicpu/aiv 轮询；灵活可编程、任意运行态插入，缺点是占核。

### 4.4 数据传输机制（2 种语义）
**消息语义**（CPU/AICPU + SQE + SDMA/RDMA，带宽 bound 场景）：
- SDMA 发送 5 个 task：`PostACK → WaitACK → SDMA Read(同步，数据真正传输完才继续) → PostDataSignal → WaitDataSignal`。流内保序保证前序 task（如本地拷贝到 CCLBuffer）完成、对端接收内存就绪。
- RDMA 发送 7 个 task：`PostACK&WaitACK → RDMA Write → PostDataSignal&WaitDataSignal → PostDataACK&WaitDataACK`。RDMA Write 是异步的——task 返回仅意味着 WR 已敲 Doorbell 下发到网卡，不等于数据已发出/到达；利用同 QP 内 WR/报文保序，对端收到 PostDataSignal 报文即证明前序 Write 报文全部到达；再显式尾同步（PostDataACK）告知发送端接收完成。
- 一次集合通信 = 所有卡每个 step 严格同步对齐收发协同的过程。

**内存语义**（AIV+MTE，时延敏感场景）：
- MTE 指令只能由 AIV/AIC 发出（不存在 AICPU+MTE）；跨 Rank 数据需经 GM 中转（GM↔UB）；依赖总线互联域全局物理内存统一编址寻址 → **仅适用于 A2 机内 / A3 超节点内**。
- 整个集合通信任务直接 kernelLaunch 到 1 个/多个 AIV 核，核内完成算法数据读写 + 基于 flag 的软同步；省去 SQE 组装/调度开销，时延优势明显。

**消息+内存语义融合传输机制**：两种语义可融合完成同一次集合通信。核心洞察——只要能正确下发同步与数据发送命令控制对应通信引擎，无论控制逻辑由 CPU+SQE 还是 AICPU/AIV 核承载，都能图灵完备地表达任意通信语义。典型 case 是类 IBGDA 的 **NPUDirect**（AIV+RDMA）。HCCL 提供的三种基础通信能力组合模式：

| 组合模式 | 构成 | 特征 |
|---|---|---|
| 不占计算核打满带宽 | CPU/AICPU + SDMA/RDMA + 硬化 notify 同步 | 异步下发，DMA 卸载数据搬运，硬化 notify 保序同步 |
| 占 AIV 核极致低时延 | AIV + MTE + 内存 flag 软同步 | 数据&控制面全下沉核内，硬件指令细粒度内存语义搬运 |
| 多引擎协同加速 | AIV/AICPU + SDMA/RDMA + 软同步/notify 混合 | 控制面下沉核内降基础时延，多硬件协同降低计算核占用 |

**语义选择**：训练大消息以 SDMA/RDMA 为主；推理低时延用占核内存语义。当前选择权交给用户通过环境变量配置。占核方式需用户自行控核规划，避免总核数不够抢核卡死。

## 5. 集合通信算法及选择

- **Server 内**（自动选择，无需配置）：Mesh、Ring、Double-Ring、Star。
- **Server 间**（自适应选择，`HCCL_ALGO` 环境变量可指定，指定后自适应失效）：

| 算法 | 步数/时延 | 适用场景 |
|---|---|---|
| Ring | 线性、时延较高、抗拥塞 | server 少、数据量小、网络拥塞明显 |
| RHD 递归二分倍增 | 对数、时延低 | server 数为 2 的幂；非 2 幂时仅小数据量 |
| NHR 非均衡层次环 | 对数、时延低 | server 数较多 |
| NB Nonuniform Bruck | 对数、时延低 | server 数较多 |
| Pipeline | 流水线 | 大数据量 + 每机多卡（机内机间链路并发） |
| Pairwise | 线性、时延较高 | 仅 AlltoAll 系；避免多打一 |

内置高阶算法（NB/NHR/Pipeline/AIV 通信等）已全量开源：`gitee.com/ascend/cann-hccl` docs。

## 6. 训练 Debug 与性能调优要点（应用场景与约束）

### 6.1 性能不达预期的排查判据
- **PP 的 Send/Recv 耗时含 Bubble**：Profiling 中 Send/Recv 耗时 = 前序计算 + 纯通信耗时（Rank 空等时流卡停在通信算子的同步等待 task 上）。据此换算的带宽明显异常**不一定是链路问题**；确需排查光模块/交换机/链路带宽，用 **hccltest 测 AlltoAll 带宽**对照预期。
- **AlltoAllV 耗时取决于最慢/数据量最大的卡**：MoE gating 负载不均 → 各卡进入 AlltoAllV 时间不一致，不同步时间被统计进算子耗时；同时前置 MatMul 完成时间也不一致。排查方向是负载均衡（gating/expert 分布），而非通信本身。
- **A2 单机内 4 卡集合通信性能可能远差于 8 卡**（非 bug）：fullmesh 下每 Rank 仅 3 根直连链路可用且协议层不支持经剩余链路中转，数据量只降 1/4 但带宽降 4/7。量化：8 卡用 7/7 带宽收 7/8 数据，4 卡用 3/7 带宽收 3/4 数据。
- **大集群 fullmesh 建链 notify 资源耗尽**：几 K Rank 规模需改用 HD 等类二分算法或软同步。
- **ReduceScatter 慢不一定是通信问题**：可能是访存带宽瓶颈（ZeroCopy 类技术解决）。
- **HCCL 是"第一背锅侠"**：冯诺依曼架构上任何端到端组件的性能异常/Error 最终都会体现为集合通信性能异常或 HCCL Error，定位时勿默认 HCCL 是根因。
- 理论性能公式是忽略本地拷贝/静态时延的 roofline，实际软件实现不可达，只作定量参考。

### 6.2 通信报错排查判据
- 建链超时：检查 ranktable/网络连通性/对端进程存活。
- 进程间不同步（某 rank 先到通信算子）：通信算子最前段的超长 notifywait 耗时是正常现象，根因在计算侧快慢不一致。
- 占核（AIV 内存语义）通信在复杂并发/训练场景下用户须自行控核规划，否则抢核卡死。

### 6.3 调优手段
- 算法选择：`HCCL_ALGO` 指定 Server 间算法（Ring/RHD/NHR/NB/Pipeline/Pairwise）。
- 部署亲和：TP/EP 放超节点/机内，PP/DP 放机间；A3 上大 EP 部署在超节点内。
- 跨机并发：Pipeline（chunk 流水掩盖）/ anypath（链路平面负载分担）。
- 小消息低时延：AIV+MTE 内存语义（推理场景）；训练大消息保持 SDMA/RDMA。
- AIV 模式 allreduce 跨节点场景暂未优先支持（超节点内底层能力具备，工作量为由）。

## 7. Debug 工具链与实测方法

### 7.1 诊断标准顺序（每次只改一个变量，保留前后证据）
1. **确认实际执行的模式**：从日志/profiling 确认展开模式与算法，确认是否发生 fallback（请求的模式 ≠ 实际执行的模式）。
2. **比较各 rank 的 collective time**：用 `op_statistic.csv` 或等价 profiling 输出对比各 rank 通信耗时，观察 min/max/median 与 jitter；不要套用未经证据的"10% 偏差阈值"。
3. **区分开销来源**：host dispatch / AICPU 展开 / 计算核占用 / HBM 流量 / 网络流量 / 负载不均衡。
4. **检查三要素**：message size、通信域规模、算法选择是否匹配（见第 5 节算法表）。
5. **单变量调优**：每次只改一个设置，收集可比的前后 profiling。

### 7.2 定量记录清单（勿只看峰值带宽）
基础 latency 与 host/AICPU dispatch 开销、message size 与 collective 算法、协议带宽利用率、收敛比与拥塞比、拓扑与竞争流量、各 rank min/max/median time 与 jitter、与计算的 overlap 及暴露的通信时间。A5 单向网络估算基准：`18 × 56 GB/s × utilization`（单向口径，勿与双向硬件标称混比）。网络估算与内存估算接近只能形成瓶颈假设，不构成证明。

### 7.3 hccl_test 链路基线测试
- 位置：CANN 安装目录 `tools/hccl_test`（`hccl_test.py` 脚本 + mpirun 拉起，具体参数以当前版本 CANN 文档为准）。
- 支持算子：all_reduce / all_gather / reduce_scatter / broadcast / alltoall / p2p 等。
- 输出 **algbw / busbw**：均为单向归一化口径，解读方法见 [[wiki/05_fact/npu_supernode_bandwidth_methodology]]；禁止与硬件双向聚合标称值 1:1 对比。
- 用途：排除业务负载干扰，验证链路/组网/光模块/交换机带宽是否符合预期（如 PP Send/Recv 耗时含 Bubble 时，用 alltoall 测试项做纯净基线）。

### 7.4 Profiling 通信耗时拆解
- **Ascend PyTorch Profiler**（`torch_npu.profiler`）/ **msprof**：采集 HCCL 算子耗时、通信链路带宽利用率。
- 关注信号：HCCL 算子耗时中 notifywait 同步等待占比（进程不同步时超长）、`op_statistic.csv` 各 rank 通信算子统计、Stream 空闲时间（free time）。
- 判读联动第 6 节判据：Send/Recv 含 Bubble、AlltoAllV 含 straggler 等待、通信算子首段 notifywait 长 = 计算侧不同步。

### 7.5 常用 HCCL 环境变量（以已安装 HCCL/CANN 版本文档为准）

| 变量 | 作用 | 注意事项 |
|---|---|---|
| `HCCL_ALGO` | 指定 Server 间算法（Ring/RHD/NHR/NB/Pipeline/Pairwise） | 指定后自适应选择失效 |
| `HCCL_OP_EXPANSION_MODE` | 通信算子展开模式 | 通信域级 `HcclCommConfig.hcclOpExpansionMode` 优先级更高 |
| `HCCL_BUFFSIZE` | CCL 通信 buffer 大小（源码默认 200MB 量级；训练脚本常用推荐覆盖值 300MB，两者为"默认 vs 推荐"不同口径，不矛盾） | 大消息场景调大减少切分次数 |
| `HCCL_CONNECT_TIMEOUT` | 建链超时时间 | 建链超时报错排查的第一调节点 |
| `HCCL_IF_IP` / `HCCL_PORT_RANGE` | 指定建链网卡 IP / 端口范围 | 多网段/防火墙场景建链失败排查 |

### 7.6 A5/950 展开模式支持矩阵（源码核查 6e4d4944d145，2026-09）

| 模式 | 特征 | 约束 |
|---|---|---|
| `AICPU_TS` | 默认展开模式（旧名 `AI_CPU` 行为等价、将移除） | 大消息 AICPU+URMA，基础 latency 较大、不占计算核 |
| `AIV` | 核内通信，latency 小 | **仅对称拓扑推理**；不支持多通信域同时配 AIV；占用 AIV 计算核 |
| `CCU_MS` | 硬件卸载 + CcuBuffer，降调度开销与 HBM 流量 | **950PR 不支持**；仅单 server 的 Broadcast/Reduce/AllReduce/ReduceScatter/AllGather |
| `CCU_SCHED` | CCU 调度、rank 间片上直传（不用 CcuBuffer） | CCU 资源不足自动 fallback 到 AICPU；部分大规模单 server reduction 也会按 runtime 阈值 fallback |

- CCU 分配启发式：小规模 latency 敏感 TP 优先；<64 ranks EP 在 AICPU 展开成本高时候选；大规模 FSDP/CP/DP 类通信量主导的组较少受益；PP send/recv 与全局统计优先级低。
- 三类 CCU 限制勿混淆：可同时启用的 CCU 域数（资源维度）≠ 单域 rank 规模（~64 边界，随 release 变化）≠ 应用创建的 communicator 数量。

## 8. 沉淀与关联
- 关联知识点: [[wiki/05_fact/ub_protocol_base_spec_2_1]]（HCCL over UB 的协议基础）
- 关联知识点: [[wiki/05_fact/npu_supernode_bandwidth_methodology]]（带宽口径与 algbw/busbw 解读）
- 关联知识点: [[wiki/05_fact/ubx_950pr_hardware_specs]]（950PR 两级 UB 互连组网）
- 关联知识点: [[wiki/05_fact/ascend_a5_nda_nrd_architecture]]（A5 NDA 设备直驱 RDMA）
- 关联知识点: [[wiki/06_ascend_stack/concepts/hccl-coll-algorithms]]（**各算法原理/α-β 耗时模型/使用约束/算子支持矩阵**，开源仓 coll_algo_intro+constraints 全量提炼）
- 关联知识点: [[wiki/06_ascend_stack/operations/hccl-env-vars-reference]]（**环境变量全量参考**：默认值/取值范围/HCCL_ALGO 950 执行器语法与支持度矩阵，开源仓 hccl_env 31 篇提炼）
- 关联知识点: [[wiki/06_ascend_stack/operations/hccl-perf-analysis]]（**性能分析**：task 级判读三规则/快慢卡/拥塞丢包 roce_new_pkt_rty_num，开源仓 perf_analysis 提炼）
- 关联知识点: [[wiki/06_ascend_stack/troubleshooting/hccl-fault-diagnosis-ei]]（**故障诊断**：EI0001~EI0020 错误码与分阶段排查流程，开源仓 fault_diagnosis 34 篇提炼）
- 参考文档: https://www.hiascend.com/zh/developer/techArticles/20241111-1 、https://gitee.com/ascend/cann-hccl

> 2026-11-26 补充：本文第 5 节算法表为选择速查，各算法完整耗时公式、约束（AI CPU 并发图数 ≤6、910 单 Server 卡数 1/2/4/8 等）与 950 专属 Mesh 变体见 [[wiki/06_ascend_stack/concepts/hccl-coll-algorithms]]；第 7.5 节环境变量表的逐变量精确口径（默认值/生效规则）见 [[wiki/06_ascend_stack/operations/hccl-env-vars-reference]]。
