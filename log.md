## [2026-11-24] fix | 死链补页（8 新建 + 2 改链）+ 两处矛盾按源码口径裁决
- **决策依据**（用户裁决）：矛盾以源码为准；死链能补页则补页。
- **矛盾裁决 1（AIV 训练适用性）**：`operations/a5-communication-tuning.md:202` 原"EP≥64 时考虑 AIV 模式"改为源码口径——AIV 仅对称拓扑推理、不支持多通信域同配 AIV、训练不优先，并加链接至 hccl_sw_hw_principles。
- **矛盾裁决 2（HCCL_BUFFSIZE）**：确认为"默认 vs 推荐"不同口径非真矛盾——hccl_sw_hw_principles.md:174 改为"源码默认 200MB 量级；训练脚本常用推荐覆盖值 300MB"，两处口径在权威页显式并存。
- **补页 8 个**（frontmatter 完整，confidence 按推导程度标 low/medium，source 注明"死链补页，整理自关联页"）：03_tuning/memory_leak_libc_pytorch（libc 碎片化虚假泄漏排查）、02_precision/load_state_dict_persistent_false（persistent=False buffer 踩坑）、04_frameworks/xllm_pydantic_mapping、04_frameworks/veturborpc_unix_socket、04_frameworks/vllm_npu（含 Sharding/VRAM Scheduler 两个子专题）、03_tuning/overflow_handling（NaN/Overflow 排查）、04_frameworks/ray_tuning、04_frameworks/xllm_engine_scheduling。
- **改链 2 处**：vlm_thinking_parser_logpdiff_spike 的 [[wiki/01_alignment/logpdiff_drift]] 改指既有专页 [[wiki/02_precision/vlm_2b5_logpdiff_drift]]（避免为重复内容新建 01_alignment 分类）；vlm_2b5_rl_rollout_timing 的 [[wiki/01_architecture/xllm_engine_scheduling.md]] 改指新建 [[wiki/04_frameworks/xllm_engine_scheduling]]（消除 .md 后缀异常格式与孤分类）。
- **index 挂载**：04_frameworks/index 新增 5 链接并将 vllm_npu checkbox 转正式链接；03_tuning/index 新增 2；02_precision/index 新增 2（load_state_dict + overflow_handling checkbox 转正式链接）。三个 index last_updated 刷新为 2026-11-24。
- **验证**：全库死链复扫 = 0 真死链（余 6 处均为分类 index 的 `- [ ]` 规划占位，属 roadmap 非缺陷）。附带收益：vllm_npu/ray_tuning/xllm_engine_scheduling 等新页含对既有 bugfix/precision 页的回链，部分单向引用转为双向。

## [2026-11-24] lint | health check
- **扫描**: 88 个 wiki 页面（+ 根 index.md/log.md），脚本化全量校验：死链 / 孤立页 / 交叉引用对称性 / frontmatter / 陈旧；相对链接解析改为逐级祖先目录匹配（修复上次对 06_ascend_stack 39 处相对双链的误判）。
- **上次修复验证**: 2026-11-20 巡检中声称的 3 项修复经本轮逐项核验**均已落盘**——① `components/hccl.md:48` NHR 释义已改为"Nonuniform Hierarchical Ring 非均衡层次环"；② `hccl_sw_hw_principles` 的 4 个关联页回链已补齐（npu_supernode_bandwidth_methodology:96 / ub_protocol_base_spec_2_1:109 / ubx_950pr_hardware_specs:87 / ascend_a5_nda_nrd_architecture:129），4 对不对称全部闭合，本轮 ASYM 全量清单中 HCCL 页零命中；③ log.md update-fact 条目章节号已改为 4.4。但当时未留 lint 日志条目，本条补记。
- **死链**: 全量扫描 19 处引用、15 个唯一目标，剔除 2 类非缺陷后剩 10 处真实死链（9 个唯一目标，与上次口径一致）：memory_leak_libc_pytorch / load_state_dict_persistent_false / xllm_pydantic_mapping / veturborpc_unix_socket / logpdiff_drift / vllm_npu / overflow_handling / ray_tuning / xllm_engine_scheduling（带 .md 后缀的异常格式），分布于 8 个内容页。另有 2 类非缺陷：① 4 个分类 index 页的 8 处 `- [ ]` checkbox 规划占位页（hccl_optimization/memory_management/mapping_table/custom_operators/vllm_npu/megatron_npu/alignment_tools/overflow_handling 的 index 行）——属 roadmap 待建页，非意外死链；② `_CONVENTIONS_ascend-llm-wiki.md` 的 `[[wikilinks]]` 为语法示例占位。
- **孤立页**: 13 个（上次 20，相对链接解析修正后 06_ascend_stack 迁入页大量收敛）——00_bugfix 3 页（cann_aclnngather_zero_length_crash/host_oom_glibc_arena/oom_moe_dispatch）、02_precision 5 页（deepseek_sharding_dummy_load/dsa_uniform_exponential_diff/rmsnorm_eps_mismatch_reward/tokenizer_config_mismatch/vllm_virtual_memory_eviction）、06_ascend_stack 5 页（_CONVENTIONS/a5-kernel-dev/a5-lowprecision-training/a5-lowprecision-apis/a5-kernel-issues）。_CONVENTIONS 为内部规范文档可豁免，余 12 个内容页未被分类 index 或他页引用。
- **交叉引用对称性**: 全量口径 108 对单向引用，其中分类 index→页面 ~45 对为 hub-spoke 目录正常形态；内容页间 ~63 对多为"关联知识点"单向注记（低优先级风格项）；重点关注的 HCCL 页 4 对已全部闭合（0 命中）。
- **矛盾**: NHR 释义已修复（上轮）；仍待裁决 2 处——AIV 展开模式训练适用性（a5-communication-tuning"EP≥64 考虑 AIV" vs hccl_sw_hw_principles"AIV 仅对称拓扑推理，源码核查版"）、HCCL_BUFFSIZE 口径（hccl 页"默认 200MB 量级" vs 06_ascend_stack 多页"推荐 300MB"）。
- **陈旧**: 65 页 active 且 last_updated > 90 天（上次 46，增量来自 06_ascend_stack 22 个 2026-08-05 日期页面于 11-03 跨过阈值；该批页面 11-18 迁移时内容已全量核验，仅日期字段未刷新，实际未复核的历史沉淀页约 43 个，集中在 2026-04~06 的 VLM/RL 系列）。
- **frontmatter**: wiki 正文页 100% 合规；仅 `_CONVENTIONS_ascend-llm-wiki.md` 无 frontmatter（内部规范文档）；根 index.md 无 frontmatter 为已知遗留。
- **自动修复**: 0（本轮只读巡检）。
- **待人工处理**: ① 10 处真死链补页或删链；② 裁决 AIV 训练适用性与 HCCL_BUFFSIZE 两处口径；③ 12 个孤立内容页挂入分类 index；④ ~43 页历史沉淀页批量复核；⑤ 8 个规划占位页是否创建；⑥ _CONVENTIONS/根 index.md 是否补 frontmatter；⑦ 06_ascend_stack 迁入页 last_updated 是否统一刷新为迁移核验日。

