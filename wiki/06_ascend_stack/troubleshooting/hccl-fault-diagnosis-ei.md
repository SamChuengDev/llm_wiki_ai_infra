---
title: HCCL 故障诊断指南（EI 错误码 + 分阶段排查流程）
tags:
  - HCCL
  - troubleshooting
  - EI
  - fault-diagnosis
  - NPU
created: 2026-11-26
updated: 2026-11-26
last_updated: 2026-11-26
source: ["hccl 开源仓 docs/zh/user_guide/fault_diagnosis/（34 个文档全量，gitee.com/ascend/cann-hccl）"]
---

# HCCL 故障诊断指南（EI 错误码 + 分阶段排查流程）

来源：cann-hccl 开源仓 `fault_diagnosis/` 官方文档全量提炼。HCCL 报错位置：CANN 日志 **debug 目录**（部分框架场景也打在业务日志）。

## 1. 官方排查总思路（debug_thinking）

**前置认知**：
- 报错无故障码或为 `EI9999` → 少见故障/HCCL 内部问题，基于 CANN 日志与代码分析，无法解决联系技术支持。
- 无清晰首报错的大集群问题 → 梳理每个 rank 行为，按 rank 间依赖找根节点。HCCL 内置两大 DFX：**建链根节点定位**（CONNECT TIMEOUT DETECT RESULT）与**集群心跳**（HeartbeatAbnormal）。
- CANN 日志无 HCCL 组件报错 → 查其他组件；无任何报错 → 注意训练脚本异常、core dump、进程卡住。

**三步定界法**：
1. **确认 HCCL 相关**：打屏存在 `EI****`/`EJ****` 故障码按码排查；无则查 CANN 日志 HCCL 组件 ERROR。
2. **收集全量日志**：集合通信是全局协同行为，报错节点往往只是"在等某对端超时"——**必须收集集群所有节点 debug + run 日志**。
3. **确认报错阶段分流**：
   - **通信域初始化**：通信域创建接口失败 / 日志有 `topoinfo`、`ranktable` 关键字。
   - **参数面建链**：通信算子接口失败 / 日志有 `transport` 关键字。
   - **任务下发执行**：创建与下发成功但流同步失败 / 日志有 `TaskExceptionHandler`、`Task run failed`。
   - CANN 8.5.0+ 多级关键字示例：`[TaskExecStage][Timeout][HOST]Task run failed, base information is streamID:[...], taskID[...], tag[...], AlgType(level 0-1-2):[fullmesh-ring-NHR]`。

**诊断环境变量**：`HCCL_CONNECT_TIMEOUT`（建议 < EXEC_TIMEOUT）、`HCCL_EXEC_TIMEOUT`（默认 1836s）、`HCCL_ENTRY_LOG_ENABLE`（算子级入参记录，集群行为一致性问题时开）、`HCCL_DEBUG_CONFIG`（模块日志）、`HCCL_DFS_CONFIG`（高级故障探测，保持默认）。

**关键日志检索**：
- 通信域初始化/析构/算子下发（需 ENTRY_LOG）：`Entry-HcclGetRootInfo V950`、`Entry-HcclCommInitRootInfo...`、`Entry-HcclCommDestroy`、`Entry-HcclAllReduce: tag[...], count[...], dataType[...], op[sum], localRank[0], streamId[5]...`
- `Communicator Key Info`：identifier/rankSize/serverNum/superPodNum（通信域定位）；`LocalRank Key Info`：userRank/hostIp/devicePhyId/deviceIp（节点定位）；`LinkInfo`：userRank/remoteRank/localProtocol/remoteProtocol/engine/channel（链路定位）。
- 环境变量实际生效值：检索 `HCCL_ENV`（950 另有 `base_config`/`Env config`；配置异常检索 `[InitGroupStage][EnvConfig]`）。

## 2. EI 故障码总表（多级检索关键字）

