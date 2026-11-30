---
name: ai-infra-ingest-bugfix
description: AI Infra 知识库：记录并提炼错误日志及系统报错解决经验。用于 llm_wiki_ai_infra 仓库。
---

## 查询前更新知识库（用户约定）

- 知识库固定路径：`/Users/samcheung/codes/llm_wiki_ai_infra`。每次相关查询或技术分析开始前，先运行 `git -C /Users/samcheung/codes/llm_wiki_ai_infra status --short`，确认无本地改动后执行 `git -C /Users/samcheung/codes/llm_wiki_ai_infra pull --ff-only`，并记录 `git -C /Users/samcheung/codes/llm_wiki_ai_infra rev-parse HEAD`。
- 有本地改动、分支分叉、无 upstream 或更新失败时，不 reset、不 stash、不切分支、不覆盖用户文件；可继续读取本地资料，但必须说明未确认远端最新，不得声称已更新。
- 更新后先读仓库 `index.md`、`log.md` 的近期记录，再读相关 wiki 页面及来源；技能内 references 只是历史快照，不能替代本次读取。新版本明确取代旧版本时采用新版本；日期更新不自动证明内容正确，保留原始证据、适用范围、方向与未决冲突。
- 查询默认只读；只有用户要求入库/维护时才回写 wiki、index 或 log。受限资料不外传，不推送仓库，除非另有明确授权。

所有相对路径均相对于上述知识库；先读取该仓库 `.antigravityrules`，其查询回写规则以上述用户约定为准。


# 知识吸收: Bugfix 经验 (Ingest Bugfix)

此工作流指导 Agent 从相关的报错日志或用户交流中提取排错经验，并在 Wiki 中创建结构化的知识条目。

1. **上下文提取 (支持 Submodule 感知)**: 
   - 优先通过**当前对话的上下文记录**（即 Agent 在主干项目中协助 Debug 和尝试修复的代码提交流程）来梳理思路。如果用户指定了 `raw/` 目录下的某个文件，则读取该文件。
   - 确保所有的读写操作都明确指向 `llm_wiki` 所在的子模块路径。
2. **分析故障点**: 
   - 提取环境信息（例如 CANN 版本，特定算子，框架版本）。
   - 提取核心报错堆栈或异常崩溃特征。
   - 总结导致该问题的根本原因（Root Cause），以及最终验证通过的解决方案（Workaround 或彻底的 Fix）。
3. **套用模板**: 
   - 使用 `templates/bugfix_template.md` 将提取的经验进行规范化排版。
   - 务必完整填写 Markdown 顶部的 YAML 元数据。
4. **归档至 Wiki**: 
   - 将格式化后的文档默认保存至 `wiki/00_bugfix/` 目录下（如果是非常明确的精度报错或独立算子报错，也可按需存入其他目录），并确保文件名表意清晰（例如 `wiki/00_bugfix/cann_init_crash.md`）。
5. **更新索引与日志**: 
   - 在 `index.md` 中对应的分类下添加指向新生成的知识条目的双向链接 `[[WikiLink]]`。
   - 在 `changelog.md` 顶部追加一条相关的操作日志，宣告该经验吸收完毕。