## [2026-11-19] lint | health check
- **扫描**: 90 个 Markdown 文件（根 `index.md`、`log.md` + `wiki/**/*.md` 88 页），7 项检查：死链 / 孤立页 / 交叉引用对称性 / 矛盾 / 陈旧 / frontmatter 完整性 / 新增内容重点核查。
- **发现**: 9 个死链（另有 1 处目录引用 `[[wiki/06_ascend_stack/]]` 非页面链接、1 处带 `.md` 后缀的异常格式链接 `[[wiki/01_architecture/xllm_engine_scheduling.md]]`）；20 个孤立页（19 个为 06_ascend_stack 迁入页——其内部使用相对格式双链互连（39 处，均有效），实际仅 `_CONVENTIONS_ascend-llm-wiki.md` 无入链；00_bugfix `companion_vit_init_deadlock_and_encode_rejected` 仅被分类 index 引用）；`hccl_sw_hw_principles.md` 出链 4 页（ub_protocol_base_spec_2_1 / npu_supernode_bandwidth_methodology / ubx_950pr_hardware_specs / ascend_a5_nda_nrd_architecture）均无回链，4/4 不对称；1 处明确矛盾——`06_ascend_stack/components/hccl.md` 将 HCCL_DISABLE_NHR 的 NHR 释为"Neighbor Health Ratio 检测"，与 hccl 页面"NHR 非均衡层次环（Nonuniform Hierarchical Ring）算法"冲突；2 处待确认不一致——AIV 展开模式训练适用性（a5-communication-tuning"EP≥64 考虑 AIV" vs hccl 页面"AIV 仅对称拓扑推理"）、HCCL_BUFFSIZE 口径（hccl 页面"默认 200MB 量级" vs 06_ascend_stack 多页"推荐 300MB"）；46 个 `status: active` 且 last_updated 早于 2026-08-21 的陈旧页（多为 2026-04~06 历史沉淀页）；frontmatter 仅根 `index.md`（缺 title/tags/last_updated/source）与 `06_ascend_stack/_CONVENTIONS_ascend-llm-wiki.md`（缺 last_updated/source）不完整，wiki 正文页 100% 合规。
- **新增内容核查**: `wiki/05_fact/hccl_sw_hw_principles.md` frontmatter 8 字段完整、结构与 05_fact 既有页面同构，出链 4 条全部有效；根 `index.md` 第 5 分类新链接行（第 78 行）有效且与相邻行格式一致；`log.md` 顶部两条 2026-11-19 条目共 3 个双链全部有效（update-fact 条目所述"第 5.2.3 节"的融合机制内容实际位于页面 4.4 节，章节号引用轻微不符）。
- **自动修复**: 0（本轮只读巡检，未做修复）。
- **待人工处理**: ① 9 个死链补页或改链（vllm_npu / load_state_dict_persistent_false / overflow_handling / veturborpc_unix_socket / logpdiff_drift / xllm_engine_scheduling / ray_tuning / xllm_pydantic_mapping / memory_leak_libc_pytorch，较 2026-06-03 lint 的 18 个已收敛）；② 修正 components/hccl.md 的 NHR 释义；③ 裁决 AIV 训练适用性与 HCCL_BUFFSIZE 口径两处不一致；④ 是否给 hccl_sw_hw_principles 的 4 个关联页补回链；⑤ 46 个陈旧 active 页是否批量复核；⑥ 06_ascend_stack 39 处相对格式双链是否统一为 `[[wiki/...]]` 全局约定；⑦ 根 index.md 是否补 frontmatter（沿用上次 lint 待决项）。

## [2026-11-19] update-fact | HCCL 页面补充原语语义 + Debug 工具链（对 2026-11-19 ingest 页的增量）
- **补充点 1**: 第 2 节新增 11 个集合通信原语语义表（Send/Recv/BatchSendRecv/Broadcast/Scatter/Reduce/AllGather/AllReduce/ReduceScatter/AlltoAll/AlltoAllV/AlltoAllVC），含 root 唯一性、数据均分/rank 顺序拼接规则、AlltoAllV 取最慢卡等 debug 判读要点。
- **补充点 2**: 第 4.4 节补全消息+内存语义融合机制（三种引擎组合模式表、NPUDirect/类 IBGDA、语义选择权交用户环境变量配置）。
- **补充点 3**: 新增第 7 节 Debug 工具链——诊断 5 步标准顺序（fallback 确认 → op_statistic.csv rank 对比 → 开销来源区分 → 三要素检查 → 单变量调优）、定量记录清单（A5 单向估算 18×56GB/s×util）、hccl_test 基线测试（algbw/busbw 单向口径）、Profiling 拆解（notifywait 占比/free time）、HCCL 环境变量表（HCCL_ALGO/HCCL_OP_EXPANSION_MODE/HCCL_BUFFSIZE/HCCL_CONNECT_TIMEOUT/HCCL_IF_IP）、A5/950 展开模式支持矩阵（AICPU_TS/AIV/CCU_MS/CCU_SCHED + CCU 三类限制辨析，源码核查 6e4d4944d145）。
- **[update]** `wiki/05_fact/hccl_sw_hw_principles.md` — 素材来源：原帖 + npu-a5-comm 技能参考（algorithms_and_diagnosis.md / modes.md）

## [2026-11-19] ingest-fact | 昇腾 HCCL 集合通信软硬件原理（训练 Debug 与性能调优视角）
- **来源**: 华为稼先社区帖子《昇腾集合通信HCCL基本软硬件原理》（程祥乐，2025-10-07，20625 浏览/720 收藏）。
- **提取点 1**: HCCL 全栈架构——3 种通信触发单元（CPU/AICPU/AIV）、3 个数据搬运引擎（SDMA/MTE/RDMA）、2 种承载网络（总线/RoCE）；双 OS（Host CPU + Device CtrlCPU）下发调度；通信四阶段（ranktable/自协商初始化 → socket 建链超时 → Wait-Notify 执行 → 销毁）。
- **提取点 2**: 传输与同步机制——硬件 notify（寄存器资源有限，几 K Rank fullmesh 建链会耗尽）/内存 flag 软同步；消息语义 SDMA 5-task / RDMA 7-task 流程（RDMA Write task 返回≠数据到达，靠同 QP 保序 + PostDataSignal/PostDataACK 三段同步）；内存语义 AIV+MTE（仅总线互联域，统一编址）；HCCL 严格同步架构 vs NCCL 生产者-消费者异步，小消息时延不友好。
- **提取点 3**: Debug/调优判据——PP Send/Recv 耗时含 Bubble（hccltest 测 AlltoAll 排查链路）、AlltoAllV 耗时取决于最慢卡（gating 负载不均）、A2 机内 4 卡性能差于 8 卡非 bug（带宽 3/7 vs 数据 3/4）、RS 慢可能是访存瓶颈、HCCL 是第一背锅侠、HCCL_ALGO 算法指定、TP/EP 机内 + PP/DP 机间部署亲和、A3 超节点 DoubleRing/分层算法/AlltoAll SIO 占比理论性能。
- **[create]** `wiki/05_fact/hccl_sw_hw_principles.md` — 与 [[wiki/05_fact/ub_protocol_base_spec_2_1]]、[[wiki/05_fact/npu_supernode_bandwidth_methodology]]、[[wiki/05_fact/ubx_950pr_hardware_specs]] 交叉关联

## [2026-11-18] ingest-fact | 灵衢 UB 基础规范 2.1 协议要点（950 训练性能优化与调试视角）
- **来源**: `UB-Base-Specification-2.1.0-zh-clean.pdf`（584 页全量规范，华为 2026-09 发布 2.1 版）；协议官网 https://www.unifiedbus.com/zh。
- **提取点 1**: 协议全栈分层要点（物理层 FEC/降速降lane、链路层信用流控/VL/GoBackN、网络层多路径/FECN/死锁避免、传输层 RTP/CTP/UTP/TPG、事务层 ROI/ROT/ROL/UNO、功能层 Load-Store/URMA/URPC、Home-User 内存模型与 UMMU 四级查表）。
- **提取点 2**: 950 训练性能优化要点：CTP 免端到端重传（直连高可靠链路首选）、TPG+逐包负载均衡打满多路径、共享信用证模式提升 Buffer 利用率、事务切片防单通道阻塞、TAACK 聚合与 ROL 捎带、URPC 引用传参（规范明确适用 AI 训练传输与 NPU 计算相互掩盖）、多 Entity 协同的集合通信操作框架（HCCL over UB 的协议基础）。
- **提取点 3**: 训练 Debug 要点：RAS 三级错误分类（A 类 CQE/EQE 单事务 → B 类 Entity/TPChannel/Jetty 异步事件 → C 类拓扑级 UBFM 处理）、典型故障协议层线索（hang 查信用证超时/VL 死锁/Retry Buffer 互锁；性能劣化查 Retrain 降速/重传计数/PSN 乱序区间/拥塞窗口震荡；Atomic Response 异常禁止重传防重复执行）。
- **[create]** `wiki/05_fact/ub_protocol_base_spec_2_1.md` — 与 [[wiki/05_fact/ubx_950pr_hardware_specs]]、[[wiki/05_fact/npu_supernode_bandwidth_methodology]] 交叉关联

## [2026-11-18] ingest-fact | 950PR UBX 机型硬件规格与组网架构
- **来源**: `A5字节相关机型.mhtml`（机型对比表快照：1024 POD / 大禹DT / 950PR UBX / 950PR-PCIE 四列）。
- **提取点 1**: UBX 整机形态——单机 16 卡非超节点（UB 域封闭单机）、X86×2（厂商未标）、425T 算力。
- **提取点 2**: 两级互连（4卡fullmesh + 16卡UB SW）与带宽明细：4卡内 500 GB/s、16卡 400 GB/s、跨机 1825 RoCE 每 NPU 双向 50 GB/s（4 NPU 共享 1 网卡）、H2D 64 GB/s（PCIe5 x8）。
- **提取点 3**: 内存 128GB@1.6TB/s / 112GB主供@1.4TB/s；与大禹DT/POD 的四机型横向对比表；"UBX 非超节点"的判定边界（UB 域是否跨单机）。
- **[create]** `wiki/05_fact/ubx_950pr_hardware_specs.md` — 含 open_questions（CPU 厂商、500vs560 算术、400GB/s 口径方向）