| EI码 | 错误标题 | 一级/二级/三级关键字 |
|---|---|---|
| EI0001 | 环境变量配置异常 | `InitGroupStage`/`EnvConfig`/— |
| EI0002 | 通信执行超时 | `TaskExecStage`/`Timeout`/`HOST`/`AICPU`/`AIV`/`CCU` |
| EI0003 | 集合通信算子入参非法 | `TaskExecStage`/`InvalidArgument`/— |
| EI0004 | rank table 文件操作/解析错误 | `InitGroupStage`/`RanktableConfig`/— |
| EI0005 | 通信参数两端不一致 | `InitChannelStage`/`ParameterConflict`/— |
| EI0006 | 参数面建链超时 | `InitChannelStage`/`Timeout`/— |
| EI0007 | 资源错误 | `InitGroupStage` 或 `InitChannelStage`/`Resource`/— |
| EI0008 | HCCL 版本不一致 | `InitChannelStage`/`VersionConflict`/— |
| EI0009 | 传输初始化失败 | `InitGroupStage`/`RunFailed`（同日志找 `RoCE link status is down`） |
| EI0010 | P2P/机内建链失败 | `InitChannelStage`/`Timeout`/— |
| EI0011 | Device 内存不足（QP 申请） | `InitChannelStage`/`Resource`（找 `create qp failed`） |
| EI0012 | SDMA 错误 | `TaskExecStage`/`RunFailed`/`AICPU`（AIV 失败也可能上报） |
| EI0013 | RoCE ERROR CQE | `TaskExecStage`/`RunFailed`/`CQE ERROR` |
| EI0014 | rank table 配置值非法 | `InitGroupStage`/`RanktableCheck`/— |
| EI0015 | 集群信息探测/协商失败 | `InitGroupStage`/`RanktableDetect` 或 `RanktableCheck`/— |
| EI0016 | TLS 配置不一致 | `InitGroupStage`/`RanktableCheck`/—（仅 HDK 25.2.0+ root 协商场景；950 不支持） |
| EI0017 | rank table 缺配置项 | `InitGroupStage`/`RanktableConfig`/— |
| EI0018 | UB CQE 错误 | `TaskExecStage`/`RunFailed`/`AICPU` 或 `CCU` |
| EI0019 | Host 网卡端口绑定失败 | socket type[0]/[1]=参数面端口；type[2]=通信域创建 Host 端口 |
| EI0020 | NPU 网卡端口绑定失败 | 同上（950 表） |
| EI9999 | HCCL 内部错误 | 结合 CANN 日志，无法解决联系技术支持 |

无故障码时可用：`[TaskExecStage][HeartbeatAbnormal]`（心跳异常）、`[TaskExecStage][Not Supported]`（不支持）。

## 3. 通信域初始化四阶段与故障点

流程：环境变量/资源初始化 → 获取集群信息（**rank table 文件** 或 **root 节点协商**两种方式）→ 集群信息校验（IP 重复、IP Family 混用、TLS 一致性）。

root 协商机制：server（通常 rank0）`HcclGetRootInfo` 拉起监听（网卡 `HCCL_SOCKET_IFNAME`、端口 `HCCL_IF_BASE_PORT`+`HCCL_HOST_SOCKET_PORT_RANGE`）；各 rank `HcclCommInitRootInfo` 与 server 建 socket 发送 rankInfo 后等待返回；server 收齐后生成完整集群信息分发给每个 rank。两类等待均受 `HCCL_CONNECT_TIMEOUT` 控制。**Host 网卡网络连通问题或部分 rank 未正确建 socket 是最常见失败原因，首要任务是找到异常 rank。**

| 阶段 | 检索前缀 | 常见故障点 |
|---|---|---|
| ① 环境变量/资源初始化 | `InitGroupStage/EnvConfig` | 变量取值非法、网卡名不存在、IP Family 不一致（EI0001） |
| ② rank table 加载 | `InitGroupStage/RanktableConfig` | 路径/权限错误（EI0004）、字段错误如 super_device_id 空（EI0004）、缺配置项（EI0017） |
| ③ 集群信息协商 | `InitGroupStage/RanktableDetect` | 端口绑定失败（EI0019，默认端口 60000-60031）、topo 探测超时/部分 rank 未连接/收 ranktable 超时（EI0015）、内核参数 somaxconn/tcp_max_syn_backlog 过小 |
| ④ 集群信息校验 | `InitGroupStage/RanktableCheck` | device_ip 与实际网卡不一致（EI0014）、superDeviceId 重复（EI0014）、TLS 不一致（EI0016） |

**EI0015 速查**（日志含 `topoinfo_exchange_server.cc`/`topoinfo_exchange_agent.cc`）：`topo exchange server get socket timeout` = server 等 rank 连接超时；`Wait timeout for sockets recv` = client 等 ranktable 超时；`topo exchange agent get socket timeout` = client 连 server 超时。
- server 打印 `connected rankinfo` + `connectFailedAgentIdList` 反推未连接 rank → 全集群 `grep "Entry-HcclCommInit" | grep "rank[N]"` 确认该 rank 是否下发接口（无下发→业务侧；有下发→比对 server/client 时间戳差 vs HCCL_CONNECT_TIMEOUT）。
- client 连 server 失败：多机检查 `HCCL_SOCKET_IFNAME`（默认字典序可能选不通网卡）→ 端口连通性。
- **大规模集群必配**（所有机器含镜像）：`sysctl -w net.core.somaxconn=65535`、`sysctl -w net.ipv4.tcp_max_syn_backlog=65535`，取值过小导致客户端概率性提前退出。

## 4. 重点 EI 码详解

