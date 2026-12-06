# W16 公开证据摘要（2026-11-23—2026-11-29）

本页是对 11 月 23 日私有回包与对账记录的脱敏摘录，不是原始相机文件、产品源码、设备日志或可直接复跑的动作包。“原件来源标识”不是 GitHub 可打开的路径；SHA-256 供持有私有原件者核对。原始图像、音频、控制器信息和完整 ZIP 未上传。

| ID | 原件来源标识（未公开） | 原件 SHA-256 | 可公开的结论与限制 |
|---|---|---|---|
| E083 | `docs/R12_UBUNTU_WINDOWS_CONSOLIDATED_RETURN_20261123.json` | `48aeaa0eff2c6d2d635379f24125af1ad0b62692` | 综合回包 SHA 为 `8d0270b2bcf5d9472c1c6c4e33f5aae52a42f68cff38658846ef128b688db3ad`，244 members，CRC PASS。Dispatch 记录 `physical_io=true`、`motion_calls=8`，接触高度取牌 `59.7 mm`、放牌 `59.9 mm`；后验仍为 `POSTERIOR_UNKNOWN`。状态 `R12_CONSOLIDATED_RETURN_READY_WITH_POSTERIOR_UNKNOWN`。括号内是私有来源 Git blob 身份，不是 SHA-256；当前公开层只存摘要。 |
| E084 | `docs/R12_POSTERIOR_DRAW_COMPLETE_SUPPLEMENT_ALIGNMENT_20261123.json` | `f4abc14471b00e4ff0fd9962a6ede6af9d4ab25a` | 补充回包 SHA 为 `bcc23e0e1754c04dd981ce5fe291b57f69f24e0fd2bc187f8e2e9a7589594fbe`，47 members，CRC PASS；task 为 `r12task_3ee0a22dea00450c867a22fb2e2176ec`。综合记录 `R12_POSTERIOR_DRAW_COMPLETE`、operation confirmation 和 frame 9 复核；底层 Native reader 的 `UNKNOWN` 与 `physical_result_verified=false` 原字段仍保留。 |
| E085 | `docs/R12_SUPPLEMENT_COMPLETE_INPUT_RETURN_20261123.json` | `06ededbc08d0db34a3445043df3300cce8c810bd` | 完整输入回包 SHA 为 `c4362fe0283e319d39cf8db40ba930e5bf897aecc0d460250ff6b949452f9bd7`，982 members，CRC PASS。状态 `R12_SUPPLEMENT_COMPLETE_INPUT_READY`；含源码/依赖、参考 calibration/site profile、工具配置、当前照片/深度、下一轮 program/plan/waypoints 与 PLAY/DISCARD 合同。打包无 motion/permit/referee commit；program/plan/waypoints 不是已完成任务的历史加载输入；Ubuntu 工程没有 Git 仓库。 |

## 分级说明

- E083 记录控制器动作链实际发生和应有文件已接收；当时不具备完整视觉后验，不能写成视觉成功。
- E084 是单张 DRAW 的综合闭合记录。它同时保留机器原始 `UNKNOWN` 和现场确认/复核层，不能把 `physical_result_verified=true` 解释为原始 Native reader 自动判成功。
- E085 提供下一轮所需输入，并说明哪些是参考文件、哪些曾被历史 direct executor 加载、哪些只是未来资产。
- PLAY、DISCARD、连续三卡、完整实体对局、实体 Referee 提交和新的现场标定不在本周完成范围。