## [2026-11-18] ingest-fact | NPU 超节点带宽计算口径与方法论
- **来源**: 大禹 64/128 卡方案材料的带宽推导会话（2026-11-17/18），源摘要 `raw/docs/2026-11-17-950dt-dayu-64-128card.md`。
- **提取点 1**: 端口速率口径三层判据（材料 56 GB/s 单口自证 / 12 口×400G×2÷8=1.2TB/s 算术自洽 / 端口单向行业惯例），确立 400G 为单向、互连标称（NVLink/UB）为双向聚合、测试 algbw/busbw 为单向归一化。
- **提取点 2**: 大禹三层带宽推导：柜内 UB 1.2 TB/s/卡（600 单向）、跨超节点 1825 UB→RoCE 200 GB/s/节点（NPU 均摊 50 双向/25 单向），Scale-Up:Out 收敛比 ≈12:1 及其对 TP/EP/PP/DP 并行策略的约束。
- **提取点 3**: 双向带宽利用率本质（TX/RX 独立，单向负载只用一半；ring/pairwise 收发并行才兑现双向）、Ring AR 公式 B 取单向且因子已含双向收益、端口数交叉校验法（64×12=6×128=768）。
- **[create]** `wiki/05_fact/npu_supernode_bandwidth_methodology.md` — 供通信性能分析与 benchmark 解读复用

## [2026-11-10] ingest-fact+tuning | Ascend A5 NDA/NDR 设备直驱 RDMA 通信架构与调优
- **来源**: 华为内部社区 CANN SHMEM NDA 技术系列上下篇笔记（`D:\O1培训材料\ForA5Skill\CANN_SHMEM_NDA_下篇_AIV直驱RDMA_核心要点笔记.md`），已归档至 `raw/docs/CANN_SHMEM_NDA_核心要点笔记.md`（含 `rdma-vs-tcpip-diagram.svg`、`rdma-vs-roce-diagram.svg`）。
- **提取点 1**: 厘清 NDR（数据直达、Host 组织提交）与 NDA（AIV 在 Kernel 内完成目标选择、WQE 构造、QP 选择、Doorbell 提交与完成管理）的控制路径差异，及与 NVIDIA GPUDirect/GDAKI 的类比关系；沉淀分层架构（Host 控制面 / AIV 数据面 / Backend Lowering）、编程模型四对象与 XSCALE/HNS_1825/IN_DIE 后端能力矩阵（Aggregate 仅 XSCALE+IN_DIE、RDMA Atomic 仅 XSCALE）。
- **提取点 2**: 归档 RDMA/RoCE 基础事实：零拷贝 + Kernel Bypass 的性能来源（同集群 RoCE ~1–2 μs）、RDMA ≠ 单纯 DMA 的四层硬件依赖、RoCE v2（UDP 4791）依赖无损以太网（PFC/ECN）、QP 独立排序域语义。
- **提取点 3**: 提炼异步三段式（Issue Early → Compute in Between → Complete on Dependency）、完成语义四原语（Fence/Quiet/Sync/Barrier）与三种提交模式对比（Single-QP/Multi-QP/Aggregate），以及五类瓶颈（Host/Issue/Submission/Bandwidth/Dependency-bound）→ 优化方向映射和渐进式调优路径（先通用 NBI+Quiet，再按 Profiling 逐层引入 QP-specific 与 Aggregate）。
- **[create]** `wiki/05_fact/ascend_a5_nda_nrd_architecture.md` — NDA/NDR 架构事实（含能力矩阵、三大 AI 场景、端到端六步流程）
- **[create]** `wiki/03_tuning/ascend_a5_nda_submission_tuning.md` — 提交模式选择与瓶颈调优（含 Profiling 现象速查表）

## [2026-06-03] ingest-bugfix | xpu-gpt 2B5 VLM 双节点 A3 rollout 适配
- **来源**: 双节点 2450 + 26100 验证会话，失败日志 `outputs/logs/vlm_0603_115505_2614_xg_graph_perfopt_bs128.log`，bsz=128 验证日志 `outputs/logs/vlm_0603_130806_xg_2nodes_2b5_bs128.log`，bsz=256 验证日志 `outputs/logs/vlm_0603_153936_xg_2nodes_2b5_bsz256_bs256.log`。
- **提取点 1**: 双节点初始失败包含 Ray 版本不一致以及 `assert replicas_per_node != 0`；后者与 `ray.nodes()` 中 `Alive=False` / 无 NPU 资源的残留节点相关，训练资源池和 rollout replica 枚举必须过滤 non-alive / no-device nodes。
- **提取点 2**: 多节点 xLLM rollout replica 需要使用 Ray node 本机 IP 作为 rendezvous 地址；修复后日志显示 head replica 使用 `10.101.24.50`，worker replica 使用 `10.101.26.100`，不再依赖单独 runtime env 开关。
- **提取点 3**: 统一 `runtime_env_xg.yaml` 后，bsz=256 已验证到 `global_step=4`，reward 非全零，`logprobs_diff` 为 `0.0388/0.0287/0.0296/0.0293`，fatal 扫描未命中 Traceback/OOM/RPC；该结论不替代 70+ / 200 step 长线漂移验证。

## [2026-06-03] ingest-fact | VLM 2B5 xpu_gpt 32rank Actor 与 Rollout 部署形态
- **来源**: 双节点 2450 + 26100 验证会话，配置 `run_xg_vlm_2b5.sh` / `runtime_env_xg_32rank.yaml` / `ray_xg_32rank.sh`，代码公式 `maas_finetune/trainer/rl/dist_utils.py` 与 `maas_finetune/trainer/rl/rollout/ray_driver.py`，验证日志 `outputs/logs/vlm_0603_130806_xg_2nodes_2b5_bs128.log`。
- **提取点 1**: Rollout 口径为 `rollout.tp_size=1`、`rollout.ep_size=16`，每个 xLLM rollout replica 占 16 NPU；双节点各 16 NPU 时形成 2 个本地 16-rank replica，即 rollout 层面 DP=2，每节点 1 个副本。
- **提取点 2**: Actor 口径为 `actor.fsdp_size=-1`、`actor.ep_size=2`、`actor.sp_size=4`；32rank 下 `fsdp_size=-1` 使模型副本维度 `dp_replicate_size=1`，但数据 dispatch 维度为 `world_size / sp_size = 8`，不能把 actor 的数据 DP 误解为 1。
- **提取点 3**: `MAAS_XG_ROLLOUT_USE_NODE_IP=1` 是多节点 rollout 的 rendezvous 地址修正开关，不直接决定 DP 数；扩到更多节点时仍需保留，但 3/4 节点以上规模需要对应实测确认。

## [2026-06-03] lint | health check
- **扫描**: 55 个 Markdown 文件（根 `index.md`、`log.md` 与 `wiki/**/*.md` 页面），并确认旧根目录 `00_bugfix/` 已不存在，唯一 Bugfix 目录为 `wiki/00_bugfix/`。
- **发现**: 18 个断链、0 个孤立页面、2 个根文件 frontmatter 缺失提示、0 个 `status: active` 超 90 天页面、未发现明确矛盾标记；另有 41 个非强制反链候选。
- **自动修复**: 本轮未做新的自动修复；剩余断链均是占位/规划概念或需要单独成文的主题，不适合猜测补页。
- **待人工处理**: 建议后续按优先级补齐 `vllm_npu`、`hccl_optimization`、`memory_management`、`overflow_handling`、`mapping_table`、`xllm_engine_scheduling` 等缺页；是否给根 `index.md` / `log.md` 增加 YAML frontmatter 需要先统一 wiki 约定。

