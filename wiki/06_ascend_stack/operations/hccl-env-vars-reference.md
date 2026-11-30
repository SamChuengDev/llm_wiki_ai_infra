---
title: HCCL 环境变量参考（开源仓官方文档全量提炼）
tags:
  - HCCL
  - environment-variables
  - tuning
  - NPU
created: 2026-11-26
updated: 2026-11-26
last_updated: 2026-11-26
source: ["hccl 开源仓 docs/zh/user_guide/hccl_env/（31 个文档全量，gitee.com/ascend/cann-hccl）"]
---

# HCCL 环境变量参考

来源：cann-hccl 开源仓 `docs/zh/user_guide/hccl_env/` 官方文档全量提炼（2026-11 版本口径）。官方分为功能/性能/网络/调试/可靠性/安全六类。

## 0. 共性规则（先读）

- **通信域粒度优先**：多数变量可通过 HCCL C 接口 `HcclCommConfig` 以通信域粒度配置同名参数（`hcclAlgo`、`hcclBufferSize`、`hcclExecTimeOut`、`hcclOpExpansionMode`、`hcclDeterministic`、`hcclRetryEnable` 等），**通信域粒度配置优先于环境变量**。
- **仅单算子模式生效**：`HCCL_RDMA_QPS_PER_CONNECTION`、`HCCL_MULTI_QP_THRESHOLD`（不支持静态图模式）。
- 950 独占：`HCCL_ALG_MULTIPLE_DIMENSION_SPLIT_RATIO`、`HCCL_UB_MULTI_CHANNEL_NUM`；A3 独占：`HCCL_OP_RETRY_*`；推理系列（310p）不支持 `HCCL_ALGO` 与 `HCCL_DETERMINISTIC`。
- 官方全文检索确认：**没有任何变量标注"内部使用/不建议手动设置"**——旧页中"应避免设置 HCCL_SOCKET_IFNAME" 的说法不成立（该变量是官方网卡选择手段之一，多网段场景反而推荐显式配置）。

## 1. 功能相关（feature_related）

### HCCL_CONNECT_TIMEOUT
- 建链超时等待，整数 `[120,7200]` s，**默认 120**。
- **实际超时 = 设定值 + 20s**（额外 20s 用于通知各节点失败原因）。影响链路故障场景异常上报时间。
- 故障诊断建议：**小于 HCCL_EXEC_TIMEOUT**，以正确上报首报错、区分异常阻塞来自本端还是远端。

### HCCL_EXEC_TIMEOUT
- 设备间执行同步等待时间，**默认 1836** s。
- 按产品差异：950 CCU/AI_CPU 模式 `[0,65535]`/`[0,2147483647]`，0 = 永不超时；**AIV 模式 `[0,1091]` 默认 1091**（十毫秒级精度，实际生效 = interval×N×10⁻³ ms）；训练/推理系列 `(0,17340]`，实际生效 = 取值整除 68 再乘 68（小于 68 按 68 处理）。
- 一般保持默认；默认不满足时适当增大。

### HCCL_OP_EXPANSION_MODE（展开模式）
- **950PR&950DT**（不支持的值报错；默认 `AICPU_TS`）：
  - `AI_CPU`：将废弃，**改用 `AICPU_TS`**（功能完全一致，STARS 调度器）。
  - `AICPU_CacheDisable`：CANN 9.3.0 标记废弃（2028-03-30 后删除），改用 `HCOMM_AICPU_TASK_CACHE_ENABLE=0`。
  - `AIV`：仅推理特性；不支持多通信域并行（可按通信域配置）；reduce 仅 sum/max/min **不支持 prod**；支持控核。
  - `CCU_MS`：CcuBuffer 中转，**950PR 不支持（仅 950DT 单机）**，不支持 inplace；资源不足先回退 CCU_SCHED 再回退 AI CPU。
  - `CCU_SCHED`：rank 间片上直传；数据量超阈值自动回退 AI CPU；AlltoAllV 资源不足自动申请额外 CCU 实例（每通信域最多一份，容量不叠加）。
  - 图模式约束（AI CPU）：**单卡并发图数 ≤ 系统预留 AI CPU 上限（默认 6）**，否则核被占满通信阻塞。
  - cache 开关优先级：显式 `HCOMM_AICPU_TASK_CACHE_ENABLE` > 本变量推导结果。
