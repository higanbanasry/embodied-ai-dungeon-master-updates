# 进展与后续 / Progress and Next Steps

[中文](#中文) · [English](#english)

状态日期 / Status date: `2026-12-19`。本页是公开进展导航，不是新的工程授权、固定日期承诺或实体安全放行。

## 中文

### 已有进展

| 领域 | 有记录的进展 | 不能由此推出 |
|---|---|---|
| 规则/软件 | 早期 Arena 状态与 Referee 软件基线有离线证据；W13 多卡五阶段软件链到 `state_version=16` | 完整 Arena 规则、当前 R12 源码或物理结算已全部公开/验收 |
| 数字界面 | W13 Headless HTML 有阶段捕获；W14 R12 私有工程的 Unity 全局 PlayMode 有同版收据 | 相机、语音或机器人实机链已通过 |
| 双机/原生接口 | W14 有只读序列和 HostPort/result_reader 候选合同；W15 动作前 Permit 路径对账有收据 | 原生结果生产链、现场标定和动作后验证已齐备 |
| 现场实体动作 | W15 用户确认实体单张 DRAW 已在现场完成 | 同一动作的完整独立机器回执、连续三卡或实体整局已验收 |
| 实体 DRAW 补充闭合 | W16 有单张 DRAW 的动作日志、取放高度、后验与独立 reader 文件记录 | 原始 reader 的 UNKNOWN 保留；PLAY/DISCARD 和完整实体整局仍未通过 |
| 顶部可见身份 | W17 CARDS_01/02 各有 12/12 预期 Tag 通过标签几何检查 | 可见 Tag 不等于毫米标定、合法游戏事件或物理可达性 |
| 多模态与实体 | W17 有本地 ASR、软件游戏接受和 TTS 闭环，以及两次操作员接受的固定槽位 DRAW | 软件意图未与同一物理 task 绑定；两次 DRAW 不是完整多卡流程 |
| 数字双场景 | W18 记录 47 命令、246 事件、492 HTML/Unity ACK 与重启恢复 | 这是数字运行，不是机械臂或完整实体回合 |
| P1 自动取放 | W18 记录 Tag 283 从 `A3→A2` 一次自动化取放，并附 28.9 s 无音轨视频 | 不代表全部牌区、实体 PLAY/DISCARD、正式七区 Referee 或完整游戏 |
| 顺序数字与真实声学 | W19 记录顺序两幕数字 74 actions/75 Unity ACK，以及真实声学两轮 8 ticks/6 Unity ACK | 两类都是数字/声学软件证据，且 `physical_io=false` |
| 激活标定与三人实体卡牌回合 | W19 记录统一 v3 标定和 26/26 IK 审计；P1/P2/P3 有界实体卡牌动作均有记录，P2/P3 目标后验通过 | P1 原目标误差 13.735 mm 后由操作员接受但原失败保留；不是无失败连续完整游戏 |
| 预录演示与成片 | W19 有 P1/P2 两段预录物理阶段和 88.2 s 拼接演示，原首帧后验失败与 D435/复拍复核均保留 | `live_asr=false`、`live_llm_inference=false`；两段拼接不是实时全链路或完整两幕运行 |
| 低时延优化 | W19 离线将融合输入压缩 42.8% 并通过 63 项相关测试，增加低时延模型与本地快路径 | 设备重接后的真实端到端延迟尚未复测 |

### 当前下一步

1. **完整两幕连续实体流程：**把当前有界的 P1/P2/P3 卡牌回合和预录 P1/P2 阶段，扩展到 SC01→SC02、连续多轮和全部非卡实体动作，同时保留每步 task/epoch/后验。
2. **从预录回到正常实时流程：**重新接入设备后，以正常 ASR→顶部视觉→融合→游戏→机械臂入口执行长局；预录工具继续用于展示，不作为实时推理证明。
3. **真实时延与安全恢复：**测量优化后的真实 ASR/LLM/相机/机械臂延迟，并验证停止、确认继续、低置信度、目标丢失和失败不重放。
4. **完整两幕实体验收：**数字、声学、视觉、角色语音和物理动作在同一有界场景内联合验收后，再更新完整 Demo/最终产品包状态。
5. **双仓维护：**后续按用户要求继续同时更新私有归档和本展示仓库；W19 在周结束前仍为进行中，后续新证据不能回填为当前结果。

优先看 [W19 进行中记录](reports/W19_2026-12-15_2026-12-21.md)、[新版无音轨演示](media/demo-W19-20261219/DEMO_FULL_01_02_NO_AUDIO.mp4) 与 [证据](evidence/weekly/W19_2026-12-15/README.md)，再读 [W18](reports/W18_2026-12-07_2026-12-14.md)、[W17](reports/W17_2026-11-30_2026-12-06.md) 和 [W16](reports/W16_2026-11-23_2026-11-29.md)。历史周次不能改写为更晚结果。

## English

This page is a public navigation aid, not a new engineering authorization, fixed-date promise, or physical safety release.

### Evidenced progress

| Area | Recorded progress | Does **not** imply |
|---|---|---|
| Rules/software | An earlier Arena state/Referee baseline has offline evidence; W13's five-stage multi-card software flow reached `state_version=16` | All Arena rules, current R12 source, or physical adjudication are published/accepted |
| Digital interface | W13 captured Headless HTML stages; W14 has same-version global Unity PlayMode receipts from the private R12 product | Camera, speech, or physical robot flow passed |
| Dual-host/native interface | W14 has a read-only sequence and candidate HostPort/result_reader contracts; W15 has a pre-action Permit-path reconciliation receipt | Native result production, measured site calibration, or post-action verification is complete |
| Physical action | In W15, the user confirmed that a physical single-card DRAW was completed on site | The same action has a full independent machine receipt, or continuous three-card/full-game acceptance |
| Supplemental DRAW closeout | W16 records an action log, contact heights, posterior observations, and an independent result_reader file for one DRAW | The raw reader `UNKNOWN` remains; PLAY/DISCARD and a full physical game remain unproven |
| Visible tag identity | W17 CARDS_01/02 each detected all 12 expected tags under tag/layout review | Tag visibility is not millimetre calibration, a legal game event, or physical reachability |
| Multimodal and physical | W17 records a local ASR/software game/TTS loop and two operator-accepted fixed-slot DRAWs | Software intent is not bound to the same physical task; two DRAWs are not a complete multi-card flow |
| Digital two scenes | W18 records 47 commands, 246 events, 492 HTML/Unity ACKs, and restart recovery | This is digital software evidence, not a robot action or full physical round |
| Automated P1 transfer | W18 records one `A3→A2` Tag 283 physical transfer with a 28.9 s no-audio demo | It does not prove every zone, physical PLAY/DISCARD, formal seven-zone Referee acceptance, or a full game |
| Ordered digital and real acoustic flow | W19 records ordered two-scene digital 74 actions/75 Unity ACKs and acoustic two rounds 8 ticks/6 Unity ACKs | Both are digital/acoustic software evidence, not physical execution (`physical_io=false`) |
| Active calibration and physical card round | W19 records unified v3 calibration and 26/26 IK audit; bounded P1/P2/P3 physical card actions are recorded | P1 target failure at 13.735 mm was operator-accepted without erasing the failure; this is not a full two-scene game |
| Prepared demo | W19 has two prepared physical stages and an 88.2 s concatenated demo while preserving immediate post-check misses and recaptures | `live_asr=false`, `live_llm_inference=false`; concatenated segments are not a real-time full-run proof |
| Low-latency work | W19 cuts fusion input 42.8% offline and passes 63 relevant tests; adds a lower-latency model and local fast path | Hardware end-to-end latency after reconnection has not been retested |

### Current next steps

1. **Complete two-scene physical flow:** Extend the bounded P1/P2/P3 card round and prepared demo across SC01→SC02 and continuous non-card actions with per-step task/epoch/post-check evidence.
2. **Return to the normal live flow:** After reconnecting devices, run the normal ASR→top-camera→fusion→game→robot route for long play; keep the prepared tool as a demo only.
3. **Latency and recovery:** Benchmark the optimized real ASR/LLM/camera/robot path and test stop, continue, low confidence, lost targets, and no-replay failure handling.
4. **Final physical acceptance:** Assess a complete two-scene physical Demo only after digital, acoustic, vision, voice, and physical gates close together.
5. **Dual-repository maintenance:** Continue synchronizing both repositories on user request. W19 remains in progress until its week closes; later evidence must not be backdated.

See the [W19 in-progress report](reports/W19_2026-12-15_2026-12-21.en.md), [latest no-audio demo](media/demo-W19-20261219/DEMO_FULL_01_02_NO_AUDIO.mp4), and [evidence summary](evidence/weekly/W19_2026-12-15/README.en.md), followed by historical [W18](reports/W18_2026-12-07_2026-12-14.en.md), [W17](reports/W17_2026-11-30_2026-12-06.en.md), and [W16](reports/W16_2026-11-23_2026-11-29.en.md). Older weeks are snapshots at their dates and must not be rewritten as if later results happened earlier.
