---
title: HCCL 集合通信算法详解与使用约束
tags:
  - HCCL
  - collective-communication
  - algorithm
  - constraints
  - NPU
created: 2026-11-26
updated: 2026-11-26
last_updated: 2026-11-26
source: ["hccl 开源仓 docs/zh/user_guide/coll_algo_intro/、concepts.md、constraints.md、comm_ops_support_list/、architecture/architecture-brief.md、api_comm_impl.md（gitee.com/ascend/cann-hccl）"]
---

# HCCL 集合通信算法详解与使用约束

来源：cann-hccl 开源仓官方文档全量提炼。算法选择速查与软硬件原理见 [[../05_fact/hccl_sw_hw_principles|HCCL 软硬件原理 Fact 页]]；`HCCL_ALGO` 环境变量语法见 [[../06_ascend_stack/operations/hccl-env-vars-reference|HCCL 环境变量参考]]。

## 1. 耗时模型（α–β / Hockney）

- α = 节点间固定时延(s)；β = 每 Byte 传输耗时(s/Byte)；γ = 每 Byte 归约计算耗时(s/Byte)；n = 通信数据大小(Byte)；p = 通信域节点个数。
- 单步传输并归约 n byte：**D = α + nβ + nγ**。
- 优化思路：减少通信次数（降 α），减少实际通信数据量（降 β/γ）。

## 2. 分级（分层）通信原理

HCCL 按节点内/节点间两级或节点内/节点间/超节点间三级拓扑分级执行，使任务编排与拓扑亲和、最大化利用链路能力。**顺序设计的关键是保证 Server 间通信数据块连续性**：

| 算子 | 阶段一 | 阶段二 | 阶段三 |
|---|---|---|---|
| ReduceScatter / ReduceScatterV | Server 间 RS | Server 内 RS | / |
| AllGather / AllGatherV | Server 内 AG | Server 间 AG | / |
| **AllReduce** | Server 内 ReduceScatter | Server 间 AllReduce | Server 内 AllGather |
| Scatter | Server 间 Scatter | Server 内 Scatter | / |
| Broadcast | Server 内 Scatter | Server 间 Broadcast | Server 内 AllGather |
| Reduce | Server 内 RS | Server 间 Reduce | Server 内 Gather |
| AlltoAll 系 | Server 内 | Server 间 | / |

AllReduce 拆解不严格遵循 RS+AG 语义——大数据量通信放在带宽更高的 Server 内。Gather 与 AllGather 区别：仅将结果发到 root 输出 buffer。

## 3. 各算法详解

### 3.1 Mesh（FullMesh，Server 内基础算法）
- 全连接拓扑，任意两 NPU 直接收发；实现 AllReduce 时每 NPU 并发使用多路 HCCS 链路，双向带宽同时利用。复杂度 **O(1)**。
- 耗时：Scatter/Gather/AllGather = α + (1/p)nβ；ReduceScatter = α + (1/p)nβ + (p-1)/p·nγ；AllReduce(RS+AG) = 2α + (2/p)nβ + (p-1)/p·nγ。
- 官方结论：4K rank 场景难以组成全连接网络，"资源开销（链路、交换、同步）太大，还可能存在算力和资源开销不匹配的问题"。

### 3.2 Ring / Double-Ring
- 环形相连，AllReduce = 转一圈 ReduceScatter + 转一圈 AllGather。复杂度 **O(p-1)**，每步交换 1/p 数据。
- 耗时：RS/AG = (p-1)α + (p-1)/p·nβ（RS 另含 (p-1)/p·nγ）；AllReduce = 2(p-1)α + 2(p-1)/p·nβ + (p-1)/p·nγ。
- 适用："星型"或"胖树"拓扑；**通信步数多（线性）、时延相对较高，但通信关系简单受拥塞影响小**——适合 Server 个数少、数据量小、网络明显拥塞且 Pipeline 不适用的场景。大规模集群"环内流转太慢，不再占优势"。
- Double-Ring 仅作为 Server 内自动选择算法之一（不可配置）。

