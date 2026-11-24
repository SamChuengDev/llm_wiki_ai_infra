---
title: "Precision: load_state_dict 忽略 persistent=False buffer 的精度踩坑"
tags: [category/precision, pytorch, checkpoint, state_dict]
last_updated: 2026-11-24
source: [死链补页，内容整理自 wiki/00_bugfix/pytorch_to_empty_libc_leak_and_precision.md 关联注记]
confidence: medium
status: active
open_questions: []
---

# load_state_dict 忽略 persistent=False 的精度踩坑

## 1. 语义
PyTorch 中 `register_buffer(..., persistent=False)` 注册的 buffer **不会进入 `state_dict()`**，因此 `load_state_dict()` 也**不会恢复/覆盖**它。这些 buffer 依赖前向逻辑重新生成或随初始化走默认值。

## 2. 踩坑形态
- **恢复训练 vs 全新初始化精度不一致**：checkpoint 加载后，persistent=False 的 buffer（典型：rotary 的 `inv_freq`、causal mask 缓存、位置相关缓存）保持的是**加载时刻进程内的当前值**，可能与保存时的上下文不一致。
- **多进程各自初始化**：RL rollout 端与 actor 端分别构建模型时，两端此类 buffer 若由不同 seed/路径推导，产生系统性 logprobs 偏差。
- **静默无报错**：`load_state_dict` 对缺失 key 默认不报错（strict=False 时），问题只在指标漂移中暴露。

## 3. 排查与修复
1. `diff` 两端 `state_dict()` 的 key 集合，确认哪些 buffer 被排除。
2. 对精度敏感的派生 buffer 改 `persistent=True`，或在 `load_state_dict` 后手动重算/显式 `copy_`。
3. 复现验证：同一 checkpoint 分别 strict 加载与手动对齐 buffer 后跑前向，比对 logprobs。

## 4. 关联知识
- [[wiki/00_bugfix/pytorch_to_empty_libc_leak_and_precision|Bugfix: PyTorch to_empty 显存泄漏与精度问题]]
- [[wiki/02_precision/rl_precision_metrics_guide|RL 精度度量指南]]
