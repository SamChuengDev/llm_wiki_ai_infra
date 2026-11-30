---
title: "Fact: 昇腾硬件全代际对比（910B→950DT）——芯片规格、机型组网拓扑与带宽口径"
tags: [status/stable, category/fact, topic/hardware, topic/topology, topic/bandwidth, topic/ascend]
last_updated: 2026-11-30
source: [飞书《昇腾硬件All you need to know》(wiki P8YwwIaloix1MqkpmcwcRJ6JnNd, revision 4661)，含内嵌 A2/A3 规格 sheet、A2/大禹64/大禹128 whiteboard 拓扑图与 950PR/UBX/SuperPod 拓扑图片读图; 950DT大禹硬件方案介绍-V0.2.pptx（2026-11-30 校准大禹方案）]
confidence: high
status: active
open_questions:
  - "H2allD/H21D 一节文档作者自评'可能需要 double check'，Host 侧带宽数值引用前建议复核"
  - "950PR 标卡'单NPU分配的SO网卡带宽是A2的一半'与机型对比表 A2/950PR ScaleOut 数值未完全对齐，待方案方确认"
  - "UBX Scale-Out 每NPU 200Gb/s 在文档两处口径不一（UBX小节'单向' vs 机型对比表'双向'），按 1825=2×400G 推断应为单向 200Gb/s=双向 50GB/s"
contradictions:
  - "已校准(2026-11-30)：大禹128并柜方案以 V0.2 pptx+飞书双源为准——每柜8个总线节点（并柜16）、NPU出8口、800GB/s全互联、灵衢800G AOC 128个/柜；旧proposal'每柜12节点/NPU 12口/光模块384个/柜内1.2TB/s'降为历史方案，6/12与8/16节点口径不可混用"
  - "已裁决(2026-11-30 用户确认以PPT为准)：大禹 Host DIMM 128条/柜（8 DIMM/节点）、柜间灵衢800G AOC 128个/柜；飞书192条/柜与按8×64=512柜间口推算的256个/柜不采信"
---

# Fact: 昇腾硬件全代际对比（910B→950DT）

> 来源：飞书《昇腾硬件All you need to know》全文档 + 内嵌表格/画板/拓扑图逐图解读。
> ⚠️ 含内部硬件参数与方案信息，仅供本地参考，不得外传。
> **全文带宽口径约定：Gb/s 均为单向带宽，GB/s 均为双向带宽。**

## 1. 核心事实 (Core Fact)

### 1.1 芯片代际对比

| 维度 | 910B | 910C | 950PR | 950PR-UBX | 950DT |
|---|---|---|---|---|---|
| 产品形态 | 风冷 | 384超节点 | 标卡@风冷 | MGX@液冷 | 64/128大禹超节点 |
| 微架构 | SIMD | SIMD | SIMD/SIMT | SIMD/SIMT | SIMD/SIMT |
| 数值类型 | FP32/HF32/FP16/BF16/INT8 | 同910B | +FP8/MXFP8/HiF8/MXFP4 | 同950PR | 同950PR |
| 互联带宽(芯片能力) | 392GB/s | 784GB/s | 2TB/s | 2TB/s | 2TB/s |
| 总算力 | 376T@BF16 | 752T@FP16 | ~1P@FP8 / ~2P@FP4 | 同950PR | 同950PR |
| 矩阵FP16/BF16 | 354T | 708T | 378T | 378T | 432T / 378T(双规格) |
| 向量FP16 | 22T(1:16) | 44T(1:16) | 47T(1:8) | 47T(1:8) | 54T / 47T(1:8)(双规格) |
| L2Cache | 192MB | 192MB(单die)×2 | 128MB/112MB | 128MB/112MB | 128MB |
| Cacheline | 512Byte | 512Byte | 128Byte | 128Byte | 128Byte |
| 内存容量&IO | 64GB@1.6TB/s | 128GB@3.2TB/s | 128GB@1.6TB/s[标卡主供] / 112GB@1.4TB/s | 128GB@1.6TB/s / 112GB@1.4TB/s[UBX主供] | 96GB@4TB/s |

**关键论断**：
1. **910C = 2×910B 双die合封**（算力/显存/带宽全部 ×2，卡内两 die 间 SIO 双向 540GB/s）。
2. **950PR 与 950DT 的主要区别在于显存**：PR 走大容量（112/128GB@1.4/1.6TB/s 白露内存），DT 走高带宽（96GB@4TB/s HBM）。
3. **总 FP16 算力 = 矩阵算力 + 向量算力**（口径自洽）：376=354+22（910B）、752=708+44（910C）、425=378+47（950PR/Atlas 350 标称 425T@FP16）、486=432+54（950DT，SuperPod 图 64×486T=31P 佐证）。
4. 950 矩阵算力 Cube FP16/FP8/FP4 = 1:2:4，向量算力配比从 1:16 提升到 1:8。

