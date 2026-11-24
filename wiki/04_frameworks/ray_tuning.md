---
title: "Frameworks: Ray 分布式框架调优"
tags: [category/framework, ray, distributed, cluster]
last_updated: 2026-11-24
source: [死链补页，内容整理自本库 Ray 相关 bugfix 实践]
confidence: medium
status: active
open_questions: []
---

# Ray 分布式框架调优

## 1. 资源与内存
- **object store**：driver/worker 间大数据走 plasma store；满时触发 spill 或 OOM；控制单对象大小、优先分批。
- **host 侧 OOM**：Ray worker 被 OOM-killer 驱逐表现为节点失联；根因多在 glibc arena 碎片化，见 [[wiki/03_tuning/memory_leak_libc_pytorch|libc 碎片化虚假泄漏排查]]。

## 2. 集群拓扑 Debug 实践（本库沉淀）
- **`ray.nodes()` 过滤**：训练资源池与 rollout replica 枚举必须过滤 `Alive=False` / 无设备资源的残留节点，否则触发 `assert replicas_per_node != 0` 类断言（Ray 版本不一致也会出现）。
- **多节点 rendezvous**：replica 使用 node 本机 IP 作为 rendezvous 地址（`MAAS_XG_ROLLOUT_USE_NODE_IP=1` 类开关），不依赖独立 runtime env。
- **worker 生命周期**：长跑中 worker 进程数稳定（33+ 常驻），泄漏排查按"Python 层引用 + C 层碎片化"双层走。

## 3. 关联知识
- [[wiki/00_bugfix/xpu_gpt_vlm_2b5_dual_node_a3_rollout_adaptation|Bugfix: 双节点 A3 rollout 适配（Ray 节点过滤与 rendezvous）]]
- [[wiki/02_precision/verl_randomness_fixing|Precision: verl 随机性修复]]
