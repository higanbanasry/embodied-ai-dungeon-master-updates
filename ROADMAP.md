# 进展与后续 / Progress and Next Steps

[中文](#中文) · [English](#english)

状态日期 / Status date: `2026-12-14`。本页是公开进展导航，不是新的工程授权、固定日期承诺或实体安全放行。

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

### 当前下一步

1. **实体 PLAY/DISCARD：**在 W17 当前固定槽位和顶部视觉版本上，取得动作回执、动作后观察与操作员确认；不能把 DRAW 的结果外推。
2. **七区 Referee 接入：**把真实牌区、槽位和 Tag 身份接入规则适配器；仅拥有 Tag 识别结果不足以更新权威状态。
3. **多模态→同一物理 task：**验证一次真实语音/游戏意图如何与同一 task 的物理结果相互引用；不让 LLM 直接派发设备动作。
4. **连续三卡与完整演示：**在三类动作和连续业务流程分别有证据后，才检查完整实体 Demo。当前门表为 `full_demo_ready=false`。
5. **双仓维护：**后续按用户要求继续同时更新私有归档和本展示仓库；W18 在周结束前仍为进行中，后续新证据不能回填为当前结果。

优先看 [W18 进行中记录](reports/W18_2026-12-07_2026-12-14.md)、[无音轨演示](media/demo-W18-2026-12-14/P1_A3_TO_A2_DEMO_20261214_NO_AUDIO.mp4) 与 [证据](evidence/weekly/W18_2026-12-07/README.md)，再读 [W17](reports/W17_2026-11-30_2026-12-06.md) 和 [W16](reports/W16_2026-11-23_2026-11-29.md)。W13–W17 是各周时间截面，不能把更晚结果回写成当时已完成。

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

### Current next steps

1. **Physical PLAY/DISCARD:** Use the current W17 fixed-slot and top-vision version to obtain action receipts, post-action observations, and operator confirmation. Do not extrapolate a DRAW result.
2. **Seven-zone Referee binding:** Map real zones, slots, and tag identities into the rules adapter. Tag observations alone must not change authoritative state.
3. **Multimodal-to-physical task:** Verify how one real speech/game intent references the same physical task outcome. Do not grant the language model direct device authority.
4. **Continuous three cards and full demo:** Only assess a complete physical demo after separate PLAY/DISCARD and continuous-flow evidence. The current gate is `full_demo_ready=false`.
5. **Dual-repository maintenance:** On user-requested updates, continue synchronizing the private archive and this public showcase. W18 remains in progress until its week closes; later findings must not be backdated into older reports.

See the [W18 in-progress report](reports/W18_2026-12-07_2026-12-14.en.md), [no-audio demo](media/demo-W18-2026-12-14/P1_A3_TO_A2_DEMO_20261214_NO_AUDIO.mp4), and [evidence summary](evidence/weekly/W18_2026-12-07/README.en.md), followed by [W17](reports/W17_2026-11-30_2026-12-06.en.md) and [W16](reports/W16_2026-11-23_2026-11-29.en.md). W13–W17 are snapshots at their own dates and must not be rewritten as if later results happened earlier.