### EI0002（notify_wait 超时 / 执行超时）
**机理**：一次搬运 = 前同步（Post/Wait Ack）→ 数据传输 → 尾同步（Post/Wait DataSignal）。**超时本质 = 通信双方同步关系失配**（某 rank 未下发算子 / 各 rank 算子不一致 / 参数不一致）。
**官方排查五步**：
1. 找通信域内所有 rank 位置：`grep -rn "Entry-HcclCommInit" run/plog | grep "<通信域名>"`。
2. **判断全量/非全量超时**：某 rank 无 ERROR → 该 rank 未下发，**非 HCCL 问题**；某 rank 有非超时 ERROR → **优先分析该 rank 首报错**（首报错通常为根因，超时是连带）。
3. **检查参数一致性**：比对各 rank 报错的 tag/count/dataType/reduceType/通信域名；不一致（如 rank0 AllReduce、rank1 AllGather）→ 业务侧排查下发不一致。
4. **检查下发时间**：timeStamp 间隔 > `HCCL_EXEC_TIMEOUT` 则全部超时——业务排查或调大超时。
5. 疑难场景开 `HCCL_ENTRY_LOG_ENABLE=1`：查所有 rank 是否下发、顺序、参数、stream 是否一致。典型案例：同通信域两个 AllReduce 分别在 streamId[7] 和 streamId[2] —— 多流并发无正确同步 → notify 资源错耗 → 超时或精度异常。

### EI0005（参数一致性校验失败）
校验范围：tag、cmdType、op、count、cclbufferSize、dataType。日志直接给两端 rank 与 IP。
**cmdType 枚举**：1=BroadCast、2=AllReduce、3=Reduce、4=Send、5=Receive、6=AllGather、7=ReduceScatter、8=AlltoAllV、9=AlltoAllVC、10=AlltoAll、11=Gather、12=Scatter、13=BatchSendRecv、16=AllGatherV、17=ReduceScatterV；**op**：0=SUM、1=PROD、2=MAX、3=MIN、255=非 Reduce。
处理：① 启用 SuperKernel 后出现 → 将 HCCL 算子移出 SuperKernel 标定范围；② 业务侧排查两端下发不一致。

### EI0006（建链超时）
**级联传播**：Rank4 等 Rank3 ← Rank3 阻塞 ← Rank2 ← 根因在最早失败的 rank 对，**必须找最早失败的 rank 对**。
**根节点定位 DFX**：建链失败后自动拉起探测 server，结果打印 `CONNECT TIMEOUT DETECT RESULT`：`This node (server IP, device ID)` + `srcRank`（探测发起）+ `dstRank`（探测不通的对端 = **故障根节点**）。`This node detects no exception event` → 探测链路正常，可能是算子下发不一致。
**五排查点**：① 对端无日志 → 对端没下发算子，业务侧；② 对端有其他报错 → 分析对端首报错；③ 对端也超时但对象非本端 → 级联，递归下一跳；④ 双方互等但时间差 > HCCL_CONNECT_TIMEOUT（默认 120s）→ 业务不同步；⑤ 超时时间内互等 → 查 **TLS 一致性**（`grep "TLS SWITCH" log/run/device-*`）→ 查 **Device 网络连通**（`hccn_tool -ip -g` 查 NIC、`-vnic -g` 查 Vnic；nic 用 `hccn_tool -ping`、vnic 用 `-hccs_ping`）→ 查 **逻辑超节点配置**（不同物理超节点配进同一逻辑超节点 → HCCL 错选 VNIC 链路互等超时；特征：`logicSuperPodId` 相同但 `phySuperPodId` 不同；修复 `HCCL_LOGIC_SUPERPOD_ID`）。
判断全量/非全量：`for i in *;do cd $i;pwd;grep -rnc "connection fail" | grep -v ":0" | wc -l; cd ..;done`（非全量重点查**未上报**超时的节点）。

### EI0011（QP 内存不足）
建链阶段 QP 内存申请失败（0.25~3MB 受 QP depth 影响）。处理：调 batchSize、减 ROCE 链路数、释放内存；cclBuffer 类 OOM 用 `HCCL_BUFFSIZE` 调整。

### EI0012（SDMA 错误）
根因：**页表转换失败**（地址未分配/分配小于拷贝大小/已释放）。典型场景：① 下发通信算子后未流同步确认完成就**析构通信域**（比对 `Entry-HcclCommDestroy` 时间）；② A3 网络链路故障也报 SDMA 错；③ 传入地址实际分配内存 < count。

### EI0013（ERROR CQE）
**本质 = RoCE 报文重传超时**，必然伴随集群卡死；可用 `HcclGetCommAsyncError` 查询；`status[12]` = 重传超时。
排查：① 确认 local/remote device ip 定位节点；② `hccn_tool -i 0 -link_stat -g` 查网口闪断（link up/down count 与变更记录）；③ 比对对端进程是否先异常退出；④ `HCCL_RDMA_TIMEOUT` 与 `HCCL_RDMA_RETRY_CNT` 配置偏小则调大。

