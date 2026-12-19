# W19 公开证据摘要（进行中，更新至 2026-12-19）

本页是 12 月 15–19 日私有工程记录的脱敏摘要，不是原始相机照片、音频、源码、设备日志或完整产品包。“原件来源标识”是未公开原件的工作区相对名；第三列是私有来源 Git blob 身份，供持有私有仓库者核对，不是文件 SHA-256。公开视频文件的 SHA-256 单独记录在 E110 和 `public-demo/PUBLIC_DEMO_RECEIPT.json`。

| ID | 原件来源标识（未公开） | 私有来源 Git blob 身份 | 可公开的结论与限制 |
|---|---|---|---|
| E101 | `docs/SEQUENTIAL_TURN_AND_ROLEPLAY_UPGRADE_PLAN_20261219.md` | `7c07eade3a6400701e53d05a86f202824e7127c1` | 顺序回合、角色与投影实现后的两幕数字流程为 `74 actions`、`state_version=105`，Unity `75` 个投影事件全部 ACK；相关测试 `66` 项通过。`physical_io=false`；不是实体验收。 |
| E102 | `evidence/device-sessions-after-d435-install/game-flow-regression/acoustic-sequential-two-full-rounds-v10-unity-directsound-ack/VOICE_SESSION_RECEIPT.json` | `72b20e6dc271f260ab0be8c97b02fd82eed1f13c` | 真实声学两轮：`ticks_committed=8`、`turns_completed=4`、最终版本 `8`；P1/P2 四个真人回合、P3 两次自动行动、顶部相机四轮稳定、DeepSeek 均 `PROPOSE`；Unity `6/6` ACK。`physical_io=false`、`motion_calls=0`。 |
| E103 | `configs/active_calibration_epoch.json` | `941256b7753595355891899b9707a2e6d26c3054` | 激活 epoch `R12_20261218_CONSISTENT_HANDEYE_REBUILD`，状态 `ACTIVE_FIELD_VALIDATED`；对应激活回执记录 v3 统一运动矩阵、26/26 目标命令表官方 IK 审计通过、无 `unsafe_targets`。物理执行仍需逐次门控。 |
| E104 | `evidence/device-sessions-after-d435-install/game-flow-regression/physical-three-actor-round-v1-exec/OPERATOR_ACCEPTANCE.json`；`physical-three-actor-round-v1-p2p3-retry5-exec/THREE_ACTOR_ROUND_EXECUTION.json` | `dedccd70a097ceba65ffaf5c75032f0deb6ecd23`；`11e7ceb56b9b1efb669d8e204a0567e738d9e275` | P1 `S9→S24` 原始状态 `FAILED_TARGET_NOT_REACHED`，误差 `13.735 mm`，操作员接受但原失败保留；续跑 P2 `S18→S25`（`9.407 mm`）和 P3 `S17→S26`（`4.792 mm`）均 `TRANSFER_TARGET_VERIFIED`；合计 14 次运动调用、吸盘/回位正常。不是无失败单次连续运行，也不是完整两幕。 |
| E105 | `evidence/device-sessions-after-d435-install/game-flow-regression/acoustic-multimodal-stage-demo-20261219-v8/VOICE_SESSION_RECEIPT.json` | `8d040159ab99a737bf731c45356e4e59324cbae3` | 声学+顶部 AprilTag+游戏快照+DeepSeek+P3 自动回合+角色化 GM/P3 TTS 小阶段：4 个提交版本、2 个真人回合、1 个 P3 自动回合，顶部场况稳定，DeepSeek `PROPOSE`；`physical_io=false`、`motion_calls=0`。 |
| E106 | `evidence/device-sessions-after-d435-install/game-flow-regression/prepared-demo-20261219-exec-r3-p2/P2_POSTCHECK_RECONCILIATION.json`；`prepared-demo-20261219-exec/prep-1219210554-258a6d-01-p1-g03.json` | `94dd3a712ca965d73bc0a1dc5a52b2215cb89c79` | 预录 P1/P2 两段：P1 `S9→S24` 机器人完成、顶部首帧漏检后只读 D435 复核约 `9.71 mm`；P2 `A4→B4` 以新 execution id 续跑，顶部复拍确认约 `1.84 mm`。原始 `PREPARED_STAGE_EXECUTION` 仍为 `FAIL`（首帧漏检）；`live_asr=false`、`live_llm_inference=false`。不是不中断单次演示或实时推理证明。 |
| E107 | `evidence/media/demo-20261219/VIDEO_CONCAT_RECEIPT.json` | `7972f766d06284782001baf20ab39b0ca608d2ac` | 原始演示视频源：`01.mp4` 48.4 s、`02.mp4` 39.8 s，拼接成片 `DEMO_FULL_01_02.mp4` 为 88.2 s、1280×720、30 fps、2646 视频帧、4125 音频帧；原文件 SHA-256 `b33ce51cc14c6839d2c8ccdfbab31a7fa11a51a193c11e9b78686e3b9eb72ea3`。两段拼接不是单次不中断完整游戏。 |
| E108 | `docs/CURRENT_PROGRESS_AND_PRE_RECORD_PLAN_20261219.md` | `d4f96cd9987a9384219c11effe26cfb49a5aaa86` | 多模态低时延第一批优化：融合输入 `17,467→9,997` 字节（`42.8%`）、`deepseek_fast` 默认低时延、本地唯一候选快路径、顶部预取并行；离线 63 项通过。设备未重新接入，尚未做真实端到端延迟验收。 |
| E109 | `docs/FULL_GAME_FLOW_PLAN_AND_PROGRESS_20261215.md` | `d601e164f24a6a936c19408432b72930b641e393` | 当前权威阶段表仍把完整两幕实体流程、连续长局和最终产品包列为开放项；现有成果是数字两幕、真实声学两轮、有界实体卡牌回合与预录阶段演示，不可合并成完整实体游戏通过。 |
| E110 | `public-demo/PUBLIC_DEMO_RECEIPT.json`；`public-demo/DEMO_FULL_01_02_NO_AUDIO.mp4` | `PUBLIC_DEMO_RECEIPT.json` 绑定公开派生件 | 公开演示为从 `01.mp4` 与 `02.mp4` 重新编码的 88.2 s H.264 无音轨文件，1280×720、30 fps、2646 帧，SHA-256 `4174ba739af45e9a33d6085ea2e467d81b4453593fb1d694bb0b7c2a7b0afeb7`。去掉音轨、提高兼容性；不代表完整两幕运行或实时链路。 |

## 分级说明

- E101–E102 为数字/真实声学软件证据；`74 actions` 与 `8 ticks` 是不同运行，不能相加。
- E103 为激活标定与离线 IK 审计；真实执行仍需源检查、确认、吸盘、回位和目标后验。
- E104 为有界三人卡牌回合的人工接受与续跑结果，P1 原始失败仍保留，不是一次无失败连续实体 run。
- E105 是多模态软件小阶段；`physical_io=false`，不是实体机械臂闭环。
- E106–E107、E110 是预录演示和视频来源；成片 88.2 s 来自两段源文件拼接，公开版去音轨并重新编码，不是无准备的实时完整游戏。
- W19 尚未到周末，未来证据不回填到本页。