## [2026-06-03] lint | health check
- **扫描**: 55 个 Markdown 文件（根 `index.md`、`log.md` 与 `wiki/**/*.md` 页面）。
- **发现**: 初扫发现 22 个断链、0 个孤立页面、2 个根文件 frontmatter 缺失提示、0 个 `status: active` 超 90 天页面、未发现明确矛盾标记；复扫后剩余 18 个断链与 41 个非强制反链候选。
- **自动修复**: 将旧目录已有内容补齐为正式 wiki 页面 `wiki/00_bugfix/encoder_cache_eviction_assertion.md` 与 `wiki/00_bugfix/npu_empty_virt_addr_cache_oom.md`，并接入 `wiki/00_bugfix/index.md`；断链从 22 降至 18。
- **待人工处理**: 剩余断链多为规划/占位概念或需要单独成文的主题，包括 `vllm_npu`、`hccl_optimization`、`memory_management`、`overflow_handling`、`mapping_table`、`xllm_engine_scheduling` 等；反链候选多为“关联知识”的弱关联，未批量自动补齐。

## [2026-06-03] ingest-tuning | xpu-gpt W8A8 RL scheduler batch 与显存水位调优
- **来源**: 调整前日志 `outputs/logs/vlm_0602_165949_2614_xg_graph_bs128.log` / `_filter.log`，调整后日志 `outputs/logs/vlm_0602_210957_2614_xg_graph_perfopt_bs128.log` / `_filter.log`。
- **提取点 1**: 配置差异为 `gpu_memory_utilization=0.7 -> 0.85`，`scheduler_max_schedule_batch_size=512 -> 768`，`scheduler_max_schedule_context_batch_size=512 -> 768`，`model_max_batch_size=512 -> 768`；`inferencer_async_runtime_chunk_size=10240` 未变化。
- **提取点 2**: 同口径统计 step 3-5 与 11-15 共 8 个 step，端到端 `train/timing/step` 从 `427.329s` 降到 `422.394s`，提升约 `1.15%`；rollout 从 `203.945s` 降到 `198.072s`，提升约 `2.88%`。
- **提取点 3**: 主要收益来自 rollout 与 `sync_weight` 小幅下降，`update_actor`、`collect_quant_amax` 略变慢。该优化可作为小幅正收益配置记录，但 768/0.85 不是已证明最优值，仍需长线 OOM 与吞吐稳定性观察。

## [2026-06-02] ingest-precision | torch infer frozen VLM 权重未同步导致 reward 低于合并前
- **来源**: 合并前 torch infer 日志 `/Users/bytedance/posttrain/codes/maas_engine_torch_infer/outputs/logs/vlm_0528_002344.log`，合并后坏日志 `outputs/logs/vlm_0601_213829_24189_torchinfer_align_ypq_bs128_filter.log`，修复验证日志 `outputs/logs/vlm_0602_113333_24189_torchinfer_align_ypq_bs128.log`。
- **提取点 1**: 合并后 reward mean 明显低于合并前，但 `logprobs_diff` 仍在 `~0.016-0.018`，说明 actor/rollout 概率对齐健康，问题更可能在共同使用的视觉 embedding 质量上。
- **提取点 2**: 同一 image hash 的 VLM embedding 从合并前 mean `0.006879` 变为坏 run mean `-40.2794`；坏日志缺少 `vision_encoder` / `multi_modal_projector` 的 SHM 同步行，torch infer DirectEngine 初始化 mock weights 后未收到真实 frozen VLM 权重。
- **提取点 3**: 修复为 `XLLM_MODEL_CLS=torch` 时不跳过 `vision_encoder.`、`ln_vision.`、`multi_modal_projector.` 权重同步；`xpu` 或未设置时继续跳过，保持 xpu_gpt/Companion 路径不变。验证到 step14，ViT-Probe mean 恢复到 `~0.005-0.008`，`logprobs_diff~0.016`，但仍需 70+ / 200 step 长线验证。

## [2026-06-02] ingest-bugfix | VLM RL Template 未复用 rollout vit_embeds 导致 Actor 侧重复图片编码
- **来源**: 提交 `58187c25f99f83db9f212e79538ee928c7a47c86`，xg 验证日志 `outputs/logs/vlm_0601_165516_2450_after_merge_bs128_filter.log`，torch inference 验证日志 `outputs/logs/vlm_0601_213829_24189_torchinfer_align_ypq_bs128_filter.log`。
- **提取点 1**: 旧模板在样本已有 rollout `vit_embeds` 时仍逐图调用 `_encode_image()`，最后再把 `vit_embeds` 塞回输出，造成 Actor/ref 侧重复图片编码与像素输入/embedding 语义混用风险。
- **提取点 2**: 修复为有 `vit_embeds` 时跳过 `_encode_image()`，用 `input_ids` 中 image token 数作为 `total_image_tokens`，并新增 `vit_embeds.shape[0] == image_token_count` 校验；无 `vit_embeds` 时保留原图片编码路径。
- **提取点 3**: xg 后端日志已到 120 step，尾部 `logprobs_diff` 约 `0.0236~0.0259`；torch inference 后端日志已到 62 step，尾部 `logprobs_diff` 约 `0.0171~0.0182`；两份日志均未见 Traceback 或新增 token mismatch discard。该结论不替代 200 step 长线精度漂移验证。

## [2026-06-02] ingest-fact | xpu_gpt + torch inference 合并后 xg 回归对比结论
- **来源**: 合并前完整日志 `24167:/data01/zcs/maas_engine_vlm2b5/outputs/logs/vlm_0525_220913_24167_thnk_parser_enabled_fix_prefix_cache_bs128.log`，合并后完整日志 `outputs/logs/vlm_0601_165516_2450_after_merge_bs128.log`，两侧 filter/metric 日志与 runtime env。
- **提取点 1**: 完整日志 Hydra dict 结构化 diff 只有 `trainer.trajectory_logger.stream` 时间戳不同；Data、Actor、Ref、Rollout、trainer 主配置一致，包括 `data.batch_size=128`、`rollout.generation.n=8`、`rollout.model.path=/share_data/2b5_saved_model_for_xg/`、`thinking_parser.enabled=True`。
- **提取点 2**: LLM target 路径文本从 `saved_model/global_step_0/model.safetensors` 变为 `saved_model/W8A8/model.safetensors`，但二者解析到同一 W8A8 权重且 `cmp_llm_exit=0`；Companion ViT 路径文本不同但 `cmp_vit_exit=0`，不能把权重不同作为已证实差异原因。
- **提取点 3**: 环境变量存在真实差异：`CPU_AFFINITY_CONF=2 -> 1,npu_affine:1`、host 地址变化、0525 额外 logprobs debug 与 draft/spec 文本变量；投机推理未实锤生效，不能用 draft/eagle 文本字段解释精度差异。指标上 126 step 对齐显示 `logprobs_diff` 后者平均高约 `+0.00134`，step time 后者平均低约 `63s`，但这不是 200 step 长线精度结论。
- **提取点 4**: 性能上合并后单个 RL step 平均减少约 `50~60s`，126 step 对齐均值为 `-63.1755s`；主要分项包括 `sync_weight` 约 `-31s`、`update_actor` 约 `-27s`、`offload_weights/data` 小幅下降。`CPU_AFFINITY_CONF` 的绑核变化是候选解释，但由于日志提示 `npu_affine` 不被支持并被禁用，仍需单独 A/B 才能定量归因。

## [2026-06-02] ingest-bugfix | torch infer VLM 默认 env 覆盖 scheduler/model batch 导致 RL step 劣化
- **来源**: merge 慢日志 `outputs/logs/vlm_0601_205541_24189_torchinfer_align_ypq_bs128.log`，源目录健康对照 `/Users/bytedance/posttrain/codes/maas_engine_torch_infer/outputs/logs/vlm_0528_002344.log`，修复文件 `maas_finetune/trainer/rl/rollout/ray_driver.py`。
- **提取点 1**: 失败签名不是 Traceback，而是 `train/timing/data=966.465s`、step `1131.7309s`；Hydra 配置为 `scheduler/model batch=512`，但 xLLM 实际启动为 `max_schedule_batch_size=64` 与 `model max_batch=64`。
- **提取点 2**: 调度证据显示 merge 日志只活跃 `DECODING:64` 且 `PREFILL:134` 堆积，async `first_token/enqueue/generate_waiting_time` 可达百秒级；源目录同口径日志可见 `DECODING:256`，first token/enqueue 多为 `3~5s`。
- **提取点 3**: 根因定位到 `ray_driver._setup_envs()` 先写入 rollout 512，随后 `VLM_DEFAULT_ENVS` 覆盖 `XLLM_SCHEDULER_MAX_SCHEDULE_BATCH_SIZE` 与 `XLLM_MODEL_MAX_BATCH_SIZE` 为 64；修复为 VLM 默认合并后重新应用显式 rollout 配置。已通过 py_compile、`_setup_envs` 与 xLLM Launcher 烟测，尚需新 RL 日志确认 step time 恢复。