- **A3**（默认 `AI_CPU`）：AIV 仅对称组网推理、仅超节点内；数据量超阈值自动回退；**任意两 rank 间最大通信数据量 ≤ 1MB 时建议 AIV**。Vector Core 核数建议：Broadcast ≥ ranksize 个；AllGather/非确定性 RS ≥ max(2, ceil(ranksize/20))；AllReduce/确定性 RS/AlltoAll 系 ≥ max(2, ceil(ranksize/20)) 且为偶数。
- **A2**（默认 `HOST`）：`HOST_TS` 为 Host 展开下发 Device TS；AIV 场景 AllReduce/RS/RSV ≥ 24 核、Broadcast/AlltoAll 系/AG/AGV ≥ 16 核；AllReduce/ReduceScatter 图模式仅单机。
- **310P**（默认 `HOST`）：AI_CPU 仅单机单通信域、仅 AllReduce、不支持静态 shape 图、不支持 profiling 采集。
- 通用：`HCCL_DETERMINISTIC=true/strict` 优先级高于 AIV 展开（可能使 AIV 不生效）。

### HCCL_BUFFSIZE
- 通信域共享数据缓存区大小，整数 ≥1 MB，**默认 200**。**发送+接收各一份，合计 2×HCCL_BUFFSIZE**；内存 HCCL 独占不可复用。
- 建议取值 **大于单次通信数据量**；LLM 建议公式：`(MicrobatchSize × SequenceLength × hiddenSize × sizeof(DataType)) / (1024×1024)` 向上取整。训练脚本常用推荐覆盖值 300MB。
- 集群通信域多时可调小省内存；数据量小但通信占比大可调大提效。

### HCCL_INTRA_ROCE_ENABLE / HCCL_INTRA_PCIE_ENABLE
- Server 内是否走 RoCE/PCIe。训练系列与 A2：PCIe 默认 1、RoCE 默认 0；组合见官方表（1+不配置→PCIe；0+1→RoCE；0+0→PCIe）。不支持同时为 1。
- A3 的 RoCE 开关**仅 LLM-DataDist 集群管理场景生效**（A200T A3 Box8 下 HCCL 也走 RoCE）。
- 950 不支持这两个变量。
- Box16 约束：Server 内 PCIe 链路时两模组需同卡数同平面（0卡+8卡、1卡+9卡…），RoCE 无此限制。

### HCCL_DETERMINISTIC
- 归约类算子（AllReduce/ReduceScatter/ReduceScatterV/Reduce）确定性/保序。`false` 默认；`true` 相同硬件输入多次执行结果相同；`strict` 保序（所有 bit 位归约顺序一致，仅 INF/NaN 模式，有性能下降，**建议推理场景**）。
- 950 所有归约类算子**强制 true**；A3 AI CPU 展开强制确定性。开启后算子变慢——**仅精度调优/结果不一致排查时开启**。

## 2. 性能相关（performance_related）

### HCCL_ALG_MULTIPLE_DIMENSION_SPLIT_RATIO
- 两维度并行算法（Server 内 Mesh + Server 间 NHR）数据切分比例，`[0,1]`，**默认 0.5**。**仅 950PR&950DT 支持**。
- AllReduce/RS 两片比例 = R : (1-R)；**AllGather 切分顺序相反**（R 对应 NHR→Mesh 路径）。MESH_1D_CLOS 拓扑跳过自适应直接 0.5。
- 调参：RS 的 Mesh→NHR 路径慢则调小 R，AllGather 相反。仅确认跨框两维度场景调优时修改。

