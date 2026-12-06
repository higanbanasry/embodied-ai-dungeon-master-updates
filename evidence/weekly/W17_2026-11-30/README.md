# W17 公开证据摘要（进行中，更新至 2026-12-06）

本页是当前私有工程记录的脱敏摘录；不是对物理动作、相机标定或完整游戏的额外测试。来源标识是未公开原件的工作区相对名，SHA-256 用于持有原件者核对。原始卡牌照片、音频、设备日志、控制器文件及产品源码均未上传。W17 尚未结束，本页不是周末验收。

| ID | 原件来源标识（未公开） | 原件 SHA-256 | 可公开的结论与限制 |
|---|---|---|---|
| E086 | `evidence/r12-top-camera-binding-20261206/LABEL_REVIEW_CARDS_01.json` | `dd6d09cad2750f3b60e036730ddfe6cf898178bb` | CARDS_01 真实顶部帧检出 12/12 预期 Tag，无缺失、重复、类别冲突与卡牌重叠；状态 `MACHINE_REVIEW_PASS_READY_FOR_SESSION_SPLIT`。它只证明 Tag-only 可见状态，不证明 Referee 接收或动作成功。括号内是私有 Git blob 身份，不是 SHA-256。 |
| E087 | `evidence/r12-top-capture-CARDS_02_CORRECT-20261206/LABEL_REVIEW.json` | `a3c0de0e44e4107d64f95aec57da75e8b7e93481` | CARDS_02 修正帧检出 12/12 预期 Tag（112–123），无重复/缺失；最大布局残差 `2.453808 mm`、平均 `0.415277 mm`。`yolo_real_performance_claim_allowed=false`；不是正式七区原子 Referee 事件。 |
| E088 | `evidence/r12-local-asr-production-smoke-20261206/SUMMARY.json` | `a8c295fcada033c86977b174b1b518a0485f5bb6` | 本地 `faster-whisper small` 对真实 EMEET 音频识别“查询场况”，置信度 `0.9759296361`；`cloud_call=false`、`physical_io=false`、`motion_calls=0`。只证明该短音频/生产路由。 |
| E089 | `evidence/r12-live-local-asr-deepseek-game-tts-20261206/SUMMARY.json` | `c9dea9d451f81188f781ba8a60967b78b5b16dc2` | TTS→本地 ASR→真实 DeepSeek→游戏接受 `WAIT`→TTS 播放的软件链通过，`state_version 0→1`；`llm_cloud_call=true`、`robot_motion_calls=0`、`physical_io=false`、`permit_created=false`。不能证明说话人归属或实体游戏。 |
| E090 | `evidence/fixed-slot-s11-to-s19-20261206/EXECUTION_RECEIPT.json`；`OPERATOR_ACCEPTANCE.json` | `12c2253d029f2349cb85ffc6db5be99fa44e0a06` | 任务 `fixed-v1-s11-s19-20261206-102117-feb3fd` 有 HTTP 成功回执，8 次运动/3 次吸盘，最终吸盘 OFF；操作员确认“取放没有问题”。控制器状态仍 `FIXED_SLOT_SEQUENCE_COMPLETE_UNVERIFIED`，不是完整游戏或 Referee 提交。 |
| E091 | `evidence/fixed-slot-s12-to-s20-20261206/EXECUTION_RECEIPT.json`；`OPERATOR_ACCEPTANCE.json` | `711c71d842bde90a95c920f8ac60eb5a8100a6a7` | 任务 `fixed-v1-s12-s20-20261206-103151-d4a457` 有 8 次运动/3 次吸盘和 HTTP 回执；操作员确认两张卡位于 S19/S20、误差可接受。控制器仍为 `COMPLETE_UNVERIFIED`；PLAY/DISCARD 未执行。 |
| E092 | `evidence/r3-g4-unity-current-head-20261205/UNITY_FULL_GAME_PLAYMODE_RUN_RECEIPT.json` | `cb02cd92cdaedf547d8719aca5f113a1ca8487cc` | 当前 Unity 工程 PlayMode `Passed`（1/0/0），`physical_io=false`、`ubuntu_connected=false`、`permit_created=false`、Referee commit 0。软件回放不等于实体集成。括号内为私有 Git blob 身份。 |
| E093 | `deliveries/R3/GATE_STATUS.json` | `9fca5849e15616221cd95d4eaacff4df77937329` | G0/G2/G4/G5 有当前软件/只读就绪；G6 为 `APRILTAG_TAG_ONLY_PRIMARY_ACTIVE_REFEREE_ADAPTER_PENDING`；G7 为 `...MULTIMODAL_BINDING_INCOMPLETE`；G8 为 `BLOCKED_TWO_DRAWS_VERIFIED_PLAY_DISCARD_PENDING`，`full_demo_ready=false`。括号内为私有 Git blob 身份。 |

## 分级说明

- E086–E087 为真实帧上的 AprilTag/标签几何复核，不等于 YOLO 类别成功、毫米抓取坐标或游戏规则状态通过。
- E088–E089 为真实音频与软件游戏服务证据；含真实云端 LLM 调用，但未绑定实体动作，也不保存 API Key。
- E090–E091 为固定槽位实体取放现场记录，含操作员确认；任务回执本身仍为 UNVERIFIED，PLAY、DISCARD、连续三卡和完整对局没有通过。
- E092 为 Unity software-only PlayMode（未关闭物理/双机身份绑定的软件回放）；E093 的 gate 结论优先于把分散软件通过数相加后幻想完整 Demo。
- W17 原始记录尚未全部整理成完整现场产品包；公开页只供进度阅读，不作为复跑包。
