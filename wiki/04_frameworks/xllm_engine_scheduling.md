---
title: "Frameworks: xLLM 引擎调度机制"
tags: [category/framework, xllm, scheduling, rollout]
last_updated: 2026-11-24
source: [死链补页，内容整理自 wiki/05_fact/vlm_2b5_rl_rollout_timing.md]
confidence: low
status: active
open_questions: [engine 调度内部各阶段（排队/执行/返回）的完整拆解待实测补充]
---

# xLLM 引擎调度机制

## 1. 概述
xLLM 推理引擎在 RL rollout / 服务化部署中承担生成调度：请求进入引擎后经排队、batch 组合（continuous batching）、生成执行、结果返回的流水线。对 rollout 时延分析而言，engine 侧调度开销（排队长、batch 组合等待）与纯 token 生成时间是分开归因的。

## 2. 关键组件（debug 视角）
- **DriverCoordinator / ResponseManager**：请求 id 到 driver 的映射与 ZMQ 响应回收；泄漏高发区（过期请求上下文积压导致 host 内存增长，见 libc 虚假泄漏联动）。
- **XWorker 进程模型**：每个 engine 实例一个常驻 XWorker，进程级隔离使 crash 只影响单 replica。

## 3. 关联知识
- [[wiki/05_fact/vlm_2b5_rl_rollout_timing|Fact: VLM 2B5 RL rollout 时延分析]]
- [[wiki/04_frameworks/vllm_npu|Frameworks: vLLM 昇腾适配版]]
- [[wiki/03_tuning/memory_leak_libc_pytorch|Tuning: libc 碎片化虚假泄漏排查]]