### HCCL_RDMA_QPS_PER_CONNECTION
- rank 间 QP 个数（多 QP 并行收发），`[1,32]` **建议 [1,8]**，默认 1。**QP > 8 无性能保证且可能内存失败**。仅单算子模式。
- QP 数量优先级（950）：通信通道显式指定 > `/etc/hcomm.cfg` 的 multi_qp_count > `HCCL_RDMA_QP_PORT_CONFIG_PATH` 文件 > 本变量。

### HCCL_MULTI_QP_THRESHOLD
- 每 QP 分担数据量最小阈值 `[1,8192]` KB，**默认 512**。低于阈值自动减 QP 个数；rank 间数据量小于阈值用单 QP。仅单算子模式。
- 官方数据：每 QP 分担 > 512KB 时多 QP 相对单 QP 劣化 < 3%。

### HCCL_UB_MULTI_CHANNEL_NUM
- CLOS + UB 协议（CTP/RTP）同 eid 对间 channel 数 `[1,16]`，默认 1。**仅 950PR&950DT**；仅 AI CPU 引擎 + 集合通信算子生效；每 channel 占独立 jetty，**建议按需 2 或 4**；仅单 jetty 为带宽瓶颈时有收益。超范围报 EI0001 / HCCL_E_PARA。

## 3. 网络相关（network_related）

### HCCL_SOCKET_IFNAME
- Host 建链网卡名。四种语法：`eth`（前缀模糊）、`^eth`（排除前缀）、`=eth0`（精确）、`^=eth0`（排除精确），逗号分隔**取最先匹配**。
- 优先级：`HCCL_IF_IP` > `HCCL_SOCKET_IFNAME` > docker/lo 以外网卡（字典序升序）> docker > lo。
- **本节点与 root 节点所选网卡链路不通 → 建链失败**（EI0015/EI0006 排查第一现场）。默认字典序选网卡可能选到不通网卡，多网段场景建议显式配置。

### HCCL_IF_IP
- Host 通信 IP（仅 root 节点信息协商方式），只支持 Host 网卡、只能配一个 IP。优先级最高。

### HCCL_RDMA_SL / HCCL_RDMA_TC
- SL：service level `[0,7]`，**默认 4**，须与网卡 **PFC 优先级一致**，不一致性能劣化。
- TC：traffic class `[0,255]` 4 的整数倍，**默认 132**；对应 RoCE V2 IP 头 ToS 域，**TC÷4 = DSCP**。

## 4. 调试相关（debug_related）

### HCCL_DIAGNOSE_ENABLE
- 缓存任务详细信息供失败时打印定位，1/0 默认 0。**开启影响性能**；最多保存最新 2000 个算子信息。仅 A3/A2 支持。

### HCCL_DEBUG_CONFIG
- 子模块详细日志（`$HOME/ascend/log/run`），模块：`alg`（算法编排）/`task`（任务编排）/`resource`（资源管理）；支持 `^` 反向配置（如 `^task` 记录其余模块）。
- **不允许多余空格**（`'alg, task'` 无效）；TASK 模块在 HCCL 与 HCOMM 的 DEBUG_CONFIG 任一开启即生效；建议配合 `HCCL_ENTRY_LOG_ENABLE=1` 区分算子区间。

## 5. 可靠性相关（reliability_related，仅 A3）

