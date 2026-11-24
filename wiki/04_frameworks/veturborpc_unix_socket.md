---
title: "Frameworks: VeTurboRPC Unix Domain Socket 通信"
tags: [category/framework, veturborpc, rpc, unix-socket, vit]
last_updated: 2026-11-24
source: [死链补页，内容整理自 wiki/00_bugfix/vlm_companion_vit_rpc_crash.md]
confidence: low
status: active
open_questions: [socket 路径约定与连接生命周期细节待补充]
---

# VeTurboRPC Unix Domain Socket 通信

## 1. 定位
VeTurboRPC 是 xLLM 服务中 **companion Vit（视觉编码）进程与 LLM 引擎进程**之间的 RPC 层，走 Unix Domain Socket（同机进程间低开销 IPC）。VLM 推理/RL rollout 中图片/视觉特征经该通道在 Vit worker 与 LLM worker 之间传递。

## 2. Debug 要点
- **Vit RPC crash / 连接拒绝**：先查 socket 文件是否残留（上次进程异常退出的 stale socket 会阻塞重连，清理后恢复）。
- **进程配对**：companion Vit 是独立常驻进程，crash 后 LLM 侧请求会堆积超时；排查看 Vit 进程日志而非 LLM 侧报错栈。
- **env 注入路径**：RPC 的模块与超时参数由 `VETURBORPC_*` env 控制（见 xLLM Pydantic 注入映射）。

## 3. 关联知识
- [[wiki/00_bugfix/vlm_companion_vit_rpc_crash|Bugfix: VLM companion Vit RPC crash]]
- [[wiki/00_bugfix/veturborpc_env_override|Bugfix: veturborpc 环境变量覆盖异常]]
- [[wiki/04_frameworks/xllm_pydantic_mapping|Frameworks: xLLM Pydantic 注入映射管理]]
