---
title: "Fact: NPU 硬件错误（如多比特 ECC）的万卡训练软件感知链路"
tags: [status/stable, category/fact, ras, ecc, reliability, training, a5]
last_updated: 2026-11-27
source: "跨页综合（2026-11-27 query）：[[wiki/05_fact/ub_protocol_base_spec_2_1]] RAS 三级分类 + [[wiki/06_ascend_stack/troubleshooting/hccl-fault-diagnosis-ei]] EI 诊断 + [[wiki/06_ascend_stack/troubleshooting/hccl-errors]] RAS 案例 + [[wiki/06_ascend_stack/references/useful-commands]] 巡检命令"
confidence: high
status: active
open_questions: ["A5 HBM ECC UE 的 poison/延迟上报精确行为（本页按通用昇腾 RAS 机制描述，A5 专属细节待源码核实）"]
contradictions: []
---

# Fact: NPU 硬件错误（如多比特 ECC）的万卡训练软件感知链路

## 1. 核心事实 (Core Fact)

多比特 ECC（UE，不可纠正错误）**不是被某一层软件直接"看到"的，而是沿"硬件中断 → 驱动 RAS → CANN Runtime/HCCL 报错 → 训练框架异常/分布式超时联动 → 集群管理面告警"这条链路逐级暴露的**。万卡场景下感知是双路的：

- **事中路径（训练任务感知）**：故障卡任务执行失败/流同步报错 → 该 rank 进程异常退出 → 其余 rank 在下一个集合通信点等待直至 EI0002 超时 → 全集群训练中断。单卡故障在分钟级（受 `HCCL_EXEC_TIMEOUT` 控制，实际超时 = 设定值 + 20s）放大为全集群可见。
- **事前/事后路径（管理面感知）**：巡检 `dmesg` RAS 事件 + `npu-smi` 健康状态查询 → 告警 → 隔离坏卡/节点 → 从 checkpoint 断点续训。

各层职责：
1. **硬件层**：单比特 ECC（CE）由硬件自动纠正、仅累加计数；多比特（UE）不可纠正 → 产生 RAS 中断。UB 链路层 CRC30/CRC62 + GoBackN 把误码消灭在单跳内，能到软件层面的都是重传/校验兜不住的错误。
2. **驱动层**：RAS 模块捕获中断、解析错误寄存器，记录 RAS 事件到内核日志（`dmesg | grep 'ras event'`），设备健康状态翻转（OK → Warning/Critical）。RAS 按影响范围三级分类（A 类单事务 CQE Status 上报 / B 类 Entity/TPChannel/Jetty 异步事件 / C 类设备端口级 UBFM 处理，细分 CE 与 NFUE/FUE）。
3. **Runtime/HCCL 层**：同步路径 `TaskExceptionHandler`/`Task run failed`；异步路径在同步点暴露且错误"粘性"（发生后后续 NPU 任务全部失败）；HCCL 看门狗（`HCCL_EXEC_TIMEOUT`）+ 集群心跳（`HeartbeatAbnormal`）+ 根节点定位 DFX（`CONNECT TIMEOUT DETECT RESULT`）+ `HcclGetCommAsyncError`。
4. **训练框架层**：torch_npu/MindSpore 把 ACL 错误转 RuntimeError；关键认知：**报错节点往往只是"在等某对端超时"，根因在最早失败的 rank**——须收集全集群日志找首报错。
5. **集群管理面**：常驻巡检（dmesg RAS / npu-smi 健康状态 / `watch -n 60`）、CE 频度趋势预警（亚健康）、UE 隔离 + checkpoint 恢复。

### 1.1 多比特 ECC（UE）对训练的影响分类（2026-11-27 补充）

影响取决于**出错位置 + 是否被上报**：