### 3.3 RHD（Recursive Halving-Doubling）
- 递归折半倍增，"相对 Mesh 资源消耗较小，相对 Ring 效率更高"。复杂度 **⌈log₂p⌉**。
- 2 次幂时耗时：RS = log(p)α + (p-1)/p·nβ + (p-1)/p·nγ；AllReduce = 2log(p)α + 2(p-1)/p·nβ + (p-1)/p·nγ。非 2 次幂需先把 2r 个 rank 合并成 r（引入额外通信量），总耗时 = (2⌊log p⌋+2)α + (2(p'-1)/p' + 2)nβ + ((p'-1)/p' + 1)nγ，p' = 2^⌊log p⌋。
- AllReduce 拆分采用 Vector Halving + Distance Doubling（分层网络下耗时更小，但无法保证归约顺序）。
- 缺点（NHR 文档指出）：每阶段通信对象变化→链路变化，大流量场景可能引起交换机流量冲突导致带宽下降。

### 3.4 NHR（Nonuniform Hierarchical Ring）
- 对 N 节点构建 N 棵生成树得最优通信关系；"重排数据片编号聚合发送，保证理论性能最优"。复杂度 **⌈log₂p⌉**（2 次幂与否均如此）。
- 耗时公式与 RHD 同构：RS = ⌈log₂p⌉α + (p-1)/p·nβ + (p-1)/p·nγ；AllReduce = 2⌈log₂p⌉α + 2(p-1)/p·nβ + (p-1)/p·nγ。
- 优点：最大通信流量集中在物理位置相近节点间，有效利用物理距离性能优势、减少流量冲突；**无论规模是否 2 的幂都能充分利用链路资源**。适合 Server 个数较多且 Pipeline 不适用场景。

### 3.5 NB（Nonuniform Bruck）
- 动态调整步长的多重环状结构，任意 rank 数下保持 ⌈log₂N⌉ 步且**不引入额外通信量增长**（解决 RHD 非 2 幂需数据合并的问题）。复杂度 **⌈log₂p⌉**，耗时公式同 NHR。

### 3.6 Star
- 适用于**有根节点**的通信（Broadcast/Reduce/Gather/Scatter），利用星型/全连接拓扑一步完成。耗时 = α + βn。

### 3.7 Pipeline（细粒度分级流水）
- 解决分级网络"层次化拆解导致某层级传输时其他层级链路空闲"的带宽浪费问题。以 AllGather 为例（Server 间 Ring + Server 内 FullMesh）：每步 Server 间传输的同时向 Server 内其他 Rank 传输上一步收到的数据块；Ring 最后一步后仅需 Server 内再补一次传输。
- 耗时（s 总数据量，p_inter 为 Server 数，p 总卡数）：RS/AG = max(s/p·β_inter + α_inter, s/p·β_intra + α_intra)·(p_inter-1) + s/p·β_intra + α_intra；AllReduce 为 2 倍。
- 适用：**并发使用 Server 内与 Server 间（或超节点内与超节点间）链路，数据量大且每机多卡**。

### 3.8 Pairwise
- Mesh 的分步执行版本：每步只从一个节点收、向一个节点发（rank i 第 k 步：从 i-k 收、向 i+k 发），**规避 AlltoAll 的多打多端口争抢**。
- 耗时：第 k 步 = α + β·maxᵢ(n_{i,i+k})；总耗时 = (p-1)α + β·Σₖ maxᵢ(n_{i,i+k})。
- 适用条件（仅 AlltoAll/AlltoAllV/AlltoAllVC，AICPU）：level0 为 MESH_1D、单机 8 卡、level0 对称、最高层单一网络实例覆盖全 rank、rankSize > 64 且为 16 倍数；V/VC 另要求 rankSize ≤ 128，超出自动回退 Mesh。

### 3.9 AHC（Asymmetric Hierarchical Concatenate）
- 应对**层次化网络 + 层间带宽收敛 + 各区域卡数非对称**（如超节点 64 卡 vs 128 卡）。三步：
  1. 基于物理拓扑分组（卡数无需一致），求各组卡数 LCM，数据切 LCM×G 片，组内并行标准 ReduceScatter；
  2. 构造"逻辑同号卡"（各 group 数据按边界切块，跨组对应的 NPU 互为逻辑同号），逻辑同号卡间 AllReduce；
  3. 各组内 AllGather。
- 组内/组间 RS、AG、AllReduce 的实现**可插拔**（NB/NHR/Ring 等，按场景自动选拼接算法）。
- 适用：仅 ReduceScatter/AllGather/AllReduce；多层次对称或非对称分布，**层次间存在带宽收敛时相对收益更好**。

### 3.10 特殊算法（不支持 HCCL_ALGO 指定）
- **分组 Full Mesh**（仅 A3 AlltoAll 系）：大规模时分组并发——超节点内并发度高时延小，超节点间并发度低（避免一打多）。
- **NHR-HCF**（仅 A3）：超节点间 Server 数不一致但 Server 内卡数一致场景默认生效；按 Server 数最大公约数切分逻辑超节点再选算法；公约数 > 1 时收益更好。

### 3.11 950 系列专属 Mesh 变体（HCCL_ALGO 新语法 algoType）
- `MeshOneShot`：一步完成时延最优，流量 (N-1)×全量，仅 AllReduce 小数据量。
- `MeshTwoShot`：AllReduce 拆 RS+AG 两步，通信量约为 OneShot 的 2/N。
- `MeshChunk` 系（Chunk 轮转与归约在 DMA 传输侧融合）/ `MeshConcur` 系（CLOS 轴绕路并发）/ `MeshMultiLink` / `NHRMultiLink` / `MeshMultiJetty` / `NHRMultiJetty`（多链路/多 jetty 按端口切片并发）/ `NHRAicpuReduce`（NHR 式减半交换 + AICPU 标量归约，覆盖 INT64/UINT64/FP64/PROD 等常规模板不支持的数据类型）。

## 4. Server 内 vs Server 间选择规则

- **Server 内**：Mesh、Ring、Double-Ring、Star，**按硬件拓扑自动选择，不支持配置**。
- **Server 间/超节点间**：自适应选择（产品形态+数据量+Server 个数）；`HCCL_ALGO` 指定后自适应失效。默认：非 2 整数次幂 Server 数用 ring，其他用 H-D_R（训练系列）；超节点数 <8 且非 2 幂用 ring，其他 H-D_R。
- 详见 [[../06_ascend_stack/operations/hccl-env-vars-reference|环境变量参考]] 第 HCCL_ALGO 节（950 执行器语法 vs level 语法、各硬件算法×算子支持度矩阵）。

## 5. 核心概念与术语（concepts.md）

- **AI Server**：8/16 卡服务器；**AI 集群**：多 Server 经交换设备互联；Server 间经**灵衢总线交换设备**连接的组网称**超节点组网**。
- **rank** 通信成员 / **通信域** rank 组合（一任务可建多域，rank 可加入多域）/ **通信算子** / **通信算法**。
- 术语：**HCCS**（高速互联）、**HCCP**（集合通信适配协议，向上屏蔽协议差异）、**QP**（SQ+RQ）、**SDMA**、**RDMA/RoCE**、**AIV**（Vector Core）、**TS**（Task Scheduler）、**CCU**（集合通信加速单元）、**HCOMM**（华为通信基础库）。

## 6. 使用约束（constraints.md 逐条）

**公共约束**：
1. 不支持昇腾虚拟化实例（vNPU 切分挂载）。
2. ACL Graph：通信域内所有 Rank 必须执行**同一次捕获生成的同一个 Graph 实例**；不支持跨捕获会话的 Graph 配对执行（即使内部算子序列相同也会异常）。
3. 单机多容器：建议所有容器配相同 IP，否则性能对比测试相对裸机出现劣化。

**Ascend 950PR&950DT（A5）**：
4. 昇腾模组配第三方 x86 服务器：OS 内核需 > 5.18，否则手工安装并启动 haveged 补熵。
5. 单卡多进程：CCU 不支持多进程——须保证不同 NPU 上**首个通信域创建归属同一组业务进程**；AICPU_TS 进程并发建议 ≤ 6；AIV 不建议多进程并发、建议串行，否则**任务死锁风险**。
6. 图模式/图捕获 + 默认 AI CPU 模式：单卡并发图数量 ≤ 系统预留 AI CPU 上限（**默认 6**），否则 AI CPU 核占满导致通信阻塞。
7. CCU 调度模式：**64P 以内通信算子（AlltoAllV 16P 内）可考虑开启 CCU 提升性能；通信域间 CCU 资源不可复用**，多通信域需评估 CCU 资源。CCU 硬件规格（调度模式）：Channel 120、Loop 68、CCU Buffer 2048KB。
8. x86 服务器 seeed 文件（如 `/etc/hccl_rootInfo.json`）在环境部署后自动生成，记录 NPU 间通信 EID 信息，缺失则建 issue。

**Atlas A3**：
9. 驱动固件 25.0.RC1+ 支持单卡多进程；AI_CPU 进程并发 ≤ 6，AIV 建议串行。
10. 建议每超节点 Server 数一致、每 Server 卡数一致，否则性能劣化。

**Atlas A2**：
11. HOST 展开单卡进程并发建议 ≤ 8，AIV 建议串行。
12. Server 集群要求参与卡数为 (1~8)×n，建议每 Server 一致。

**Atlas 训练系列（910）**：
13. 不支持单卡多进程。
14. 单 Server 参与通信卡数只能 1/2/4/8（0-3 卡与 4-7 卡各为一个组网，2/4 卡训练不支持跨组网建集群）；集群卡数为 1×n/2×n/4×n/8×n，n 为 2 的指数倍时性能最好。

**Atlas 推理系列（310P）**：
15. 不支持单卡多进程；仅单 Server 场景。
16. **通信域初始化须在任何 Device 内存申请操作之前**，否则可能 P2P 内存不足初始化失败。

**通信域使用约束（api_comm_impl.md）**：
- 多通信域下所有通信算子须**串行下发**，不允许乱序/多线程并发下发，不支持线程重入；同一 Device 同一通信域内算子下发线程需相同 Context。
- 同一通信域不支持图模式与单算子混合执行。
- 同一 NPU 上需串行创建多个通信域。
- A3 多超节点组网：rank table 中同一超节点的 AI Server 信息须配置在一起，不支持交叉配置。
- Send/Recv 需严格保序下发并配对使用；BatchSendRecv 收发个数须完全匹配、收发独立调度实现双工并发；**单次调用下两个 rank 间单向数据流仅支持传递一块内存数据**。
- 单卡多进程端口建议：rank table 配 device_port 且不同进程设不同端口；root info 方式建议 `HCCL_HOST_SOCKET_PORT_RANGE` / `HCCL_NPU_SOCKET_PORT_RANGE` 设 "auto"，否则端口冲突运行失败。

## 7. 算子支持矩阵要点（comm_ops_support_list）

### 7.1 950PR&950DT（按展开模式 × 通信范围：框内/POD内/超节点内/超节点间）
- **AICPU_TS（默认）**：全范围支持 Broadcast/AllGather/Reduce/AllReduce/ReduceScatter/AlltoAll/AlltoAllV/AlltoAllVC/Send/Recv/BatchSendRecv；Scatter 仅单算子+图捕获（Ascend IR 图模式 ×）。**AllGatherV、ReduceScatterV 超节点间 ×**。
- **AIV**：超节点间一律 ×；AllGatherV/ReduceScatterV/BatchSendRecv 全 ×；其余算子框内/POD内/超节点内 √。
- **CCU_MS**：仅 **950DT 框内**支持 Broadcast/AllGather/Reduce/AllReduce/ReduceScatter；950PR 不支持；其余算子全 ×。
- **CCU_SCHED**：框内/POD内/超节点内多数集合算子 √（Broadcast/AllGather/Reduce/AllReduce/Scatter/ReduceScatter/AlltoAll/AlltoAllV；AllGatherV 与 AlltoAllVC 仅框内，ReduceScatterV 仅框内且确定性 ×）；**Send/Recv/BatchSendRecv 全 ×，超节点间一律 ×**。
- 确定性计算（AICPU_TS）：Reduce/AllReduce/ReduceScatter/ReduceScatterV 支持。

### 7.2 Atlas A3（AI CPU / AIV × 节点内/超节点内/超节点间）
- **AI CPU**：三范围全支持全部算子（含 Send/Recv/BatchSendRecv）；单算子零拷贝支持 Broadcast/AllGather/AllGatherV/Reduce/AllReduce/ReduceScatter；**重执行全部支持**；确定性计算支持 Reduce/AllReduce/ReduceScatter/ReduceScatterV。
- **AIV**：仅节点内+超节点内（超节点间 ×）；**零拷贝 ×（内存协商引入时延）、重执行 ×（增加执行耗时）**；Broadcast 仅节点内；ReduceScatterV 确定性 ×。官方注释："AIV 模式在小数据量通信时性能较优，主要用于推理场景"。

### 7.3 其他产品
- **A2**：HOST/HOST_TS 展开；不支持单算子零拷贝与重执行。
- **910**：仅 HOST；不支持零拷贝与重执行。
- **300I Duo**：HOST；**仅节点内 √，节点间 ×**。

## 8. 软件架构要点（architecture-brief.md，与原理页互补）

- **三层分层**：HCCL 算子（L1：算子入口→算法选择→算法执行）→ HCCM 通信域管理（L2：通信域+拓扑+资源）→ HCOMM 基础通信（L3：资源管理+通信原语）。依赖自上而下单向；**控制面与数据面分离**；**HCCL 与 HCOMM 经 dlsym 动态加载解耦、独立编译独立演进**。
- **RankGraph 拓扑模型**：Node → Endpoint（通信设备，一 Endpoint 一物理端口，可为 Bonding 口）→ Edge（连接关系，对应 NCCL Link）→ Link（可建链信息，对应 NCCL Path）→ Channel（Link 实例化后的数据通道）。**netLayer** 拓扑分层（Layer0 Server 内直连、Layer1 Server 间 RoCE…）；**Fabric** 网络交换/路由组抽象；**TopoInstance** 拓扑实例（Fullmesh/1DMesh/CLOS/Ring）。
- **通信引擎四种**：AICPU_TS（Task 描述符下发，大数据高带宽不占计算核）、CPU_TS（A2 专用 Host CPU）、AIV（低时延占 Vector 核）、CCU（IO Die 集合通信协处理器，Thread 抽象为 Mission，硬化调度微码执行，URMA 搬数据；高带宽低时延少占核，但片上资源受限、支持通信域数量有限）。同一通信域默认只用一种引擎，算法选择器自动选。
- **基础通信四原语**：Endpoint / Channel（两端通信设备+协议+N 个 Notify）/ CommMem / CommEngine。网络语义原语（Write/Read/Notify，适用 RoCE、UB）vs 内存语义原语（本地拷贝式单边，适用 UB_MEM、HCCS）。
- **对外 API 分层**：L1 `hccl.h`（框架适配标准算子）；L2-comm `hccl_comm.h`（通信域创建）；L2-res `hccl_res.h`/`hccl_rank_graph.h`（拓扑查询与资源，新开放算子编程接口）；L3-prim `hcomm_primitives.h`（Write/Read/Reduce+Notify）；L3-res `hcomm_res.h`（通信库开发者）。自定义算子开发走 L2-res + L3-prim。
- **新算子目录组织**：`src/ops/<op>/` + `src/ops/op_common/{selector, algorithm/{executor,template,topo_match}, topo_info}`；引擎模板分 aicpu/aiv/ccu。MC2 自定义算子框架入口 `include/hccl_mc2.h`；`experimental/` 为社区试验性目录不编入商用版本。

## 9. 交叉引用

- [[../05_fact/hccl_sw_hw_principles|HCCL 软硬件原理（训练 Debug 与性能调优视角）]] — 通信原语语义、三种传输引擎、算法选择速查
- [[../06_ascend_stack/operations/hccl-env-vars-reference|HCCL 环境变量参考]] — HCCL_ALGO 全语法与算法×硬件支持度矩阵
- [[../06_ascend_stack/operations/hccl-perf-analysis|HCCL 性能分析与调优方法]] — 算法选择的 profiling 判读
- [[../05_fact/ascend_comm_modes_aicpu_ccu_aiv|昇腾三种通信展开模式原理（AICPU/CCU/AIV）]]
- [[../05_fact/ub_protocol_base_spec_2_1|灵衢 UB 基础规范 2.1]] — UB 协议基础
