---
title: "Frameworks: xLLM Pydantic 注入映射管理"
tags: [category/framework, xllm, pydantic, config]
last_updated: 2026-11-24
source: [死链补页，内容整理自 wiki/00_bugfix/veturborpc_env_override.md]
confidence: low
status: active
open_questions: [xLLM 各配置组的 env 注入矩阵全量清单待补充]
---

# xLLM Pydantic 注入映射管理

## 1. 机制概述
xLLM 配置体系基于 Pydantic 模型声明字段，启动时从环境变量按 **字段映射规则** 注入/覆盖配置值（如 `VETURBORPC_*` 系列重置 companion RPC 的模块路径与超时参数）。env 值经 Pydantic 校验后进入配置对象，非法值直接在启动期暴露，而非运行期静默失效。

## 2. Debug 要点
- **注入优先级**：env 覆盖 > 配置文件 > 代码默认值；排查异常配置时先 `env | grep <前缀>` 再查模型定义。
- **ModuleNotFoundError 反查**：模块路径类字段被 env 指到错误路径时，表现为 import 失败；重置 env（置空或指向正确 wheel 路径）即可恢复。
- **覆盖排查**：同一前缀的 env 在父进程/子进程语义不同（Ray worker 继承），注入后打印一次生效配置是最快定位手段。

## 3. 关联知识
- [[wiki/00_bugfix/veturborpc_env_override|Bugfix: veturborpc 环境变量覆盖导致的模块导入异常]]
- [[wiki/04_frameworks/veturborpc_unix_socket|Frameworks: VeTurboRPC Unix Domain Socket 通信]]
- [[wiki/05_fact/vlm_2b5_inference_service_golden_config|Fact: VLM 2B5 推理服务化部署黄金配置]]