## [2026-06-01] ingest-bugfix | VLM 2B5 xg RL hash 路径未关闭 xLLM 图片尺寸检查导致 InvalidImageURL
- **来源**: 2450 xg 失败日志 `outputs/logs/vlm_0530_204441_2450_xg_bs128.log`，修复验证日志 `outputs/logs/vlm_0601_093232_2450_xg_bs128.log`，提交 `039c20a3420c0e4f0870396b595d3bbb9a9b92cf`。
- **提取点 1**: 失败签名为 DataProcessor 阶段 `InvalidImageURL: width = 6840, height = 3549, Maximum allowed dimension: 6000 pixels`，发生在 xg 运行到约 `global_step=19` 后处理下一批样本时。
- **提取点 2**: 证据指向 Actor/hash 路径手动构造 `VLMDialogProcessor` 时未显式传 `check_image_size`；仅设置 `XLLM_PROCESSOR_CHECK_IMAGE_SIZE=0` 不会改变构造参数默认值 `True`。
- **提取点 3**: 修复为 `RLTemplate._encode_image()` 显式传入 `check_image_size=_env_bool("XLLM_PROCESSOR_CHECK_IMAGE_SIZE", False)`；2450 xg 验证到 `global_step=20`，未再出现 `InvalidImageURL` / Traceback。该结论不替代 70+ / 200 step 长线精度漂移验证。

## [2026-06-01] ingest-bugfix | M8 2B5 VLM Companion ViT 权重路径 fallback 缺失导致启动失败
- **来源**: 2450 xpu_gpt + Companion ViT 启动失败日志 `vlm_0601_161331_2450_after_merge_ge_graph_bs128.log`，修复验证日志 `vlm_0601_165516_2450_after_merge_bs128.log`，代码路径 `3rdparty/xpu_gpt/xpu_gpt/adapter/xllm_adapter/xpu_loader.py`。
- **提取点 1**: 失败签名为 `[Companion] ArkLauncher launch failed` 后，`_resolve_vit_checkpoint()` 只查 `/share_data/2b5_saved_model_for_xg/saved_model/global_step_0` 并报 `ValueError: ViT model not found`。
- **提取点 2**: 修复为 ViT checkpoint 解析增加 fallback：优先 `saved_model/global_step_*/vit.*`，随后查 `saved_model/vit.*` 与模型根目录 `vit.*`；多个 `global_step_*` 显式报错，避免静默选错。
- **提取点 3**: 验证日志显示 `Use ViT cruise config ... checkpoint: .../vit.safetensors`、`ArkLauncher launch done`，并已进入多轮 `global_step`；该结论只覆盖启动加载问题，不代表 70+ / 200 step 长线精度验证完成。

## [2026-06-01] lint | health check
- **扫描**: 46 个 Markdown 文件（根 `index.md`、`log.md` 与 44 个 `wiki/**/*.md` 页面）。
- **发现**: 初扫发现 25 个断链、2 个孤立页面、10 个 frontmatter 字段问题、15 个非强制反链缺口；未发现 `status: active` 超 90 天页面或明确矛盾标记。
- **自动修复**: 修正 3 处 `vit_cache_miss` 改名断链；将 `ep16_decode_deadlock_pd_count_fix` 接入根索引与 Bugfix 分类索引；补齐 10 个 frontmatter 字段问题；为 xpu_gpt graph cache bugfix 与 torch infer merge checklist 增加 1 条反链。
- **待人工处理**: 剩余 22 个断链，多数是规划占位或尚未成文页面（如 `encoder_cache_eviction_assertion`、`npu_empty_virt_addr_cache_oom`、`vllm_npu`、`mapping_table` 等）；15 个宽松关联型反链缺口未自动补齐，避免制造弱关联。

## [2026-06-01] ingest-bugfix | xpu_gpt decode graph cache 未按 max_length 隔离导致 12k->32k 图模式断言
- **来源**: 24140 xpu_gpt 图模式排查会话，失败日志 `vlm_0601_170605_24140_xg_graph_bs128.log`，验证日志 `vlm_0601_172008_24140_xg_graph_bs128.log`，历史可跑通对照 `vlm_0526_105736_2450_allcodes_ge_graph_bs128_filter_432steps.log`。
- **提取点 1**: 失败签名为 torchair cached graph 调用中的 `AssertionError: expected size 64==64, stride 65==25 ... expected size 65==25`，发生在 xpu_gpt Eagle target decode graph verification 路径。
- **提取点 2**: 诊断确认本次请求进入 `decode_graph` 前 `kv_idx` 已是 `(64,65)`，旧 `(64,25)` 更符合 stale `compile_cache` 中旧 12k 长度口径 GE/OM 图元数据复用，而不是实时输入 shape 错误。
- **提取点 3**: 修复为 xpu_gpt 后端按 `max_sequence_length` 隔离 `XPU_GRAPH_CACHE_DIR`，例如 `compile_cache/maxlen_32768`；验证跨过旧崩溃点并到达 `global_step=3`，但仍不替代 70+ step / 200 step 长线精度结论。

## [2026-05-30] ingest-bugfix | torch infer cached ViT embedding 被 SP 误切导致 logprobs_diff 爆炸
- **来源**: 24189 torch infer 排查会话及日志 (`vlm_0530_190651_24189_torchinfer_bs128.log`, `vlm_0530_193421_24189_torchinfer_bs128.log`, `vlm_0530_195746_24189_torchinfer_bs128.log`) 与健康对照 (`vlm_0529_230400_2450_bs128_torch_infer_2b5_bs128.log`)。
- **提取点 1**: 确定 step 级 `logprobs_diff` 从 `0.079/0.061` 回落到 `0.0179/0.0168` 的直接修复来自两个动作：启动时清空全局 ViT cache，以及禁止对 cached `vit_embeds` 做 sequence-dim SP 切片。
- **提取点 2**: 明确 cached `vit_embeds` 与 `pixel_values` 不是同一种张量语义。cached embedding 应完整传给模型作为 `image_embeds`，由模型内部对 hidden-dim 做 SP 切分；外层按 dim=0 切片会把图像 token 数切成约 `1/4`。
- **提取点 3**: 总结了诊断指标：BYPASS ViT mean 偏到 `-68~-70` 优先怀疑 stale cache；mean 回到 `-35~-40` 但 BYPASS shape 总量仍只有健康日志约 `1/4` 时，优先怀疑 sequence parallel 误切。

## [2026-05-29] ingest-fact | xpu_gpt + torch infer 合并验证排查清单
- **来源**: torch infer 合并验证会话及日志 (`vlm_0529_142128_torch_infer_2b5_bs2.log`, `vlm_0529_143654_torch_infer_2b5_bs2.log`, 源分支 `vlm_0528_002344.log`)。
- **提取点 1**: 明确 OOM 与 `logprobs_diff` 异常必须拆开判断；最新日志无 OOM/Traceback 时，应把显存探针作为监控项，而不是继续盲目调 batch 或 KV 参数。
- **提取点 2**: 记录 Ray `runtime_env` 相同不代表代码包相同，必须同时核对 `runtime_env.working_dir` 的 Ray package、源码行号和远端同步状态。
- **提取点 3**: 校准 torch infer 中 `XLLM_INFERENCER_KERNEL_BACKEND=xpu` 的含义：它是 xLLM torch layer registry 名，不等于 `xperf_gpt`；`Unknown kernel backend: xpu` 应优先查 `layers/xpu` 注册和同步。

## [2026-05-27] ingest-tuning | EP 零冗余权重同步与 Resharding 性能优化
- **来源**: 诊断会话上下文及 5-step 测试日志 (vlm_0527_142116_2739_verify_eptrans_bs128.log)
- **提取点 1**: 确定了 16EP NPU 多卡多模态强化学习训练大 Step 更新权重时的通信与显存瓶颈为 MoE 专家权重的全量 Broadcast。
- **提取点 2**: 明确了通过 PyTorch 原生 `dist.scatter` 进行零冗余同步（ZeroSync），以及基于共享内存（SHM）“先合后分”以动态适配 `train_ep != infer_ep` 的自适应 Resharding 优化方案。
- **提取点 3**: 提炼出开启 `MAAS_XLLM_EP_ZERO_REDUNDANT_SYNC=1` 的调优步骤，实测在 bs=128 下权重同步平均耗时缩短 1.86秒（3.36%），稳态单步耗时缩短 6.65秒（11.26%），并将数据接收缓冲区压缩至 1/16，彻底消除了权重同步瞬时显存分配引发的连环 OOM。