- **类型一：被上报且遏制（主流）→ 崩溃式**：访存命中 UE → RAS 中断 → 粘性错误 → rank 退出 → 集合通信等待 → watchdog 超时（EI0002）→ 全集群中断；损失 = 距最近 ckpt 进度 + 恢复开销。单次一过性，但出错卡须隔离换卡（否则反复触发）。新硬件普遍有**内存页退役（page retire）**机制：偶发 UE 退役物理页继续跑，频繁 UE 才隔离整卡。
- **类型二：静默数据损坏 SDC（最阴险）→ 模型悄悄坏**：出错位置不在 ECC 覆盖范围（部分寄存器/SRAM/TLB），不中断不报错但数值错误 → NaN/梯度爆炸/loss spike（类 [[wiki/02_precision/moe_shared_expert_overlap_grad]]、[[wiki/02_precision/dsa_uniform_exponential_diff]] 的"底层坏了、上层以精度异常暴露"模式）；**最坏：污染的权重/优化器状态被周期性写进 checkpoint，恢复加载的仍是坏状态**，静默劣化不可回退。防御：周期性算检任务、loss/grad-norm 在线异常检测、checkpoint 一致性校验（MindIO TFT OS Shard 校验即此类）、`TORCH_NCCL_NAN_CHECK` 思路。
- **类型三：时机放大**：① UE 发生在 ckpt 保存中 → 坏 ckpt，恢复必须校验完整性（多数容错系统含 MindIO TFT 不支持"保存中再故障"的级联场景）；② UE 在 last-gasp 窗口 → 抢救失败扩大损失到上一周期 ckpt；③ UE 在通信数据面 → 坏值被 AllReduce 等摊到所有 rank，从单卡坏升级为全局数值污染，更难定位源头。
- **CE vs UE 一句话**：CE 硬件自纠仅计数（趋势监控）；UE 必须隔离+恢复+防 ckpt 污染——被上报的 UE 是"一次可恢复的中断"，静默型 UE 才是真正要防的（不炸集群、悄悄毁模型、污染 ckpt 不可回退）。

## 2. 设计背景 (Background & Rationale)

- 万卡规模下单比特 CE 每天大量发生属统计正常，软件感知的核心价值是分级处置：CE 记录 + 趋势监控（提前换卡），UE 必须隔离处理。
- 训练任务是异步下发模型，硬件错误天然滞后暴露；分布式集合通信的全局同步语义天然把单点故障放大为全集群可感知事件——这是"感知"的机制基础，也是必须做根节点定位（而非按首个超时节点定位）的原因。

## 3. 应用场景与约束 (Constraints)

- HCCL 初始化失败 `RootInfoDetect failed, error code: 4` 的第一排查步骤是查 dmesg RAS 事件（NPU 硬件 RAS 事件可导致初始化失败）。
- 万卡排障必须收集全集群所有节点 debug + run 日志，按"首报错 rank"定根因，不能只看超时节点。
- 健康巡检建议：`watch -n 60 'dmesg | grep "ras event" | tail -5'`、`journalctl -k | grep ras | tail -20`。
- CE 频度持续增长是换卡预警信号，不应等 UE 发生。

## 4. 相关配置或引用 (References)

```bash
# RAS 事件巡检
dmesg | grep 'ras event'
journalctl -k | grep ras | tail -20
# HCCL 看门狗（万卡必配，实际超时 = 设定值 + 20s）
export HCCL_EXEC_TIMEOUT=7200
export HCCL_CONNECT_TIMEOUT=7200
```

## 5. 沉淀与关联
- 关联知识点: [[wiki/05_fact/llm_training_fault_tolerance_practices|训练框架对硬件错误的感知与容错处理]]（上层训练框架侧的对应实践）
- 关联知识点: [[wiki/05_fact/ub_protocol_base_spec_2_1|UB 协议要点]]（4.2 RAS 错误三级分类、4.1 分层错误检测链路）
- 关联知识点: [[wiki/06_ascend_stack/troubleshooting/hccl-fault-diagnosis-ei|HCCL 故障诊断（EI 错误码）]]（EI0002 超时、三步定界法、根节点定位 DFX）
- 关联知识点: [[wiki/06_ascend_stack/troubleshooting/hccl-errors|HCCL 错误排查（RAS 案例）]]（RootInfoDetect failed 根因）
- 关联知识点: [[wiki/06_ascend_stack/references/useful-commands|常用命令]]（RAS 巡检命令）
