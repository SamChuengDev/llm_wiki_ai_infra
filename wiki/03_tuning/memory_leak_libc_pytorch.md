---
title: "Tuning: PyTorch 宿主机 libc 碎片化虚假泄漏排查"
tags: [category/tuning, host, memory, glibc, malloc]
last_updated: 2026-11-24
source: [死链补页，内容整理自 wiki/00_bugfix/host_oom_glibc_arena.md]
confidence: medium
status: active
open_questions: []
---

# PyTorch 宿主机 libc 碎片化虚假泄漏排查

## 1. 适用场景
PyTorch / Ray 分布式长跑训练中，进程 RSS（SYS 物理内存）持续上涨，但 Python 层对象（显存张量、缓存 dict）检查无异常——表象是"泄漏"，实际多为 glibc malloc arena 碎片化导致的**虚假泄漏**（内存已 free 但未归还 OS）。

## 2. 判别方法
- **RSS 涨但 Python 对象数平稳**：先用 `tracemalloc` / `objgraph` 排查 Python 层，无增长则转向 C 层。
- **arena 数量检查**：`malloc_stats()`、`/proc/<pid>/smaps` 中 arena 数量；glibc 默认为每个多线程进程分配 `8 × CPU_CORES` 个 arena。
- **碎片率**：`malloc_info()` 输出中 fastbin/smallbin 常驻量与总 RSS 的比值；碎片率高即虚假泄漏。

## 3. 治理手段
1. `export MALLOC_ARENA_MAX=1~4`（训练容器推荐 2；牺牲部分并发换回收）。
2. 替换分配器：tcmalloc / jemalloc（`LD_PRELOAD`），碎片整理策略更积极。
3. 周期性 `malloc_trim(0)` 主动归还（对 tcmalloc/jemalloc 无效，各有自身参数）。
4. 进程级兜底：对常驻 worker 定期 restart（RL rollout worker 常用）。

## 4. 关联知识
- [[wiki/00_bugfix/host_oom_glibc_arena|Bugfix: 宿主机 OOM 与 SYS 物理内存持续增长 (glibc malloc arena 碎片化)]]——完整根因链（Python 层泄漏 + arena 碎片化叠加）
- [[wiki/00_bugfix/pytorch_to_empty_libc_leak_and_precision|Bugfix: PyTorch to_empty 显存泄漏与精度问题]]
