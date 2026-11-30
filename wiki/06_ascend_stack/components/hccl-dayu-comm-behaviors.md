---
title: HCCL 大禹（Dayu）机型通信行为（源码视角）
tags:
  - HCCL
  - Dayu
  - 950DT
  - mainboard
  - NDA
  - SymmetricMemory
  - CLOS
created: 2026-11-26
updated: 2026-11-26
last_updated: 2026-11-26
source: ["cann-hccl 开源仓源码调研（本地 hccl 仓，2026-11-26 快照）"]
---

# HCCL 大禹（Dayu）机型通信行为（源码视角）

> 来源：cann-hccl 开源仓源码（`src/ops/op_common/op_common.cc`、`src/ops/reduce_scatter/algorithm/executor/ins_v2_reduce_scatter_sole_executor.cc` 及配套 UT/ST）。
> 本页是**软件行为视角**，与硬件 BOM/拓扑视角的 [[architecture/dayu-supernode-topology|大禹超节点架构]] 互补；软件行为本身源自开源仓，无分发限制。
> 代码以 `dayu` / `Dayu` 标识大禹机型，识别依据是 mainboard id **0x48**。

## 一、机型识别：mainboard id

```cpp
// 支持 NDA 的机型 mainboard id，取自 ACL_DEV_ATTR_MAINBOARD_ID
constexpr s64 UBX_350L_MAINBOARD_ID = 0x44; // UBX(350L)
constexpr s64 DAYU_MAINBOARD_ID = 0x48;     // 大禹
```

（`op_common.cc:2662-2663`）

- 机型通过 `hcalrtGetDeviceInfo(devId, ACL_DEV_ATTR_MAINBOARD_ID, ...)` 查询，**大禹 = 0x48**，UBX 350L = 0x44。
- 两个查询函数均为 **fail-safe 设计**：`aclrtGetDevice` 或 `hcalrtGetDeviceInfo` 失败时打 WARNING 并按"不支持/非大禹"处理，不报错、不中断。
- `CheckNdaMainboardSupported`（`op_common.cc:2665`）：**严格相等的正向判断**——只有 0x44/0x48 落在白名单内，**未识别的机型一律不支持 NDA**（注释原文："严格相等的正向判断: 未识别的机型一律不支持NDA"）。
- `CheckDayuMainboard`（`op_common.cc:2692`）：`isDayu = (mainBoardId == DAYU_MAINBOARD_ID)`。

排查提示：NDA/对称内存未生效时，可查 plog 中 `CheckNdaMainboardSupported` / `CheckDayuMainboard` 的 INFO 日志，直接打印 `mainBoardId[0x%llx]` 实测值。

## 二、NDA 支持判定

NDA（设备直驱）路径的机型门禁即上述 `CheckNdaMainboardSupported`：

| mainboard id | 机型 | NDA |
|---|---|---|
| 0x44 | UBX 350L | 支持 |
| 0x48 | 大禹（950DT） | 支持 |
| 其他/查询失败 | — | **不支持**（fail-safe） |

NDA/NRD 架构背景见 [[wiki/05_fact/ascend_a5_nda_nrd_architecture|Ascend A5 NDA/NRD 设备直驱 RDMA 通信架构]]。

## 三、对称内存（Symmetric Memory）门禁中的大禹分支

核心入口 `RefreshSymmetricMemory`（`op_common.cc:5574`），放行条件为三分支**逻辑或**：

```cpp
bool symMemAllowed = GetHcommVersion() >= CANN_VERSION(9, 1, 0) && param.opMode == OpMode::OPBASE
                     && (symMemAllowedUBX || symMemAllowedServer || symMemAllowedDayu);
```

### 3.1 共性门禁（所有路径共享）

- **HCOMM 版本 ≥ 9.1.0** 且 **单算子模式（OPBASE）**——图模式/低版本一律不开启对称内存。
- **AIV 引擎的对称内存暂只支持 UBX**：`!isUBX && engine == AIV` 直接关闭（`op_common.cc:5583`）。
- 回退会把 `algName` 换成新算法，入口的判定已过期，故在公共层按"引擎 + 最终算法"统一重判（代码注释明确此设计）。

### 3.2 三条放行路径对比

| 路径 | 条件 | 算法约束 |
|---|---|---|
| `symMemAllowedUBX` | `level0Topo == MESH_1D_CLOS && !level0PcieMix` | 按引擎白名单重判：AICPU_TS 走 `IsUbxAicpuTsSymAlg`；AIV 走 `IsUbxAivSymAlg`（`AivAllReduceSoleMeshTwoShot`/`AivReduceScatterSoleMesh`/`AivAllGatherSoleMesh`/`AivAllToAllSoleMesh`，**ALLTOALLVC 不放行**） |
| `symMemAllowedServer` | `level0Topo == MESH_1D && AICPU_TS && !level0PcieMix` | 走通用算子级 switch |
| `symMemAllowedDayu` | `isDayu && AICPU_TS && topoLevelNums == TOPO_LEVEL_NUM_1` | **大禹专属算子白名单二次过滤**（见 3.4） |

（`op_common.cc:5581-5600`）

### 3.3 大禹分支的拓扑口径（与 UBX/Server 的关键差异）

- 大禹分支**不检查 `level0Topo` 形状**，只要求**单级拓扑（`topoLevelNums == 1`）**——即 CLOS、MESH_1D 等一级形态均可放行。
- UBX 分支强制 `MESH_1D_CLOS` + 算法白名单；大禹机型的 MESH_1D_CLOS 拓扑下，即使算法不在 UBX 白名单内，仍可经 `symMemAllowedDayu` 放行（ST 用例 `DayuAllGatherAllowedOnUbxShapeOutsideUbxWhitelist` 固化此语义）。
- 大禹分支同样不检查 `level0PcieMix`——即当前实现中大禹单级拓扑下即使含 PCIe 链路也不在此处拦截（与 UBX/Server 路径的 `!level0PcieMix` 不同），依赖公共层兜底。