### 1.2 PG/AG 芯片分级（双规格根因）

因工艺和良率，同一代际芯片分档：
- **AG (All Good)**，又称 FG (Full Good)：最高等级；
- **PG (Partial Good)**：次之，通信或计算能力略逊一档。

950DT 的 432T/378T 矩阵算力、54T/47T 向量算力、950 系 128MB/112MB L2Cache 双规格均源于 PG/AG 分档。

**V0.2 校准（2026-11-30）**：`950DT大禹硬件方案介绍-V0.2.pptx` Slide 3 明确"950DT 还有另外一个规格 **425T，96GB**"——即 950DT 总 FP16 算力双规格为 **486T（AG，432+54）/ 425T（PG，378+47）**，显存均为 96GB。这直接验证了"总算力=矩阵+向量"口径。

### 1.3 带宽计算方法（链路级换算）

| 链路 | 规格 | 换算 | 单链路带宽 |
|---|---|---|---|
| A2 D2D | HCCS2.0×4 | 双向 112Gbps×4/8 | 56GB/s |
| A3 Die→L1SW (D2SW) | HCCS2.0×4 | 同上 | 56GB/s |
| A3 L1SW/CPU 间 (H2SW) | HCCS1.0×8 | 双向 60Gbps×8/8 | 60GB/s |
| 950 代际 UB Port | 112 serdes ×4 lane | 双向 4lane×112Gbps×2/8 | 112GB/s（俗称 100GB/s） |
| PCIE5.0 x16 | - | - | 双向 128GB/s |
| PCIE5.0 x8 | - | - | 双向 64GB/s |

**950 芯片互联带宽 2TB/s 的来源**：单 NPU UB Port 上限 **18 口**，18×112GB/s ≈ 2TB/s（芯片能力；实际机型只占用其中一部分端口做 Scale-Up）。

**各机型 UB Port 占用**（950 代际 18 口的不同用法）：
- UBX 机型：7 口全部 100GB/s 利用 = 300GB/s（4P FullMesh）+ 400GB/s（16卡节点内互联）；
- 950PR 标卡：4 个 UB Port 位置让给 PCIE 金手指，剩 3 口 → 300GB/s 用于互联；
- 950DT 大禹：12 口全部利用（64卡方案），128卡并柜方案为 8 口。

### 1.4 机型组网拓扑（逐型）

#### A2（G8600 风冷 16 卡，A+X 为 x86 双8P，A+K 为 ARM 单机8卡）

- 规格：16×910B2C，FP16/BF16 376T，INT8 752T，64GB@1.6TB/s，CPU 2×Intel 8582C（A+X），96G-5600MHz×32，3.84TB NVMe×8，CX7 2×200G OCP 网卡，12KW，10U。
- 拓扑（白板读图）：2 CPU → 4×PCIE SW（每 CPU 下 2 对 PCIE5.0x16 连相邻 2 个 SW）→ 16 NPU（每 SW 下挂 4 NPU）。
- **节点内 D2D 共 3 条链路类型**：①8P 内 FullMesh（HCCS）；②RoCE 直连（节点内或跨节点）；③PCIE SW（节点内）。
  - NPU0→NPU1（同 FullMesh 组）走 ①；
  - NPU0→NPU8（节点内跨组）走 ③ PCIESW（节点内必有 PCIESW 可达），也可环境变量指定走 ②；
  - NPU0→NPU10（跨节点）走 ② RoCE 直连，**若没有 ② 直接超时**；
  - RoCE 和 PCIESW 同时利用的现状不具备，需重新开发。
- D2D 双向 392GB/s = 56GB/s×7（8 卡 FullMesh 每卡 7 条 D2D 链路）。

#### A3 超节点（910C，384卡超节点，单机 8 卡 8U 液冷）