### HCCL_OP_RETRY_ENABLE
- 通信算子重执行（通信域粒度）：执行报 **SDMA / RDMA CQE 错误**时重执行此算子；格式 `"L1:0,L2:0"`（L1=Server 间、L2=超节点间，默认均 0）。
- L2=1 时超节点间支持**借轨通信**（Device 网卡故障借用同 NPU 另一 Die 的备用网卡；rank table 需配 `backup_device_ip`，root 方式自动互备）。
- **六条硬性约束**（不满足则重执行失败）：① 展开模式必须 AI CPU；② rank table 场景须配 `host_ip`；③ **零拷贝（RS/AR 修改输入内存）、In-Place、图模式不支持**；④ 故障时**所有 rank 须停在同一个通信算子**；⑤ Host 侧 socket 通信正常；⑥ 故障链路已恢复，超过最大重传次数则失败。
- 建议：A3 光互联域稳定性较低建议开启；**各超节点配置须一致否则建链超时**；**开启时通信域数量建议 ≤5**（否则占满 AI CPU 引发异常）。
- 借轨须知：互为主备 Device 均需在 `ASCEND_RT_VISIBLE_DEVICES` 范围内；借轨后物理带宽减半性能下降；两端须**同时切换**；**同一 NPU 仅支持一次借轨且不支持回切**。
- `Recv unmatched ack` 报错处理：`sysctl -w net.ipv4.ip_local_reserved_ports=60000-60015` 预留默认端口；仍复现改 `HCCL_IF_BASE_PORT`。

### HCCL_OP_RETRY_PARAMS
- `"MaxCnt:3,HoldTime:5000,IntervalTime:1000"`：最大重传次数 `[1,10]` 默认 1；首重等待 `[0,60000]` ms 默认 5000；重试间隔 `[0,60000]` ms 默认 1000。

### 重执行性能影响（comm_retry_perf_impact.md）
- **关键通信域**（其性能变化带来整网端到端大幅变化的域）是否开重执行是判读核心；TP 范围在 Server 内（TP≤16）时 Server 内不开重执行不影响端到端。
- 开重执行后单域由**异步展开变同步展开**；开销 = 前后通信算子空隙 − 可被计算掩盖的部分。
- 实测：Llama3-8B（TP=16+DP=4）0.03%；GPT4_dropLess（TP=8+CP=16）0.99%；Qwen3-moe-235B（TP=8+EP=64）-0.1%；DeepSeekV3（EP=64 关键域开、计算可掩盖）0.06%；**qwen3-moe-30b（EP=64 关键域开、无法掩盖且跨超节点非亲和）3%**。

## 6. 安全相关

### HCCL_WHITELIST_FILE / HCCL_WHITELIST_DISABLE
- 白名单校验开启时指向白名单配置文件（`{"host_ip": [...], "device_ip": [...]}`，device_ip 为预留字段）；仅白名单内 IP 允许集合通信。

## 7. HCCL_ALGO 语法全集（算法支持类）

### 7.1 950PR&950DT：新执行器语法
`export HCCL_ALGO="<ExecutorType>{level0=<algoType>,level1=<algoType>};not(<ExecutorType>{level3=<algoType>})"`

- **ExecutorType（6 种）**：`Sole`（单算法，默认）/ `Sequence`（顺序串行，当前仅 2 或 3 级）/ `Parallel`（两维度并行）/ `PipeLine`（流水线）/ `Concur`（并发）/ `StrictOrdered`（严格保序）。
- **algoType（18 种）**：`Mesh`、`NHR`、`Mesh2Die`（端口跨 Die 分布的 mesh）、`MeshOneShot`、`MeshTwoShot`、`MeshConcur`（CLOS 轴绕路）、`MeshConcurrent`（Mesh/CLOS 双路径并发，AlltoAll 系）、`MeshChunk`、`MeshChunkTwoShot`、`MeshChunkConcur`、`MeshSingleChannel`、`Pairwise`（条件同算法页）、`MeshMultiLink`、`NHRMultiLink`、`MeshMultiJetty`、`NHRMultiJetty`、`NHRAicpuReduce`（覆盖 INT64/UINT64/FP64/PROD）、`RHD`（仅显式配置参与选路）。
- `not()` 可作用于 algoType 或 executor；**后写覆盖先写**；配置错误不导致失败，最差回退自适应（日志 WARNING：`parse algo config failed` / `fallback to auto selection`）。

