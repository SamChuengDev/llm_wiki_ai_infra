---
name: ai-infra-ingest-precision
description: AI Infra 知识库：从追踪排查中提炼和归档各类精度溢出及对齐修复经验。用于 llm_wiki_ai_infra 仓库。
---

## 查询前更新知识库（用户约定）

- 知识库固定路径：`/Users/samcheung/codes/llm_wiki_ai_infra`。每次相关查询或技术分析开始前，先运行 `git -C /Users/samcheung/codes/llm_wiki_ai_infra status --short`，确认无本地改动后执行 `git -C /Users/samcheung/codes/llm_wiki_ai_infra pull --ff-only`，并记录 `git -C /Users/samcheung/codes/llm_wiki_ai_infra rev-parse HEAD`。
- 有本地改动、分支分叉、无 upstream 或更新失败时，不 reset、不 stash、不切分支、不覆盖用户文件；可继续读取本地资料，但必须说明未确认远端最新，不得声称已更新。
- 更新后先读仓库 `index.md`、`log.md` 的近期记录，再读相关 wiki 页面及来源；技能内 references 只是历史快照，不能替代本次读取。新版本明确取代旧版本时采用新版本；日期更新不自动证明内容正确，保留原始证据、适用范围、方向与未决冲突。
- 查询默认只读；只有用户要求入库/维护时才回写 wiki、index 或 log。受限资料不外传，不推送仓库，除非另有明确授权。

所有相对路径均相对于上述知识库；先读取该仓库 `.antigravityrules`，其查询回写规则以上述用户约定为准。


# 知识吸收: 精度对齐 (Ingest Precision)

此工作流用于指导 Agent 记录复杂的精度对齐问题，例如训练中途遭遇 NaN 发散、数值溢出，或是输出和基准（GPU）对不齐等异常。

1. **上下文提取 (支持 Submodule 感知)**: 
   - 优先翻阅**当前 Agent 对话记录**（查看刚才协助完成的精度排查过程及修复差异代码）来复盘数据。如果用户指明要求，则转去提取 `raw/` 下提供的堆栈信息。
   - 留意所有知识入库操作，都必须指派给相对的 `llm_wiki` 子模块目录。
2. **隔离与定位分析**: 
   - 指出产生偏差的具体特定算子或模块层（如 `RMSNorm`, Rotary Embedding 模块）。
   - 标记当时运行的精度格式（FP16，BF16 或 FP32 等）。
3. **提炼排查逻辑及对齐手段**: 
   - 说明采取了哪种 debug 逻辑追踪到了问题（比如 hook 截取 dump tensor 进行相似度比对）。
   - 详细介绍解决方案（例如针对特定的算子强制累加器上转到 FP32，或是额外增加 eps 极小值保护）。
4. **撰写对照指南**: 
   - 使用配套的 `templates/precision_template.md` 格式将知识落库。
   - 如果对应了具体的代码修改，必须呈现清晰的代码替换块（Before/After对照）。
5. **归档至 Wiki**: 
   - 将最终的文档保存到 `wiki/02_precision/` 分类下，保证命名具备识别度（例如 `wiki/02_precision/rmsnorm_bf16_nan.md`）。
6. **更新索引与日志**: 
   - 将新文档通过 `[[WikiLink]]` 收录进 `index.md` 入口。
   - 在 `changelog.md` 顶端新增一条入库日志记录。
