---
title: "Fact: NDR (Host DPU) 技术流程——HCCL Host DPU 通信四方交互/SQE 队列/RoCE 建链与 verbs 数据面"
tags: [status/stable, category/fact, domain/comm, hardware/a5]
last_updated: 2026-11-26
source: WIKI 集合通信知识库《NDR（Host DPU）技术流程》(https://wiki.huawei.com/domains/195528/wiki/415892/WIKI2026111213847240，卢杨 00894704，2026-11-12)；对应 HComm PR #6178、HCCL PR #3461
confidence: high
status: active
open_questions: []
contradictions: []
---

# Fact: NDR (Host DPU) 技术流程

NDR 路径下通信算法编排不在 Host HCCL 进程内展开，而是由 **AICPU 线程（Device）+ Stars RTSQ（Device 任务队列）+ HOST 线程（拉起/注册，仅一次）+ DPU 线程（Host CPU 上的 verbs 收发）** 四方协作完成；AICPU 与 DPU 线程只通过 DPUTAG 共享内存交互，用户数据不经过 DPUTAG（payload 在 ccl buffer 与 verbs 通道上搬运，DPUTAG 只承担控制面）。

## 1. 旧路径：TaskService 通道（四方交互 + DPUTAG 100MB）

### 1.1 四方分工

| 方 | 位置 | 职责 |
| --- | --- | --- |
| AICPU 线程 | Device | 执行模板 `KernelRun`：LocalCopy、EAGER/BATCH 切换、写 DPUTAG 请求、等响应、校验 msgId |
| Stars RTSQ | Device | AICPU 任务队列；`HcommThreadSynchronize` 在 A5 上轮询其 `sqHead == sqTail`（非 A5 直接返回成功） |
| HOST 线程 | Host CPU | `HcclExecOp` → `HcclAicpuKernelEntranceLaunch` → `HcclTaskRegister`：拉起 DPU 服务并注册回调（仅首算子一次） |
| DPU 线程 | Host CPU | `TaskService::TaskRun`：每 1us 轮询 npu2dpu flag → 清 flag → 拷 hostMem_ → 按 msgTag 回调 `HcclLaunchDPUKernel` → 反序列化 `DPURunInfo` → `DPUKernelRun` → verbs → 写 dpu2npu 响应 |

关键链路事实：

- 拉起链路：`HcclTaskRegister` → `DpuThreadService::EnsureDpuKernelLaunched`（幂等判据 = 线程存在且 TaskService、dputagAddr_ 非空；半拉起显式报错，首次失败 `RollbackAcquiredThread` 回滚，不留假 READY）→ `LegacyDpuThread::Init`（InitShmem 分配 DPUTAG 100MB + DPUTASKEXCEPTION 20B）→ `CreateTaskService` → `LaunchKernel` 下发 `RunDpuRpcSrvLaunch`，kernel 入口内运行 TaskRun 主循环。
- 一次任务一问一答：请求 flag 与响应 flag 分别位于 npu2dpu / dpu2npu 两个半区首字节；请求槽的 msgTag 即算子 algTag 字符串，DPU 侧按它查回调表，再按 `DPURunInfo.templateName` 分发到具体模板的 `DPUKernelRun`。
- HOST 线程拉起服务后不再参与单次任务；`HcommThreadSynchronize` 保证 LocalCopy 等前序任务完成后才写请求。
- DPU 主循环读到 `TASK_TERMINATE` 回写 `TASK_TERMINATE_RESPONSE` 后退出。

### 1.2 实例：InsTempSendDpu（Send 模板两半对照）

AICPU 半 `KernelRun`：取 thread_/sendChannel_ → LocalCopy（input → 本端 ccl buffer）→ `HcommBatchModeEnd` 转 EAGER → `HcommThreadSynchronize` 等 RTSQ 排空 → 构造并序列化 `DPURunInfo` → `HcommSendRequest` 写请求槽（flag 最后发布）→ `HcommWaitResponse` → 恢复 BATCH → 校验 `recvMsgId == sendMsgId`（不等则 `HCCL_E_INTERNAL`）。

Host 半 `DPUKernelRun`（`#ifndef AICPU_COMPILE` 保护）：反序列化 `DPURunInfo` → 按 templateName 取模板 → 遍历 `subCommRanks[0]` 找非 myRank 的 recvRank → 从 channels 查回 channel → `SendWrite(sendInfo)` 本端 ccl → 对端 ccl（verbs）→ 返回后由 TaskService 回写 dpu2npu 响应。

| 对比项 | Send：InsTempSendDpu | Recv：InsTempRecvDpu |
| --- | --- | --- |
| KernelRun 的 LocalCopy | 请求前 input → ccl | 响应后 ccl → output |
| DPUKernelRun 数据面 | `SendWrite` | `RecvWrite` |
| 响应语义 | 确认数据已发出 | 确认数据已写入本端 ccl，可搬回 output |

转 EAGER 的原因：BATCH 模式下 AICPU 任务攒批下发，`HcommBatchModeEnd` 强制刷出并转即时执行，保证 LocalCopy 先于请求完成；响应到手后 `HcommBatchModeStart` 恢复批量。

`DPURunInfo` 内容：templateName | tempAlgParams | channels | myRank | subCommRanks | execTimeout。

### 1.3 DPUTAG 内存布局（旧路径）

```text
DPUTAG 100MB（SHARE_HBM_MEMORY_SIZE）= npu2dpu 半区 50MB ｜ dpu2npu 半区 50MB
（TaskService 构造：shmemSize_ = deviceMemSize / 2；dpu2npuMem_ = npu2dpuMem_ + shmemSize_）

npu2dpu 请求区（自半区起始）：
| flag[1] | msgTag[256] | msgId[4] | timeout[4] | dataSize[8] | data[dataSize] |
  偏移0    偏移1         偏移257    偏移261     偏移265      偏移273
  data = 序列化 DPURunInfo

dpu2npu 响应区（自半区起始）：
| flag[1] | msgTag[256] | msgId[4] | ...（响应只回写前 261 字节）

DPUTASKEXCEPTION 独立区 20B：
| stopflag[1] | hcclret[2] | dstret[2] | opIndex[4] | taskId[4] | streamId[4] | reserved[3] |
```

flag 语义：npu2dpu——`TASK_OK=1`（AICPU 请求发布）、`TASK_TERMINATE=2`（请求停止，DPU 回写 3 后退出）；dpu2npu——0=空闲、1=响应就绪、`DPU2NPU_FLAG_ABORT=2`（对端异常退出，Suspend 写入以解除 AICPU 等待）。单槽一问一答，无并发 entry，靠 msgId 配对；响应不带返回码。timeout 由 TaskRunImpl 进循环前预写（0 = 不超时）；回调失败写 DPUTASKEXCEPTION 并向 npu2dpu 首字节写 TASK_TERMINATE_RESPONSE。

## 2. 新方案：AICPU 展开 + HostDDR SQE 队列（HComm PR #6178 / HCCL PR #3461）

模板算法整体编进 AICPU 镜像，`KernelRun` 按 `isDpuThreadEnabled` 直接在 AICPU 上展开；每个数据面动作变成一条 64B `DpuSqe` 写入 host DDR 的 DPUTAG 队列，由 host CPU 上的 DPU 线程按 `opKind` 翻译成 verbs / `aclrtMemcpy`。旧路径（`DPUKernelRun` + `HcclTaskRegister` 回调）保留为 fallback。

### 2.1 核心流程要点

- 提交顺序 ≠ 执行顺序：AICPU 按 ①LocalCopy（pre-copy 到 scratch）→ ②HcommThreadSynchronize → ③`ThreadNotifyRecord`（write-value 写 notify[0]=1，非 CPU 直写）→ ④提交 `THREAD_NOTIFY_WAIT` SQE → ⑤按算法提交数据面 SQE（RunNHR，release 发布 pi）→ ⑥`RECORD_TO_NPU` SQE → ⑦notify wait（等 STARS）依次提交；DPU 取到的第一条是 ④，被挡在 notify 字节上——实际 pre-copy 是主流自己的任务，不占 DPU 环。
- ② 的 `HcommThreadSynchronize` 在新路径下是冗余的（顺序由 ③ 写值任务 + ④ 闸门保证），保留是为了和旧路径共用同一前导。
- 任务分发没有 flag：DPU 只看 `pi != ci`（1us 退避取格，成功后推进 ci）。唯一被 host 轮询的字节是开工握手的 notify[0]：③ 用 write-value 写 1，④ 的执行体 `ExecuteThreadNotifyWait` 轮询到 1 后清 0，每算子一次，二者成对。
- ⑥ 是 DPU 环里的 SQE，由 host 线程执行 `halResourceConfig(DRV_ID_RECORD)` 打设备侧 notify；⑦ 是 AICPU 的 RTSQ wait，由 STARS 放行，host 不参与等待。仅失败才 PushCqe；AICPU CQ 守护 `HandleDpuCq` → MBox 上报。
- 内存位置：`DpuShmemMgr::Alloc` 在 PCIE 下是设备内存 + host 映射，UB 下是 host 内存 + 设备映射；两侧地址指向同一块内存。

### 2.2 启动（每个通信域一次）与队列布局

- 开关：`HCCL_DPU_THREAD_ENABLE=1` 时 acquire 一个 `COMM_ENGINE_AICPU + THREAD_TYPE_CPU` 线程；默认 0 仍走 TaskService 通道。双通道互斥（队列通道看到 legacy kernel 已起直接 `HCCL_E_NOT_SUPPORT`，反向亦然）。
- 每通信域只允许 1 个线程：CQ 守护按 commId 只轮询一个 CQ，多线程会有失败回执没人收，`threadNum != 1` 直接 `HCCL_E_PARA`。
- 三步拉起（`EnsureQueueModeLaunched`，持 `cpuLaunchMutex_` 与 TaskService 通道共用）：①InitQueueMode（申请 256KB DPUTAG、清 DPUNOTIFY、建 CpuTaskPipe、下发 `RunDpuRpcSrvLaunchNew` 起 AICPU 轮询 kernel）→ ②`LaunchQueueNamecard`（临时流下发 `RunDpuQueueNamecardRestore`，把 SQ/CQ 描述、notify 双地址、threadHandle 写进 device 侧 CpuDeviceThread，CQ 描述登记进 cpu_device_cq_registry）→ 名片 kernel 异步、回执锁外同步。任一步失败 `RollbackAcquiredThreads`（池里不留"实体在、kernel 没起"的假幂等条目）。
- 唯一版本门控：Drain 需 `>= 9.2.0.2`，否则退化成 Fence。退出：`RequestDestroy` 写标志 → 轮询 `IsDestroyAcked`，`WaitKernelTerminate` 不设上限。

```text
DPUTAG 256KB：
| SQ 半区 128KB | DpuSqMeta 4KB（depth/elemSize/pi/ci） + DpuSqe 1024×64B（环深1024、牺牲一格判满，可用1023） + 保留60KB |
| CQ 半区 128KB | DpuCqMeta 4KB（depth/elemSize/pi/ci/opIndex） + DpuCqe 1×64B（单槽回执） + 保留 |

DpuSqe 固定 64B：opKind(2B) + taskId(4B) + reserved[2] + 16B + 40B union payload（raws[40] 定宽，static_assert 钉尺寸与 union 偏移 24）
DpuCqe 固定 64B：hcclErrCode + taskId + streamId + reserved0 + extra[6]
DPUNOTIFY 独立区（HCOMM_NOTIFY_MAX_NUM 字节，一个 notify 一字节）：布局按 32 个 DPU 线程预留合计 8MB，
  当前实现每通信域只拉起 1 个线程，实际占用 256KB；与 DPUTAG 无偏移关系
```

### 2.3 新旧路径差异对照

| 维度 | 旧（TaskService 通道） | 新（队列通道） |
| --- | --- | --- |
| 注册方式 | `HcclTaskRegister` 注册回调，按 algTag 派发 | 不注册回调；AICPU 拿 DPU 线程句柄直接提交 SQE |
| 展开位置 | AICPU 只发请求，`DPUKernelRun` 在 host 回调内展开 | 模板算法整体编进 AICPU 镜像；`DPUKernelRun` 仅 fallback |
| 控制面载体 | DPUTAG 100MB 请求/响应各 50MB 单槽 | DPUTAG 256KB，SQ 1024×64B + CQ 1×64B |
| 任务信令 | npu2dpu flag（最后发布，host 1us 轮询） | 无任务 flag：host 只轮询 SQ 的 `pi != ci`（pi 由 device 以 release 写入）；DPUNOTIFY 仅用于每算子一次的线程握手 |
| 单条粒度 | 一次算子一个 `DPURunInfo`，host 侧跑完整算法 | 一个数据面动作一条 64B SQE |
| 完成语义 | 回写 dpu2npu 响应槽，AICPU 轮询 flag | `RECORD_TO_NPU` + runtime notify wait，由 STARS 放行 |
| 失败语义 | DPUTASKEXCEPTION 20B + TASK_TERMINATE_RESPONSE | CQ 单槽 `DpuCqe` + MBox 上报 |
| AICPU 占用 | 传输全程挂住 | 仍等完工 notify，但不再轮询 host 内存 |

边界约束：只落地 10/23 种 opKind，模板引入新原语需同步扩执行段，否则运行期返回 `HCCL_E_NOT_SUPPORT` 并让 kernel 退出；失败即退出 kernel，没有"跳过该条继续跑"的路径；CQ 单槽且满即丢，连续错误可能丢回执。

## 3. HostCpuRoceChannel 建链

建链不是一次做完：上层反复调 `GetStatus()` 推进，每次走一格（`ModifyQp` 后 fallthrough 例外），没建好返回 `HCCL_E_AGAIN`。被推进的是进度指针 `rdmaStatus_`；`channelStatus_` 只是本轮结论（READY → HCCL_SUCCESS，SOCKET_TIMEOUT → HCCL_E_ROCE_CONNECT，其余 → HCCL_E_AGAIN）。失败原地重试：每分支先 CHK_RET 成功才写下一个状态，天然可重入；到 READY 后再调走 default 幂等返回成功。

| 状态格 | 动作 | 说明 |
| --- | --- | --- |
| INIT | CheckSocketStatus | 查 socket 状态机，未建好停在 INIT |
| SOCKET_OK | ExchangeCapability | 交换 commStack 能力（定长整包），确认两端方案一致 |
| CAP_EXCHANGED | CreateQp | 每连接自建发送/接收 CompChannel、CQ、RC QP；设 QoS（TC/SL）、重传超时/次数 |
| DATA_EXCHANGE | ExchangeData | 先发 8B 长度再发变长包：Notify ID / RMA Buffer（addr/size/rkey）/ ConnDTO（QPN、PSN、GID、gidIdx、feature）；校验 Notify/Connection/QP 数量一致 |
| QP_MODIFIED→ | ModifyQp + SyncAfterModifyQp + 预投 RQE | QP 状态 INIT→RTR→RTS；fallthrough 同一次调用内完成：1 字节两端同步确认都已改完 + 每 QP 预投 16 个 RQE，再置 CONN_OK 与 READY |

关键设计事实：

- 交换数据变长两轮往返；接收侧先确认长度在合理上限内再分配内存（防对端声明超大长度撑爆本端）。
- ⑤ 两端同步的必要性：改 QP 是两端各自做的，一端提前发数据、对端 QP 还在 INIT/RTR 时包会被直接丢弃。
- ⑥ 预投 RQE 的必要性：带立即数的写必须在接收队列上有空闲缓冲才能产生完成事件；之后每消费一个立刻补投一个，维持水位。
- 多平面负载分担须在 RTS 之后单独设置分担值，顺序不能反。

## 4. 数据面：从 SQE 到 verbs

数据面只有一件事：把本端 ccl buffer 的数据写到对端 ccl buffer，并让对端知道写完了。真正发起传输的是 host CPU 上的 DPU 线程，模板侧只负责提交 SQE。一次 Send 的路径：A 的 AICPU 拷 input → A ccl buffer（已注册 MR，网卡可直接读写）→ A 的 host DPU 线程发 RDMA 写 → B 的 ccl buffer → B 的 AICPU 拷到 user output。只有中间一跳跨机。

同步不额外发报文，把通知塞进数据写：一条写可附带 32 位立即数（imm_data 放的是 3.2 交换过的通知编号）；只带立即数、不带数据的零长度写就是一条纯通知。三类 notify 协议：

| 阶段 | notify idx | 语义 |
| --- | --- | --- |
| 建链确认 | `NOTIFY_IDX_ACK` | 双向 RTS 屏障：两端都先 Record 再 Wait，确认对端 QP 已到 RTS、ccl buffer 可用，数据不会早于建链完成被丢弃 |
| 逐片搬运 | `NOTIFY_IDX_DATA_SIGNAL` | 发端每片一条 `WriteWithNotify(..., DATA)`（imm 随数据 WR 一起到达）；收端每片先 `NotifyRecord(DATA)` 发信用（"放行下一片"，非阻塞）再 `NotifyWait(DATA)` 等该片到达；发端所有片投完后统一逐片收回执 |
| 收尾 | `NOTIFY_IDX_FIN_ACK` | 发端数据投完即 `NotifyRecord(FIN)` → `Drain` + `COMM_FENCE` → `NotifyWait(FIN)`；收端收齐后 Record+Wait(FIN) → Drain+Fence。阶段三两端并发（FIN 可能早于对方 Wait 到达，先 Record 后 Wait 不丢） |

一个 channel 多个 QP：发一次通知 = 每个 QP 各发一个立即数；收一次通知 = 每个 QP 各收一个。**两边收发次数必须严格配平，多发或少发一个，后面的信号全部错位。**

verbs 五对象三调用：

| 对象 | 用途 |
| --- | --- |
| MR / lkey / rkey | ccl buffer 注册成 MR；`lkey` 本端网卡校验源、`rkey` 对端网卡校验目的；查 `FindLocalBuffer`/`FindRemoteBuffer` |
| QP | 每连接一个 RC QP，自带 SQ/RQ |
| WR / WQE | `ibv_post_send` 挂 SQ 立即返回（不代表已发出）；`ibv_post_recv` 给 RQ 补接收缓冲；`ibv_poll_cq` 取完成事件（`wc.status` 判成败、`wc.imm_data` 取门铃） |
| RQE | 不投 RQE，对端 WITH_IMM 到了也不产生 CQE |
| CQ / CQE | sendCq 看发送完成，recvCq 收 imm |

opcode 只有三种：`IBV_WR_RDMA_WRITE`（写远端）、`IBV_WR_RDMA_WRITE_WITH_IMM`（写 + imm，len=0 即纯通知）、`IBV_WR_RDMA_READ`（只在 Read 和 Flush 里用，不在 Send/Recv 路径）。`send_flags` 全部带 `IBV_SEND_SIGNALED`（不带不产生 CQE）；`ChannelFence` 之后那一条额外带 `IBV_SEND_FENCE`。

HostCpuRoceChannel 关键方法语义（DPU 线程按 opKind 经 cpu_primitives_c_adpt 转入）：

| 方法 | 作用 | 关键点 |
| --- | --- | --- |
| `NotifyRecord(idx)` | 发通知 | 每 QP 一条零长度 WRITE_WITH_IMM，imm = remoteDpuNotifyIds_[idx]，非阻塞 |
| `NotifyWait(idx, timeout)` | 等通知 | 持 cq_mutex 逐 QP 轮 recvCq，直到每个 QP 都收到 imm == localDpuNotifyIds_[idx]；每消费一个补投一个 RQE |
| `WriteWithNotify(dst, src, len, idx)` | 搬数据并通知 | 超 maxMsgSize_ 的前段切块纯 WRITE；尾段按 qpThreshold 均分到各 QP，每 QP 一条 WITH_IMM（imm 相同） |
| `ChannelDrain()` | 等本端发完 | 轮 sendCq 至 wqeNums_ 归零；只保证本端 WR 有 CQE，不代表对端已收到 |
| `ChannelFence()` | 给后续写加栅栏 | HCOMM 低于 9.2.0.2 时 Drain 退化为它；之后置 fenceFlag_，下一条 WR 带 IBV_SEND_FENCE |
| `HcommFenceOnThread`（COMM_FENCE） | 刷网卡流水 | 自环 QP 投一条 RDMA_READ（网卡支持时用 ROCE_WR_FLUSH）等其 CQE，比 Drain 更彻底 |

收尾为什么先发 FIN 再 Drain：同一个 QP 内 WR 有序，FIN 不会超过前面的数据 WR；Drain 只保证本端 WR 有 CQE，COMM_FENCE 再把网卡流水推干净，之后才把"完成"交给 notify 回执。

## 5. 相关源码入口

- op_common.cc#L1231-L1244（hccl/src/ops/op_common/op_common.cc）、op_base.cc#L4515-L4566（hcomm legacy/ascend910）
- dpu_thread_service.cc#L82-L171、legacy_dpu_thread.cc#L121-L238、dpu_kernel_entrance.cc#L30-L62、task_service.cc#L356-L424（hcomm comm_engine_res/threads/cpu_thread/legacy_dpu_thread）
- ins_temp_send_dpu.cc#L43-L176、ins_temp_recv_dpu.cc#L41-L188、kernel_launch.cc、template_utils.h#L341-L387、alg_data_trans_wrapper.cc#L880-L899（hccl/src/ops）
- host_cpu_roce_channel.cc#L257-L352 / #L724-L858、host_rdma_connection.cc#L74-L293（hcomm endpoint_pairs/channels/host）
- cpu_primitives_c_adpt.cc#L640-L686、aicpu_ts_sync_data_c_adpt.cc、dpu_types.h#L65-L77、coll_comm.cc#L1163-L1202

## 6. 沉淀与关联

- 关联知识点: [[wiki/05_fact/ascend_a5_nda_nrd_architecture|Ascend A5 NDA/NDR 设备直驱 RDMA 通信架构]]（NDR/NDA 概念级对比；本页为 HCCL Host DPU 实现级细节）
- 关联知识点: [[wiki/05_fact/ascend_comm_modes_aicpu_ccu_aiv|昇腾三种通信展开模式原理总结（AICPU/CCU/AIV）]]（AICPU 模式的任务展开位置对比）
- 关联知识点: [[wiki/05_fact/hccl_sw_hw_principles|昇腾 HCCL 集合通信软硬件原理]]（HCCL 软件栈全景与展开模式矩阵）
- 关联知识点: [[wiki/03_tuning/ascend_a5_nda_submission_tuning|Tuning: NDA 提交模式选择与通信瓶颈调优]]