## [2026-05-26] ingest-precision | VLM 2.5B RL logprobs_diff 长线漂移精度对齐
- **来源**: 诊断会话上下文及调试计划日志 (logpdiff_drift_debug_plan.md)
- **提取点 1**: 确定了长线训练中训推一致性 `logprobs_diff` 漂移的主要根因在于 rollout 侧 KV Cache/Prefix Cache 的跨请求污染，它无视了环境的禁用设置而被悄悄打开并复用。
- **提取点 2**: 明确了次要主因和误差放大器为 `thinking_parser` 缺失强制前缀约束，导致模型策略滑向 no-think / 乱码前缀，超短不规则文本极易放大打分噪声。
- **提取点 3**: 提炼出消除 prefix cache 请求级覆盖并锁死 `cached_length` 恒为 0，同时在 `run.sh` 中显式硬配置 thinking_parser 强制 `<think>` prefill 的对齐修复方案。在 124 step 长跑下 diff 稳定在 0.02x 健康水平。

## [2026-05-20] ingest-bugfix | xLLM 并发压测下 EncoderResultCache 驱逐触发 AssertionError
- **来源**: Client 并发 stress 压测与服务端日志 (dp16ep16_srv_*.log)
- **提取点 1**: 确定了在高并发压测下，Eviction 机制由于访问已被 `finish_query` 清空了 `multi_modal_data` 的 `ImageEncoderQuery` 的 `mm_token_length` 与 `mm_data_hash_id` 属性，导致触发 `AssertionError` 崩溃。
- **提取点 2**: 明确了通过在创建时持久化 `token_len` 和 `hash_id` 属性，并在 `multi_modal_data` 被清空后回退使用缓存属性，从而实现安全安全的 Eviction，打通了并发稳定性。

## [2026-05-19] ingest-bugfix | VLM ViT 缓存穿透与动态 resize_ratio/use_anyres 导致的不一致
- **来源**: Agent 推断与诊断会话上下文 (vlm_0519_092103_2450_verify_cache_miss_magnitude_bs128.log)
- **提取点 1**: 确定了导致 100% Cache Miss 的根本原因并非单纯的文件读写延迟，而是 `VlmDialogProcessor` 在计算 hash 时引入了基于图像分辨率动态波动的 `resize_ratio` 和 `use_anyres` 参数，使 `CityHash64` 失效。
- **提取点 2**: 明确了通过在 Actor 端 (`template.py`) 直接实例化并调用同款 `VlmDialogProcessor` 来严格提取哈希值，从而实现数学层面上的双端 100% 缓存一致性。
- **提取点 3**: 修改了缓存下发策略，废弃了手动拼凑 `use_anyres` 后缀并模拟 Hash 的做法，彻底解决了依赖硬编码导致的高频 GLOBAL MISS，同时兼容单/多图。

## [2026-05-09] ingest-bugfix | 宿主机 OOM 与 SYS 物理内存持续增长 (glibc malloc arena 碎片化)
- **来源**: Agent 推断与诊断会话上下文 (vlm_0508_190211.log)
- **提取点 1**: 确定了导致 150GB+ 物理内存黑洞的主因是 glibc 在 33+ 个并发 Python 进程下产生的 malloc arena 碎片化。
- **提取点 2**: 明确了通过设置 `MALLOC_ARENA_MAX=2` 限制多线程内存池扩张，从根本上压制 C 运行时内存冗余的解决方案。
- **提取点 3**: 总结了清理冗余引用 (`clear_stale_entries` 与 `del mb`) 以及砍掉过度并发的后台进程 (`SERVER_PROCS=16`) 的综合排雷行动。

## [2026-05-08] ingest-bugfix | PyTorch to_empty() 精度丢失与 libc 碎片化泄漏连环坑
- **来源**: Agent 推断与诊断会话上下文 (vlm_0508_190211.log)
- **提取点 1**: 确定了 `to('cpu')` 及模型重实例化在 CPU 上引发的 2GB/step 的 `libc` Arena 碎片化硬泄露问题，这会引发 Host 端的 OOM。
- **提取点 2**: 指出了 PyTorch 的 `load_state_dict` 机制会隐式跳过 `persistent=False` 的 buffer（如 ViT 的 `inv_freq`），在使用 `to_empty` 时会导致模型特征陷入完全的未初始化内存乱码状态，引起 RL 的 `logprobs_diff` 发散。
- **提取点 3**: 提炼了零 CPU 内存开辟 (`to('meta')` + `to_empty`) 配合通过 `named_buffers()` 进行底层强行内存覆盖来达成既不泄漏也不丢精度的最终修复范式。

## [2026-05-06] ingest-bugfix | empty_virt_addr_cache 导致 NPU 物理显存泄露引发 OOM
- **来源**: Agent 推断与诊断会话上下文 (vlm_0506_201101.log, oom_leak_0429_2237.md)
- **提取点 1**: 确定了在开启 `expandable_segments` 特性后，`empty_virt_addr_cache` 仅解绑虚拟地址而不释放物理块到系统底层的特性机制。
- **提取点 2**: 指出了多进程架构下（Rollout EngineWorker 与 ActorWorker），仅使用 `empty_virt_addr_cache` 会导致跨进程显存死锁并引发 ActorWorker OOM 的根因。
- **提取点 3**: 提炼了在代码底层追加 `empty_cache()` 以强制清空进程内部 PyTorch 物理缓存池从而交还驱动层的终极修复方案。

## [2026-04-22] ingest-fact | VLM 2B5 VIT与LLM的混合部署架构约束
- **来源**: Agent 推断与诊断会话上下文 (vlm_0422_142434.log / srv_dp16ep16.sh)
- **提取点 1**: 确定了主引擎 (LLM) 和伴随引擎 (ViT Encoder) 并发架构与显存物理隔离机制。
- **提取点 2**: 明确了架构只能支持 16 DP/16 EP 并行度的 NPU 硬件资源限制。
- **提取点 3**: 解析了 Unix Domain Socket 在异构进程间通讯的重要性及 veturborpc 代理关联。

## [2026-04-16] lint | health check
- **扫描**: 32 个页面 (含根目录项与模板)
- **发现**: 26 个问题 (18 死链, 7 交叉引用不对称, 1 Frontmatter缺失)
- **自动修复**: 7 个问题 (修复全部 7 个交叉引用不对称环节，强化了精度排查指南间的网状连接)
- **待人工处理**: 18 个死链（集中于 `04_frameworks` 和 `01_operators` 目录尚未建立实际内容文件的规划分类索引节点），`README.md` 缺少元数据块。


- **来源**: `raw/docs/rl_precision_case.pdf`
- **提取点 1**: 提取并归档了全视角的精度指标含义（从 `entropy` 坍缩到 `clip_ratio` 拉扯）。
- **提取点 2**: 提炼出严格控制确定性的黄金跑图 Checklist (屏蔽 Shuffle，指定 seed_all)。
- **提取点 3**: 建立了标准化五阶段问题截断防泄漏流水线追踪体系（Scale Down -> Skip Rollout 定界）。
- **提取点 4**: 单独梳理极其隐秘危险的“训推并发 Off-Policy”根因与纠偏方法，以及专用于多流算子级探查的 `npu_sanitizer` 激活技巧。

## [2026-04-16] lint | health check
- **扫描**: 22 个文件 (21 wiki 页面 + index.md)
- **发现**: 10 个问题 (6 死链, 2 交叉引用不对称, 1 Frontmatter缺失, 1 潜在缺页)
- **自动修复**: 3 个问题 (修复 2 个交叉引用不对称，补全 1 个 Frontmatter)
- **待人工处理**: 6 个死链与 1 个缺失页面，建议日后创建归档页面或作为 Todo。

## [2026-04-16] ingest-precision | 批量排查并吸收各类强化学习模型对齐偏差与精度溢出经验 (共 9 篇)
- **来源**: `raw/docs/rl_precision_case.pdf`
- **提取点 1**: `tokenizer_config` 与 `RMSNorm_eps` 缺漏引起的 Reward 分叉。
- **提取点 2**: VeRL 分布式调度以及 `moe_shared_expert_overlap` 并发时序导致的多发性梯度爆炸与踩踏错乱。
- **提取点 3**: vLLM 驱逐分叉、NPU 硬件级异构随机数生成等底层长尾缺陷引发的推理发散。
- **提取点 4**: `dummy` 加载模式下、NZ 维度重排引起的严重 Off-Policy 行为偏移以及 Tensordict 的异步脏指针。
## [2026-04-14] ingest | CANN aclnnGather 算子零长维报错与规避
## [2026-04-12] ingest | Companion ViT 启动死锁与 EncodeRejected 双根因修复