- 单机规格：8×910C，8×752T FP16，HBM 1024GB，CPU 4×鲲鹏920，64 DDR 插槽，7×交换芯片，56×400G QSFP-DD 灵衢网口，8×400G RoCE 网口，4×PCIE5.0 扩展槽，~13.5kW，~212kg，352.8×536×900mm。
- 拓扑（图片读图）：8×910C（双die合封）→ L1 SW 平面（**只有 5 个 L1 SW 用于 H2D/D2H**；CPU 经 HCCS1.0 接入，Die 经 HCCS2.0 接入）→ L2 平面 ×3 → 域间出框。
- 带宽细节：
  - 卡内双 Die 间 SIO：双向 540GB/s；机内 Die 间 392GB/s 双向（每 Die 7 条 HCCS2.0×4）；机内 NPU 间（卡维度）784GB/s 双向 = 392×2；
  - CPU 间 HCCS 直连：双向理论 60GB/s，实测 52GB/s；
  - H2allD（单 Host 到所有 Device）：**双向 300GB/CPU**（5×HCCS1.0×8=5×60GB/s），4 CPU 合计 1200GB/s（sheet 值）；1H1Die 双向 18.75GB/s，1H1NPU 双向 37.5GB/s；
  - 域间出框：8×400Gbps 单向/每 NPU（每 die 双向 200Gb/s）。

#### 950PR 标卡机型（风冷服务器，16 卡）

- 规格：2×AMD Zen5 9A75，16×Atlas 350（950PR 风冷标卡，425T@FP16），24×DDR5-6400，8×2.5寸 SAS/SATA/NVMe，DPU BF3（CPU 直出，400Gb/s 单向，支持 S5 供电），功耗 17kW，OS Debian 10（内核 5.10.135）。
- 拓扑（图片读图）：CPU0/1（XGMI 互联）→ 4×PCIE SW（**SW 间环形互联：SW1-SW2-SW3-SW4-SW1，对角（1-4、2-3）不互联，需经 CPU 链路通信**）→ 每 SW 下挂 4 NPU + 1 张 NIC（云脉网卡，400Gb/s 单向，非华为提供）。
- 关键约束：
  - 每 PCIE SW 下 4 个 NPU 间的 FullMesh 即 **UB 链路**（4 组 ×300GB/s 双向，任意 P2P 100GB/s）；
  - NPU 走 SW 上行涉及 **4:1 收敛**（4 NPU 竞争 1 条 PCIE5.0x16，跨 SW 每 NPU 双向仅 32GB/s）；
  - H2allD 双向 512GB/s（每 CPU 4×PCIE5.0x16 到 2 个 PCIESW），1H1D 双向 64GB/s；
  - **Scale-Out 每 NPU = min[网卡带宽/4, 128GB/s]**——单 NPU 分配的 SO 网卡带宽是 A2 的一半；
  - **A5 不支持 AIV 直接敲 PCIE Host RDMA 网卡的 doorbell，Dispatch&Combine 走不了 RoCE，只能走 PCIE**。
- 并行策略分析（文档结论）：TP4=UB；PP=PCIE RING（小数据）；EP4=UB、EP8/EP16=UB+PCIESW 分层通信。
- Atlas 350 标卡本体：扩高137mm×全长312mm×双宽39.04mm，112GB@1.4TB/s，PCIE5.0x16 双向 128GB/s，1×UB Port 双向 100GB/s，多设备经 UB 链路互联。

#### 950PR UBX 机型（MGX 液冷单机 16 卡，又名 950PR 液冷型）

- 规格：16×950PR 高密卡（PCIE5.0×8），2×AMD x86（Turin 9A75），24×DDR5-6400，1×PCIE5.0x16 DPU + 4×PCIE5.0x4 NVMe，功耗 ≤900W/NPU（**上线功耗已更新为 750W**），整机 ≤14kW。
- 拓扑（图片读图）：CPU0/1 → 2×PCIE Switch → 16 NPU（每 SW 8 条 x8）+ 2×**UB SW LRS**（即 UNIONS，16 口交换芯片）+ 4×1825 RNIC（UB→RoCE）。
  - **UNIONS = UB SW LRS**：16 口交换芯片，与大禹 5808 同一东西，区别是 5808 为 128 口；
  - 互联形态：4 口 CLOS（经 LRS）+ 3 口 Mesh（4P FullMesh）+ 1 口 Scale-Out；
  - 16 卡全互联 400GB/s（经 LRS，无收敛，任意 P2P 100GB/s）；4×4 卡 FullMesh 300GB/s；
  - Scale-Out：每 4 NPU（1 个 FullMesh 组）共用 1×1825，每 NPU 200Gb/s。

#### 950DT 大禹 64（单柜超节点）