### 7.2 A3/A2/训练系列：层级语法
`export HCCL_ALGO="level0:NA;level1:<algo>;level2:<algo>"` 或按算子 `"<op>=level0:NA;level1:<algo>"`（op：allgather/reducescatter/allreduce/broadcast/reduce/scatter/alltoall）。

- **level0（Server 内）仅支持 NA**（自动选择）。
- **level1（Server 间）**：`ring` / `H-D_R` / `NHR` / `NHR_V1`（旧版，将停用，勿用）/ `NB` / `AHC`（level1 配 AHC 时 level2 自动 AHC）/ `pipeline` / `pairwise`。
- **level2（超节点间，仅 A3、仅 AI_CPU 展开）**：`ring` / `H-D_R` / `NHR` / `NB` / `pipeline`（AG/RS 仅零拷贝场景生效，RS 无 int64）。
- 默认：非 2 幂 Server 数用 ring，其他 H-D_R；超节点数 <8 且非 2 幂用 ring。

### 7.3 各硬件速查

| 硬件 | Server 间取值 | 超节点间取值 |
|---|---|---|
| 950PR&DT | 18 种 Mesh 系/NHR 系 + 执行器语法 | 同左 |
| A3 | ring/H-D_R/NHR/NHR_V1/NB/AHC/pipeline/pairwise（支持度矩阵实列 ring/NHR/NB/AHC） | ring/H-D_R/NHR/NB/pipeline |
| A2 | ring/H-D_R/NHR/NHR_V1/NB/pipeline/pairwise | 不适用 |
| 910 训练 | ring/H-D_R/NHR/NHR_V1/NB | 不适用 |
| 310P 推理 | 不支持 | 不支持 |

- 支持度细节（算子 × 算法 × 数据类型 × 单算子/图模式）：见开源仓 `hccl_env/inter_server_algo_support.md` 与 `inter_superpod_algo_support.md`。要点：A2 pipeline AllReduce 无 int64 且仅 INF/NaN 溢出模式；A3 超节点间 pipeline 仅零拷贝生效；V 类算子（ReduceScatterV/AllGatherV）int64 支持因算法而异。

## 8. 官方推荐配置（recommended_config.md，按产品 × 场景）

| 产品 | 场景 | 推荐配置 |
|---|---|---|
| 950PR&DT | 训练 | `HCCL_CONNECT_TIMEOUT=1200`；`HCCL_OP_EXPANSION_MODE="AICPU_TS"`（默认） |
| 950PR&DT | 推理 | `HCCL_OP_EXPANSION_MODE="AIV"` |
| 950PR&DT | RL 训推一体 | `HCCL_CONNECT_TIMEOUT=1200`；全局 `AICPU_TS` + **推理通信域单独 Vector Core**（`options.hccl_config = {"hccl_op_expansion_mode": 3}`） |
| A3 | 训练 | `HCCL_CONNECT_TIMEOUT=1200`；`AI_CPU`（默认） |
| A3 | 推理混合部署 | `AIV`；`HCCL_DETERMINISTIC=false` |
| A3 | 推理 PD 分离 | `HCCL_INTRA_ROCE_ENABLE=1`（**仅 LLM-DataDist 场景**）+ `AIV` + `HCCL_DETERMINISTIC=false` |
| A2 | 全场景 | `HOST`（默认）+ `HCCL_DETERMINISTIC=false`；RL/大规模加 `HCCL_CONNECT_TIMEOUT=1200` |

## 9. 交叉引用

- [[../../05_fact/hccl_sw_hw_principles|HCCL 软硬件原理]] — 展开模式支持矩阵、调优判据
- [[../concepts/hccl-coll-algorithms|HCCL 集合通信算法详解与使用约束]] — 各算法原理与耗时模型
- [[../troubleshooting/hccl-fault-diagnosis-ei|HCCL 故障诊断（EI 错误码）]] — 变量配置错误对应的 EI0001 等
- [[a5-communication-tuning|A5 通信调优]] — 训练实践侧配置组合