# Log (操作日志)

所有由 AI Agent 执行的操作（Ingest / Query / Lint）均按时间倒序记录在此。
格式规范：`## [YYYY-MM-DD] <operation> | <title>`，支持 `grep "^## \[" log.md | tail -5` 快速检索。

---

## [2026-05-27] ingest-tuning | EP 零冗余权重同步与 Resharding 性能优化
- **来源**: 诊断会话上下文及 5-step 测试日志 (vlm_0527_142116_2739_verify_eptrans_bs128.log)
- **提取点 1**: 确定了 16EP NPU 多卡多模态强化学习训练大 Step 更新权重时的通信与显存瓶颈为 MoE 专家权重的全量 Broadcast。
- **提取点 2**: 明确了通过 PyTorch 原生 `dist.scatter` 进行零冗余同步（ZeroSync），以及基于共享内存（SHM）“先合后分”以动态适配 `train_ep != infer_ep` 的自适应 Resharding 优化方案。
- **提取点 3**: 提炼出开启 `MAAS_XLLM_EP_ZERO_REDUNDANT_SYNC=1` 的调优步骤，实测在 bs=128 下权重同步平均耗时缩短 1.86秒（3.36%），稳态单步耗时缩短 6.65秒（11.26%），并将数据接收缓冲区压缩至 1/16，彻底消除了权重同步瞬时显存分配引发的连环 OOM。

## [2026-05-26] ingest-precision | VLM 2.5B RL logprobs_diff 长线漂移精度对齐
- **来源**: 诊断会话上下文及调试计划日志 (logpdiff_drift_debug_plan.md)
- **提取点 1**: 确定了长线训练中训推一致性 `logprobs_diff` 漂移的主要根因在于 rollout 侧 KV Cache/Prefix Cache 的跨请求污染，它无视了环境的禁用设置而被悄悄打开并复用。
- **提取点 2**: 明确了次要主因和误差放大器为 `thinking_parser` 缺失强制前缀约束，导致模型策略滑向 no-think / 乱码前缀，超短不规则文本极易放大打分噪声。
- **提取点 3**: 提炼出消除 prefix cache 请求级覆盖并锁死 `cached_length` 恒为 0，同时在 `run.sh` 中显式硬配置 thinking_parser 强制 `<think>` prefill 的对齐修复方案。在 124 step 长跑下 diff 稳定在 0.02x 健康水平。

## [2026-05-20] ingest-bugfix | xLLM 并发压测下 EncoderResultCache 驱逐触发 AssertionError
- **来源**: Client 并发 stress 压测与服务端日志 (dp16ep16_srv_*.log)
- **提取点 1**: 确定了在高并发压测下，Eviction 机制由于访问已被 `finish_query` 清空了 `multi_modal_data` 的 `ImageEncoderQuery` 的 `mm_token_length` 与 `mm_data_hash_id` 属性，导致触发 `AssertionError` 崩溃。
- **提取点 2**: 明确了通过在创建时持久化 `token_len` 和 `hash_id` 属性，并在 `multi_modal_data` 被清空后回退使用缓存属性，从而实现安全安全的 Eviction，打通了并发稳定性。

## [2026-05-19] ingest-bugfix | VLM ViT 缓存穿透与跨边界 Hash 不一致
- **来源**: Agent 推断与诊断会话上下文 (vlm_0519_172215_2450_verify_cache_miss_magnitude_bs2.log)
- **提取点 1**: 确定了导致 ViT 缓存部分穿透 (Actor 报 `GLOBAL MISS`) 的根因是跨边界的 Hash 标尺不一致。Rollout (xLLM) 生成并存入缓存的是请求 ID 作为 CityHash64，而 Actor 在重算 Hash 时生成了不同的长整型 ID，导致去 `dev/shm` 查询失败。
- **提取点 2**: 明确了通过在 Actor 端 (`template.py`) 截获 `VlmDialogProcessor` 生成的 `image_hashes[0]`，并通过 `image_raw_hashes` 将其透传至 `_inject_vit_cache` 来彻底打通两端 Hash 锁的修正方案。
- **提取点 3**: 修改了 Rollout `xpu_inferencer.py` 获取缓存 Key 的逻辑，使其优先通过 `gen_ctx.request_ids[0]` 读取 Actor 对齐好的 `CityHash64`，实现了稳定的 `GLOBAL HIT Bypass` 效果。

## [2026-05-18] ingest-bugfix | VLM ViT 缓存穿透与 CityHash 跨端不对齐导致的 100% Cache Miss
- **来源**: Agent 推断与诊断会话上下文 (vlm_0518_223521_2450_verify_cache_miss_magnitude_bs2.log)
- **提取点 1**: 确定了导致 ViT 缓存 100% 穿透的根因是跨进程哈希算法不匹配，Rollout 使用 19位 `CityHash64` 而 Actor 默认使用了 39位 `CityHash128`。
- **提取点 2**: 指出了多进程缓存未命中不仅带来冗余计算，其重算耗时差异会引发 FSDP `AllGather` 超时死锁，且软哈希兜底会引入 `1 ULP` 精度底噪干扰 `logpdiff`。
- **提取点 3**: 总结了通过在 `template.py` 中绕过默认哈希逻辑，精确复刻 Rollout 的 `CityHash64` 公式，并将正确哈希列表沿 Batch 透传至 `actor.py` 内部展平消费，最终达成 100% 精确命中的终极修复方案。

## [2026-05-16] ingest-bugfix | VLM RL 训练中 thinking_parser 缺失导致 logpdiff 极端 Spike (0.3+)
- **来源**: Agent 推断与诊断会话上下文 (vlm_0516_113330_229_nothink_data_replay_bs2.log)
- **提取点 1**: 确定了 `logprobs_diff` 在极短回复且没有 `<think>` prefill 时会出现极端放大的根因：Rollout 和 Actor 的 Attention 在超短前向传播中存在严重结构分布发散。
- **提取点 2**: 指出了 xLLM 引擎的 `CustomModeReasoningParser` 因配置为空而被禁用的级联失效过程，并在 `run.sh` 中强行注入开启配置（`enabled=True`, `prefix='<think>'`）。
- **提取点 3**: 提炼了规避 RL Trajectory 引擎将 base64 图片替换为 `..hidden..` 机制的方法，通过开发专用脚本直接从原 `parquet` 提取数据以解决数据重放 DataLoader discard 报错问题。

## [2026-04-27] ingest-fact | Fact: VLM 2.5B RL NPU Rollout 阶段的真实耗时约束
- **来源**: 用户痛点反馈及端到端耗时日志 (`outputs/logs/vlm_bs_128_0426_203707.log`)
- **提取点 1**: 提取并归档了 `bsz=128` 并且 `generation_n=8` 时产生 1024 个请求的长序列 Rollout，其物理耗时约为 54 分钟（总体 Step1 耗时约 60 分钟），严禁将其与 ST 测试混为一谈导致错误预估。
- **提取点 2**: 明确了系统架构与调度在不发生 OOM 的健康状态下，计算密集型的等待时间是合理的。
- **提取点 3**: 确立了在端到端验证时，不能仅仅通过请求堆积速度臆测完成时间，必须以日志 `global_step=1` 或 `train/timing/data` 指标为唯一衡量标准的铁律。

## [2026-04-24] lint | health check
- **扫描**: 28 个 Wiki 页面 (包含分类目录)
- **发现**: 18 个死链/缺页，未发现孤立页面及 Frontmatter 缺失
- **自动修复**: 2 个 (补充了缺失的 `wiki/05_fact/index` 页面，剔除了内部脚本误报)
- **待人工处理**: 16 个死链。建议优先为高频引用的 `vllm_npu` 和 `overflow_handling` 创建事实与调优经验页。

## [2026-04-24] ingest-bugfix | OOM 导致 MoeDistributeDispatchV2 算子死锁与集群崩溃
- **来源**: 诊断会话上下文及报错日志 (`vlm_bs_16_0423_222341.log`, `plog.err`)
- **提取点 1**: 追踪到因 Rollout 阶段高并发导致的单卡物理显存分配失败，引发算子级死锁。通过比对 `plog` 首个 OOM (23:34) 与应用层最终退出 (23:52) 的 18 分钟时间差，印证了算子挂起后触达默认超时上限的连环崩溃因果。
- **提取点 2**: 提炼了减半 batch_size 以降低总负载，并在 PyTorch 层开启 `expandable_segments:True` 缓解碎片化的有效手段。
- **提取点 3**: 澄清了算子死锁仅为 OOM 的表象与下游影响，根本原因是共用物理 NPU 的分时复用架构。