### 3.4 大禹算子白名单（二次过滤）

```cpp
static bool IsDayuSymMemAllowedOp(HcclCMDType opType)  // op_common.cc:5561
{
    switch (opType) {
        case HCCL_CMD_ALLGATHER:
        case HCCL_CMD_ALLTOALL:
        case HCCL_CMD_ALLREDUCE:
        case HCCL_CMD_REDUCE_SCATTER:
            return true;
        default:
            return false;
    }
}
```

- 位置在**通用算子级 switch 之后**（`op_common.cc:5630`）：`if (symMemAllowed && symMemAllowedDayu && !IsDayuSymMemAllowedOp(...)) symMemAllowed = false;`
- 通用 switch 会放行 BROADCAST（无额外过滤），但大禹白名单**拒绝 Broadcast**（ST 用例 `DayuWhitelistAlsoRestrictsBroadcastOnServerMesh` 固化）。
- 大禹对称内存仅支持 4 算子：**AllGather / AllToAll / AllReduce / ReduceScatter**。
- 通用 switch 的其余算子级约束对大禹同样生效：AllReduce/Reduce 需 `IsReduceOpSymMemAllowed` + 确定性算法；RS/RS_V 需 `inputPtr != outputPtr`（非 inplace）；AllGather_V 仅放行 `AicpuAllGatherVSoleMesh`。

## 四、CCU_SCHED ReduceScatter NHR 的大禹优先判定

`CcuSchedReduceScatterSoleNHR`（`ins_v2_reduce_scatter_sole_executor.cc:541-555`）的算法注册属性：

```cpp
topo.topoPriorityCheck = [](const TopoInfoWithNetLayerDetails* topo) -> bool {
    bool dayu = topo->serverNum == 1 && topo->topoLevelNums == 1
                && topo->level0Topo == Level0Shape::CLOS && !topo->level0PcieMix;
    return dayu || AutoSelectorBase::CalcFrameNum(topo) > MAX_FRAME_NUM_FOR_CCU_ALGO;
};
```

- **dayu 判定**：单机（`serverNum == 1`）+ 单级拓扑 + **CLOS 形态** + 非 PCIe 混合组网。
- 满足 dayu 判定、或框数超过 `MAX_FRAME_NUM_FOR_CCU_ALGO` 时，该算法获得**优先选择权**（topoPriorityCheck）。
- 该算法注册属性：支持 `MESH_1D | CLOS` 一级拓扑、最多两级、`topoCustomCheck` 排除"单级 MESH_1D"（单级 MESH_1D 走 `symMemAllowedServer` 等常规路径）、不支持 64bit 数据类型、`op.isSupportProd = false`（当前快照下非生产支持）。
- 注意此处 dayu 是**拓扑推断**（单机单级 CLOS），不查 mainboard id——与第三节的 `CheckDayuMainboard` 硬件判定是两套独立口径。

## 五、测试证据（UT/ST 固化的语义）

| 用例 | 文件 | 固化的语义 |
|---|---|---|
| `DayuAllGatherGateTest` 系列（`UT_DAYU_MAINBOARD_ID = 0x48`） | `test/ut/common/sym_mem_gate/`（all_gather / all_to_all / reduce_scatter gate） | 大禹门禁三用例：放行条件组合与白名单拦截 |
| `LooksUpDayuBoardOnTheCurrentDevice` | `test/st/algorithm/testcase/all_reduce_multilink_refresh_testcase.cc` | `CheckDayuMainboard` 在当前设备上查询 mainboard id |
| `DayuWhitelistAlsoRestrictsBroadcastOnServerMesh` | 同上 | 大禹白名单在 Server MESH 拓扑上仍拒绝 Broadcast |
| `NonDayuServerMeshRejectsPcieAfterWindowProbe` | 同上 | 非大禹机型 Server MESH 拓扑经窗口探测后因 PCIe 被拒 |

## 六、与其他知识的关联

- 硬件视角（950DT 64/128 卡、总线节点、D2D 带宽口径）见 [[architecture/dayu-supernode-topology|大禹超节点架构]]——mainboard 0x48 对应的整机即该页的 950DT 液冷整机柜方案。
- HCCL 组件概览见 [[hccl|HCCL 昇腾集合通信库]]；算法选择与支持矩阵见 [[../concepts/hccl-coll-algorithms|HCCL 集合通信算法详解与使用约束]]。
- 对称内存/展开模式背景见 [[wiki/05_fact/ascend_comm_modes_aicpu_ccu_aiv|昇腾三种通信展开模式原理总结]]（大禹 SymMem 分支仅配 AICPU_TS 引擎）与 [[wiki/05_fact/hccl_sw_hw_principles|HCCL 软硬件原理]]。
- NDA/NRD 架构见 [[wiki/05_fact/ascend_a5_nda_nrd_architecture|Ascend A5 NDA/NRD 设备直驱 RDMA 通信架构]]。

## 七、证据边界

- mainboard id 数值（0x44/0x48）为源码常量快照；HCCL 门禁逻辑随 `CANN_VERSION_NUM` 宏演进，行号以当前本地仓为准，升级后需复核。
- 大禹分支不检查 `level0PcieMix` 是当前实现事实（代码无此条件），是否为有意设计未在仓内文档说明，引用时保留边界。
- `CcuSchedReduceScatterSoleNHR` 的 `isSupportProd = false` 为注册属性快照，生产可用性以正式发布口径为准。
- UT/ST 用例名可反查语义，但以源码实现为最终依据。
