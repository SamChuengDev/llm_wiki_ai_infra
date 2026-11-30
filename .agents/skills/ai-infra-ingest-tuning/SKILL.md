---
name: ai-infra-ingest-tuning
description: AI Infra 知识库：分析 Profiling 数据并提炼模型与底层性能调优经验。用于 llm_wiki_ai_infra 仓库。
---

## 查询前更新知识库（用户约定）

- 知识库固定路径：`/Users/samcheung/codes/llm_wiki_ai_infra`。每次相关查询或技术分析开始前，先运行 `git -C /Users/samcheung/codes/llm_wiki_ai_infra status --short`，确认无本地改动后执行 `git -C /Users/samcheung/codes/llm_wiki_ai_infra pull --ff-only`，并记录 `git -C /Users/samcheung/codes/llm_wiki_ai_infra rev-parse HEAD`。
- 有本地改动、分支分叉、无 upstream 或更新失败时，不 reset、不 stash、不切分支、不覆盖用户文件；可继续读取本地资料，但必须说明未确认远端最新，不得声称已更新。
- 更新后先读仓库 `index.md`、`log.md` 的近期记录，再读相关 wiki 页面及来源；技能内 references 只是历史快照，不能替代本次读取。新版本明确取代旧版本时采用新版本；日期更新不自动证明内容正确，保留原始证据、适用范围、方向与未决冲突。
- 查询默认只读；只有用户要求入库/维护时才回写 wiki、index 或 log。受限资料不外传，不推送仓库，除非另有明确授权。

所有相对路径均相对于上述知识库；先读取该仓库 `.antigravityrules`，其查询回写规则以上述用户约定为准。


# 知识吸收: 性能调优 (Ingest Tuning)

此工作流指导 Agent 从 Profiling 工具产出的性能数据、总结报告或优化讨论中提炼出干货经验。

1. **上下文提取 (支持 Submodule 感知)**: 
   - 优先基于**最近的对话上下文记录**（即 Agent 刚协助完成的多轮迭代优化、性能测试跑满的日志记录）进行总结。或者读取用户指定的 `raw/` 目录下的 Profiling 文件。
   - 务必将最后生成的沉淀文档写入到正确的 `llm_wiki` 子模块路径下。
2. **提取核心指标**: 
   - 明确调优前后的性能基线（如吞吐量 Token/s，或每步耗时）。
   - 定位优化前的性能瓶颈特征（处于通信瓶颈、显存限制还是算子执行耗时）。
3. **提取具体优化手段**: 
   - 清晰地罗列采用了哪些确切手段（例如配置了特定的环境变量 `HCCL_XXX`，激活了算子融合，或是调整了显存复用策略）。
4. **撰写调优文档**: 
   - 严格按照 `templates/tuning_template.md` 格式规范进行编写。
   - 提供直观的 "优化前/优化后" 数据对比及便于复制粘贴的执行步骤。
5. **归档至 Wiki**: 
   - 将生成的 Markdown 保存至 `wiki/03_tuning/` 目录下，并使用描述准确的命名（例如 `hccl_async_overlap.md`）。
6. **更新索引与日志**: 
   - 在 `index.md` 文件的性能调优章节追加 `[[WikiLink]]`。
   - 同步在 `changelog.md` 中增加一次数据更新记录。