## [2026-04-22] ingest-bugfix | VIT 接入经验总结 (Companion RPC 连接失败)
- **来源**: 诊断会话上下文及报错日志
- **提取点 1**: 追踪到因环境变量丢失导致 RPC 将 unix 错误解析为 TCP 且带有端口号 `:0` 的报错逻辑。
- **提取点 2**: 提炼了针对 `veturborpc` Proxy 的正确映射方案。
- **提取点 3**: 提炼了在 ark server 中回填继承 `MAAS_MODEL_DIR` 的解决路径。

## [2026-04-21] lint | health check
- **扫描**: 31 个页面 (包含所有分类目录与模板)
- **发现**: 14 个死链 (大抵为早期规划好的未来分类索引节点或暂未成文的主题), 3 对交叉引用不对称
- **自动修复**: 3 个问题 (补全了 `vlm_rl_actor_rope_logprobs_diff.md` 及 `vlm_2b5_rl_rollout_quantization.md` 相关的双向反演引用链接)
- **待人工处理**: 14 个待建设页面 (如 `vllm_npu.md`, `xllm_pydantic_mapping.md` 等占位符)

## [2026-04-21] ingest-fact | VLM 2.5B RL 低精度 Rollout 量化实现 (D_W8A8C8)
- **来源**: Agent 推断与底座代码解析 (`linear_dy_w8a8.py` 和 `quant_conf.py`)
- **提取点 1**: 确定了系统采用 SmoothQuant 加上 Dynamic W8A8 (D_W8A8C8) 的架构设计。
- **提取点 2**: 解析了权重 (Weight) 是离线静态且 Per-Channel 量化的。
- **提取点 3**: 解析了激活 (Activation) 是包含静态平滑因子预处理的在线动态量化，且提取极值粒度为 Per-Token。
- **提取点 4**: 补全了底层利用 `xpu_ops.smooth_quant` 现场换算与截断的核心代码实现。

## [2026-04-21] ingest-precision | VLM RL 长序列 RoPE 偏移导致 logprobs_diff 发散 (400x vs 20x)
- **来源**: Agent 推理会话及 `2b5_llm_0.1_logpdiff.md`
- **提取点 1**: 确定了 `logprobs_diff` 在长序列上误差飙升的规律，直接定位到底层物理位移的 RoPE 放缩误差。
- **提取点 2**: 揭示了 `ModelSpec` 隐式优先加载 `cruise_cli.yaml` 导致 `rope_scale=400` 残留的幽灵架构坑。
- **提取点 3**: 提炼出在不破坏 Actor (BF16) 训练回传机制的前提下，使用 Python 热补丁外科手术式改写 NPU 远程参数的设计方案。

## [2026-04-12] ingest-fact | VLM 2B5 推理服务化部署黄金配置归档
- **来源**: `srv_dp16ep16.sh` 完整环境变量 + `xllm_client_vlm.sh` 3 轮 16 并发压测通过记录
- **提取点 1**: 锁定黄金版本 Commit ID 三元组（主仓库 `7e680632` / xllm `2ed41d27` / xpu_gpt `82991346`），供后续回退对照。
- **提取点 2**: 梳理 LLM 主引擎（EP16/TP1/W8A8）和 Companion ViT 引擎（16 DP/同步/frozen）的完整并行度配置。
- **提取点 3**: 详细记录 gRPC + unix socket 通信协议的正确配置组合，标注 3 类致命错误配置及其后果。
- **提取点 4**: 归纳服务就绪判定标准和客户端验证流程。

## [2026-04-12] init | 增加 ingest-fact 工作流
- **来源**: 用户需求
- **提取点 1**: 增加了 `ingest-fact.md` 以用于归档系统架构、设计约束等纯事实类知识。
- **提取点 2**: 创建了配套的 `fact_template.md` 模板。
- **提取点 3**: 更新了 `index.md` 提供入口及事实类知识分类。

## [2026-04-12] ingest | VLM Companion Encoder gRPC 路由死锁与地址错配
- **来源**: 测试会话日志 (`srv_dp16ep16.sh` 及 `xllm_client_vlm.sh`)
- **提取点 1**: 剖析了因 NPU 下 Fork 环境限制导致 `veturborpc` 获取不到套接字并引发 20004 错误的死锁本质。
- **提取点 2**: 完整梳理了将 Companion Encoder 切换至 `grpc` 之后发生的地址漂移与路由表格式错配冲突。
- **提取点 3**: 记录了通过对齐服务端(`driver_proxy`)与客户端(`routing_table`)关于 `unix` Scheme 地址拼接格式来彻底根除 `EncodeRejected` 的架构层修复手法。

## [2026-04-11] ingest | xLLM 环境映射机制与 veturborpc 拦截
- **来源**: 本地推演 (`srv_dp16ep16.sh` 及日志)
- **提取点 1**: 追踪并记录了 `veturborpc` 报错的根本原因是单 rank 的 Companion 服务隐式继承了 Launcher 的全局 RPC 配置。
- **提取点 2**: 明确了利用 `XLLM_ENCODER_METHOD` 而非 `REMOTE_EXECUTOR_METHOD` 来绕过 `InferencerConfig` 强校验的方法。

## [2026-04-11] lint | health check
- **扫描**: 6 wiki 页面 + index.md, 共 7 项检查
- **发现**: 15 个问题 (8 死链/缺页, 2 交叉引用不对称, 5 缺 frontmatter)
- **自动修复**: 7 个 (5 index 页补 frontmatter, 1 占位死链删除, 1 交叉引用修复)
- **待人工**: 8 个缺页 (规划型链接，待日后 Ingest 填充)

## [2026-04-11] ingest | VLM RL logprobs_diff 发散根因分析
- **来源**: 本地工作汇报 (`vlm_rl_root_cause_analysis.md`)
- **提取点 1**: 定位因推理引擎底层的防错篡改，导致 RL 流程中特殊 token `-100` 全部变成 `1` 的幽灵 Bug。
- **提取点 2**: 记录下利用 `image_token_indices` 指纹定点打补丁，恢复 `Actor` 图像感知特征的手段。
- **提取点 3**: 记录了 `logprobs_diff` 从 `0.58` 断崖下降恢复到 `0.02` 以满足多模态强化学习的验收标准。

## [2026-04-11] init | 初始架构构建
- **提取点 1**: 构建项目核心目录结构 (`wiki/`, `raw/`, `templates/`)。
- **提取点 2**: 初始化 `.antigravityrules` 角色与工作流指令。
- **提取点 3**: 建立 `index.md` 全局知识图谱入口。

## [2026-11-17] migrate | ascend-llm-wiki 整体迁入
- **[create]** `wiki/06_ascend_stack/` — 原 D:\codes\dj-oom\ascend-llm-wiki 全部 28 页（architecture/concepts/components/operations/references/troubleshooting）整体迁入，保留原子目录与 wikilink
- **[create]** `raw/docs/2026-11-17-950dt-dayu-64-128card.md` — 大禹 64/128 卡 proposal 源摘要（受限分发）
- **[create]** `wiki/06_ascend_stack/_CONVENTIONS_ascend-llm-wiki.md` — 原库 CLAUDE.md 规范留档
- **[note]** 原 ingest-ascend-llm-wiki skill 同步移除；查询/巡检改用 ingest-ai-infra-wiki / query-ai-infra-wiki / lint-ai-infra-wiki

## [2026-11-17] lint | health check
- 检查 84 个 wiki 页面：死链 17（均为存量遗留，06_ascend_stack 迁移页零死链）、孤立页 15（已将 5 个 ascend 孤立页挂入根 index，剩 10 个存量）、陈旧页 67（>90 天，存量，建议后续复审）、frontmatter 缺失已自动补齐 26 个迁移页（last_updated/source）
- 缺页候选（被引用未创建）：alignment_tools、custom_operators、hccl_optimization、mapping_table、megatron_npu、memory_management、overflow_handling、vllm_npu、logpdiff_drift、xllm_engine_scheduling、load_state_dict_persistent_false、memory_leak_libc_pytorch、ray_tuning、veturborpc_unix_socket、xllm_pydantic_mapping