- 规格：单柜 16 计算节点（每节点 1 x86 CPU+1 DPU+2 NVMe+4 NPU）+ 6 个总线节点（5808，2OU，128 口/个）；64×950DT，96GB@4TB/s，FP16 486T×64≈31P，显存合计 6.2TB；Host 16×Turin CPU、128×DDR5（8 DIMM/节点，V0.2 PPT 口径）、16×DPU、32×NVMe。
- 组网：每 NPU 出 **12 个 UB 端口**到 UB 总线平面（**每个 NPU 出 2 口到 1 个总线节点**，6×2=12）；64×12=768 口 = 6×128=768 口，**1:1 无收敛 CLOS**，全互联 1.2TB/s 双向（每口 100GB/s 双向）；可扩展支持 K 级超级互联。
- Scale-Out：400Gb/s RoCE 单向（每 4 NPU 共享 2×1825）。

#### 950DT 大禹 128（大禹并柜方案，V0.2 校准）

- 规格：每柜 16 计算节点 + **8 个总线节点（1OU）**，并柜后 32 计算节点 + 16 总线节点；128×950DT；柜间经光模块接口板 + 灵衢 800G AOC 128 个/柜互联（华为提供）。
- 组网：每 NPU 出 **8 个 UB 端口**（每个 NPU 出 1 口到 1 个总线节点，8×1=8）；每柜 8 个 5808 各 128 口，**64 口柜内 64 卡互联 + 64 口柜间互联**；128 超节点内部无收敛，全互联 **800GB/s**（约为 64 卡方案的 2/3，因每 NPU 口数 12→8）。
- **工程限制：不能用 8 个 5808 直接满足 128 NPU 互联**——5808-NPU 之间通过 CableTray 互联，直连工程上做不到。
- ✅ V0.2 校准：本方案（8 节点/NPU 8 口/AOC 128）已由 `950DT大禹硬件方案介绍-V0.2.pptx`（Slide 2/5/7）与飞书文档双源确认，为当前权威版本；旧 proposal"每柜 12 节点/NPU 12 口/光模块 384"降为历史方案。
- V0.2 整机柜补充：16 计算节点（1OU，每节点 1×Turin-9A75-64C + 8 DIMM + 2 U.2 + 1 VPC(BF3/DPU3.1) + 4×950DT + 2×1825）+ 总线节点 + 2×PowerShelf（最大 4，12×PSU N+1 5.5KW，120KW 集中供电）。详见 [[wiki/06_ascend_stack/architecture/dayu-supernode-topology|大禹超节点架构]]。

#### 950DT SuperPod（Atlas 950 SuperPod，A3 vs A5 液冷计算柜对比图）

| 维度 | A3 液冷计算柜 | A5 液冷计算柜 |
|---|---|---|
| FP16 算力 | 24P（32×752T） | 31P（64×486T，1.3×） |
| 显存 | 4096GB（32×128GB） | 6144GB（64×96GB，1.5×） |
| CPU | 4×920B（80Core） | 16 颗 96Core |
| DDR5 | 16×128 DIMM | 192 DIMM、12 通道 |
| 尺寸(宽×深×高) | 600×1200×2500mm | 600×1400×2250mm |
| 重量/功耗 | 1450kg / 54kW | 1650kg / 92kW（风液比 2:8） |

### 1.5 机型横向对比速查（D2D / Host / ScaleOut）

| 维度 | A2 (G8600) | A3 超节点(单机) | 950PR 标卡 | 950PR UBX | 950DT 大禹64 |
|---|---|---|---|---|---|
| NPU | 910B2C×8×2 | 910C×8 | 950PR×4×4 | 950PR×4×4 | 950DT×4×16 |
| 显存 | 64GB×16 | 128GB×8 | 112/128GB×16 | 112/128GB×16 | 96GB×64 |
| 显存带宽 | 1.6TB/s | 3.2TB/s(每卡) | 1.4/1.6TB/s | 1.4/1.6TB/s | 4TB/s |
| FP16 | 376T×16 | 752T×8 | 425T×16 | 425T×16 | 486T×64 |
| D2D | 8PFullMesh×2，双向 392GB/s（56×7） | 卡间784GB/s(卡维度) | 4P FullMesh 300GB/s；跨 PCIESW 每 NPU 双向 32GB/s（4:1 收敛）；跨 NIC 待确认 | 4P FullMesh 300GB/s；16 卡全互联 400GB/s | 64P 双向 1.2TB/s |
| H2allD（1H→allD 总） | 双向 512GB/s | 双向 300GB/s/每CPU（4 CPU 共 1200GB/s） | 双向 512GB/s | 双向 512GB/s（PCIESW→NPU 为 x8） | - |
| H21D（1H→1D 打满） | 双向 32GB/s | 1H1Die 18.75GB/s / 1H1NPU 37.5GB/s | 双向 64GB/s | 双向 64GB/s | - |
| ScaleOut | 每NPU双向200Gb/s | 每die双向200Gb/s / 每NPU 400Gb/s | min[网卡带宽/4,128GB/s]（A2 的一半） | 每4NPU共用1×1825，每NPU 200Gb/s | 每NPU 400Gb/s RoCE 单向 |
| Host CPU | 2×x86 | 4×ARM(鲲鹏920) | 2×x86(AMD 9A75) | 2×x86 | 16×x86 |

