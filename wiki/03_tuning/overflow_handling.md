---
title: "Tuning: NaN / Overflow 问题排查"
tags: [category/tuning, precision, nan, overflow, loss-scale]
last_updated: 2026-11-24
source: [死链补页，方法论整理]
confidence: medium
status: active
open_questions: []
---

# NaN / Overflow 问题排查

## 1. 排查顺序（定位优先）
1. **确定首个污染点**：找到第一个出现 NaN 的 step / microbatch，二分回放；不要只看最终 loss。
2. **区分层级**：权重 NaN / 激活 NaN / 梯度 NaN / loss inf 分别指向不同根因方向。
3. **缩小范围**：逐层 forward hook 找第一个 inf 激活；backward 时用 `torch.autograd` 异常探测梯度 NaN 的算子。

## 2. 常见根因清单
| 现象 | 高频根因 |
|---|---|
| attention score inf | softmax 前 scale 缺失或溢出；mask 加了 `-inf` 又遇 FP16 下溢 |
| exp/log 溢出 | 上溢出 `exp(>88)` (FP32)；输入含异常大值 |
| 梯度爆炸（非 NaN 但 step 劣化） | lr 过大 / loss scale 过大 / 初始化异常，见 [[wiki/02_precision/moe_shared_expert_overlap_grad|MoE shared expert overlap 梯度爆炸]] |
| loss 尖刺后 NaN | 数据 batch 中含异常样本（超长序列、异常 token） |
| 精度格式相关 | FP16 溢出边界 65504；BF16 损失尾数——溢出排查优先 FP16 场景 |

## 3. 工具
- 逐 tensor 断言: `torch.isfinite()` 打桩到 suspect 算子前后。
-昇腾侧: 开启 ACL/NPU 溢出检测（`torch.npu` 的 sync debug 模式定位 nan 算子）。
- 对比实验：FP32 复算同一 step 交叉验证。

## 4. 关联知识
- [[wiki/02_precision/moe_shared_expert_overlap_grad|Precision: MoE shared expert overlap 梯度爆炸]]
- [[wiki/02_precision/rl_troubleshooting_workflow|RL 训练 troubleshooting 工作流]]
