---
title: "Frameworks: vLLM 昇腾适配版"
tags: [category/framework, vllm, npu, inference]
last_updated: 2026-11-24
source: [死链补页，内容整理自关联页注记]
confidence: medium
status: active
open_questions: [vllm-npu 适配层与社区 vLLM 的版本对应关系待补充]
---

# vLLM 昇腾适配版 (vLLM-NPU)

## 1. 概述
vLLM 的昇腾 NPU 适配版本：将 PagedAttention KV 管理、continuous batching 调度等核心机制映射到 NPU 设备栈，推理服务化部署（含 RL rollout）使用广泛。

## 2. 两大子专题（本库已有实践沉淀）

### 2.1 Sharding 与权重同步
多卡部署下权重按 TP/EP 切分，`load_state_dict` 同步到各 rank；dummy load 模式可在不加载真实权重的情况下验证切分与通信链路。
- 实践: [[wiki/02_precision/deepseek_sharding_dummy_load|Precision: DeepSeek MLA 分片 dummy load 吐字验证]]

### 2.2 VRAM Scheduler 与虚拟内存驱逐
显存池水位驱动的虚拟内存驱逐机制：水位不同步会导致各 replica 生成内容不一致（精度敏感问题）。
- 实践: [[wiki/02_precision/vllm_virtual_memory_eviction|Precision: vLLM 虚拟内存驱逐与水位一致性]]

## 3. 关联知识
- [[wiki/04_frameworks/xllm_engine_scheduling|Frameworks: xLLM 引擎调度机制]]（xLLM 引擎侧对照）
- [[wiki/05_fact/vlm_2b5_inference_service_golden_config|Fact: VLM 2B5 推理服务化部署黄金配置]]