### EI0014
- `device_ip` 字段与实际网卡 IP 不一致：核对 rank table 与各 rank 实际 device ip。
- `superDeviceId` 重复（A3）：`npu-smi info -t spod-info -i <NPU ID> -c <Chip ID>` 查 SDID；修复硬件配置或 `HCCL_LOGIC_SUPERPOD_ID`。

### EI0016（TLS 不一致）
server 收齐 rank 信息后校验 TLS 一致性。查询：`hccn_tool -i <id> -tls -g`（`tls switch[0/1]`）；建议**统一开启**：`hccn_tool -i <id> -tls -s enable 1`；证书不一致则替换证书套件（`-tls -s path ...`）。

### EI0019（端口绑定失败）
- type[0]/[1] 参数面端口：Device 侧网卡默认绑 **16666**；同 device 多进程占用时配 `HCCL_NPU_SOCKET_PORT_RANGE="auto"`。
- type[2] 通信域创建 Host 端口：默认绑 **60000-60031**；被占时用 `HCCL_IF_BASE_PORT` 改起始端口，或 `HCCL_HOST_SOCKET_PORT_RANGE` 设范围。

## 5. 集群心跳机制与 process hang 判定

**原理**：基于已有通信域与邻近 rank 建立独立维测链路，提供单点故障广播扩散，**任意 rank 的 plog 都包含故障根节点信息**。

**三类异常事件（优先级从高到低）**：

| 优先级 | 异常 | status | 判定标准 | Possible Reason |
|---|---|---|---|---|
| 1 | 网络问题 | ERROR CQE | 轮询 ROCE 驱动重传超次事件，QPN 映射远端 IP | 查该节点是否发生 cqe error |
| 2 | 进程卡死 | STUCK | 每 1/3 `HCCL_EXEC_TIMEOUT` 轮询算子入/出次数 | Host process stuck / Device task stuck |
| 3 | 进程退出 | LOST | 30s 未收到远端心跳 | Process has exited / Network Disconnected |

- Cluster Exception ERROR 日志仅打**有效事件前三个**；扩散日志 `[HeartbeatAbnormal]local rank[...]: crimer rank[...] status[...] by informer rank[...]`——**crimer rank 即故障根节点**。
- 结论日志：`[TaskExecStage][HeartbeatAbnormal]Cluster Exception Location[IP/ID], Arrival Time:[...], Discoverer:[...], ExceptionType:[...], Possible Reason:...`。
- **判定注意**：① 系统卡住时间附近的 LOST/ERROR CQE 事件才是根因；STUCK 检测时间窗为 (1/3~2/3)×EXEC_TIMEOUT；② 两端互报 LOST 时结合事件形态判断；③ **超时后无任何异常事件 → 可能是集群行为一致性问题**，排查脚本/版本/数据集，必要时开 `HCCL_ENTRY_LOG_ENABLE`。

## 6. AIV 通信算子执行失败

- RUNTIME 日志特征：`fault kernel_name=aiv_all_reduce_***, fault kernel info ext=aiv_all_reduce_910b_bfloat16_t`。
- 处理：**沿用 EI0002 notify_wait 排查思路**（全量/非全量、首报错优先、参数/时间一致性、ENTRY_LOG 横比）。EI0012 也可能以 `[TaskExecStage][RunFailed][AIV]` 上报。

## 7. 与旧排查页的关系

本页取代 [[hccl-errors]] 中的通用排查步骤（保留旧页 RAS 事件案例）。口径修正：
- `HCCL_SOCKET_IFNAME` **不是**"应避免设置的变量"（官方网卡选择手段，多网段场景推荐显式配置，见 [[../operations/hccl-env-vars-reference|环境变量参考]]）。
- `HCCL_INTRA_ROCE_ENABLE` 仅 LLM-DataDist 场景生效（A3）；`HCCL_DISABLE_NHR` 未在开源仓文档中出现。

## 8. 交叉引用

- [[../../05_fact/hccl_sw_hw_principles|HCCL 软硬件原理]] — 通信四阶段、同步机制的原理侧视角
- [[../../05_fact/npu_hardware_error_sensing_chain|NPU 硬件错误感知链路]] — 驱动 RAS 分类与 EI 故障的硬件侧来源
- [[../../05_fact/llm_training_fault_tolerance_practices|训练框架容错实践]] — 上层框架对 EI 故障的感知与断点续训
- [[../operations/hccl-env-vars-reference|HCCL 环境变量参考]] — 各变量取值与 EI0001 溯源
- [[../operations/hccl-perf-analysis|HCCL 性能分析与调优方法]] — "首报错优先/快慢卡"的性能侧对应
- [[hccl-errors|HCCL 通信错误排查（RAS/RootInfoDetect 案例）]]
