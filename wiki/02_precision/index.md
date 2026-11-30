---
title: "精度对齐 (Precision)"
tags: [category/precision]
last_updated: 2026-04-11
source: []
confidence: high
status: active
open_questions: []
---

# 02 精度对齐 (Precision)

本章节汇总在模型迁移过程中的精度溢出、NaN 排查及 Loss 对齐经验。

## 📖 核心文档
- [[vlm_torch_infer_frozen_vlm_weight_sync_reward|torch infer frozen VLM 权重未同步导致 reward 低于合并前]]
- [[vlm_2b5_logpdiff_drift|VLM 2.5B RL logprobs_diff 长线漂移对齐]]
- [[vlm_rl_actor_blind_diff|VLM RL Actor 概率不一致 (The Missing -100)]]
- [[load_state_dict_persistent_false|Precision: load_state_dict 忽略 persistent=False 的精度踩坑]]
- [[rmsnorm_eps_mismatch_reward|Precision: RMSNorm 超参 eps 未对齐导致 reward 下降]]
- [[tokenizer_config_mismatch|Precision: tokenizer_config 未对齐导致 response 异常]]
- [[wiki/03_tuning/overflow_handling|Tuning: NaN / Overflow 问题排查]]
- [ ] [[alignment_tools|精度对齐工具集]]