## 2. 设计背景 (Background & Rationale)

- **代际演进主线**：910B（单 die SIMD 风冷）→ 910C（双 die 合封，×2 规格进入 384 卡超节点）→ 950（SIMD/SIMT 混合 + UB 总线 + FP8/FP4 低精度 + 128B cacheline，以 UB Port 数量差异派生标卡/UBX/大禹多种形态）。
- **PG/AG 分档动机**：工艺良率约束下按全好/部分好分档销售，950 系的算力与 L2Cache 双规格由此而来。
- **大禹 128 方案降口的原因**：5808 与 NPU 间 CableTray 互联的工程限制使单 NPU 出口从 12 口降到 8 口，全互联带宽从 1.2TB/s 降到 800GB/s，换取柜间无收敛的 128 卡统一 UB 域。
- **950PR 标卡 AIV doorbell 限制的影响**：Dispatch&Combine 无法走 RoCE 网卡，只能走 PCIE——这是该机型上 EP/PP 分层通信路径选型的硬约束。

## 3. 应用场景与约束 (Constraints)

- 通信时间估算必须用**单向**值：大禹 64 柜内 600GB/s、UBX 节点内 16 卡 UB 域单向 200GB/s、跨机 25GB/s 单向。
- 950PR 标卡并行策略边界：TP4 留 UB 域；PP 小数据走 PCIE RING；EP8/EP16 走 UB+PCIESW 分层；跨 PCIESW 的 NPU 间通信每 NPU 仅双向 32GB/s（4:1 收敛），EP16 场景需评估该瓶颈。
- 跨节点 NPU 通信（A2 上 NPU0→NPU10）依赖 RoCE 直连链路，缺失该链路会直接超时——排查 A2 跨节点 hang 时优先查 RoCE 建链。
- 大禹 128 并柜方案与 12 总线节点方案是两套不同配置，**引用总线节点数/带宽时必须注明方案版本**。
- H2allD/H21D 数值（本页 §1.5）作者标注待复核，做 Host 侧 H2D 带宽规划前需 double check。

## 4. 相关配置或引用 (References)

```yaml
source_doc: 飞书 wiki P8YwwIaloix1MqkpmcwcRJ6JnNd（revision 4661）
sections: [芯片对比, 910B A2 A+X/A+K, 910C A3 超节点, 950PR 标卡机型, 950PR UBX机型,
          950DT 64大禹机型, 950DT 128大禹机型, 950DT SuperPod, 机型对比, Some Must-Knows]
read_via: [docs +fetch, 内嵌 sheet cells-get(A2/A3), 3个whiteboard拓扑图+6张图片浏览器读图]
bandwidth_notation: "Gb/s=单向, GB/s=双向（本文档约定）"
```

## 5. 沉淀与关联
- 关联知识点: [[wiki/05_fact/ubx_950pr_hardware_specs|Fact: 950PR UBX 机型硬件规格与组网架构]]（UBX 专页，本页 2026-11-30 读图结论已回写该页）
- 关联知识点: [[wiki/06_ascend_stack/architecture/dayu-supernode-topology|大禹超节点架构]]（旧 proposal 的 6/12 总线节点方案 BOM 视角，与本页 8 节点并柜方案存在矛盾记录）
- 关联知识点: [[wiki/06_ascend_stack/references/a5-hardware-specs|A5 硬件规格参考]]（06_ascend_stack 侧硬件规格汇总）
- 关联知识点: [[wiki/05_fact/npu_supernode_bandwidth_methodology|NPU 超节点带宽计算口径与方法论]]（单向/双向、busbw/algbw 通用口径）
- 关联知识点: [[wiki/05_fact/ascend_comm_modes_aicpu_ccu_aiv|昇腾三种通信展开模式原理总结]]（AICPU/CCU/AIV，与标卡 AIV doorbell 限制相关）
- 关联知识点: [[wiki/05_fact/davinci_core_architecture|达芬奇芯片架构知识]]
