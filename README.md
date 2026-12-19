# Embodied AI Dungeon Master · 公开进展 / Public Progress

[中文](#中文) · [English](#english)

## 中文

这是具身智能桌游项目的**精选进展展示仓库**。项目以《遗迹核心：三方夺芯》为桌游场景，研究规则状态、Agent 决策、视觉观察、数字界面与实体桌面动作之间的衔接。本仓库展示近期脱敏周报和证据摘要，不包含完整可运行产品代码。

新读者可先看[项目介绍 / About](ABOUT.md)、[桌游规则 / Game rules](GAME_RULES.md)和[进展与后续 / Progress and next steps](ROADMAP.md)。规则页是 Arena v0.3 设计草案，不等于完整实现或纸面试玩验收。

原工程归档仓库继续保持私有：它的早期历史包含本机绝对目录记录，且混有不适合直接公开的工作资料。为了不把旧提交历史一起公开，这里从零建立**独立的新仓库历史**；它不是原仓库的 fork，也没有导入原仓库的 `.git`、旧分支或原始交付包。两仓的职责和后续同步规则见 [发布规则](PUBLISHING_POLICY.md)。

## 近期周次

| 周次 | 周期 | 主要内容 | 状态 |
|---|---|---|---|
| [W13](reports/W13_2026-11-02_2026-11-08.md) | 2026-11-02—11-08 | 多卡软件状态链、HTML 阶段和 P3 交接边界；[证据](evidence/weekly/W13_2026-11-02/README.md) | 完成；软件/静态范围 |
| [W14](reports/W14_2026-11-09_2026-11-15.md) | 2026-11-09—11-15 | R12 软件整合、只读双机核验与 Unity PlayMode；[证据](evidence/weekly/W14_2026-11-09/README.md) | 完成；实体整局未验收 |
| [W15](reports/W15_2026-11-16_2026-11-22.md) | 2026-11-16—11-22 | 单张实体 DRAW 的 11 月 17 日阶段记录；[证据](evidence/weekly/W15_2026-11-16/README.md) | 历史阶段摘要 |
| [W16](reports/W16_2026-11-23_2026-11-29.md) | 2026-11-23—11-29 | 单张 DRAW 的动作后补充闭合与下一轮输入；[证据](evidence/weekly/W16_2026-11-23/README.md) | **完成周；完整实体流程未验收** |
| [W17](reports/W17_2026-11-30_2026-12-06.md) | 2026-11-30—12-06 | 两组真实 Tag 帧、两次实体 DRAW、本地语音/软件闭环；[证据](evidence/weekly/W17_2026-11-30/README.md) | 历史阶段摘要 |
| [W18](reports/W18_2026-12-07_2026-12-14.md) | 2026-12-07—12-14 | 数字双场景、P1 `A3→A2` 自动取放；[证据](evidence/weekly/W18_2026-12-07/README.md) · [历史演示视频](media/demo-W18-2026-12-14/P1_A3_TO_A2_DEMO_20261214_NO_AUDIO.mp4) | 历史阶段；单段取放，完整游戏未验收 |
| [W19](reports/W19_2026-12-15_2026-12-21.md) | 2026-12-15—12-21 | 顺序数字/声学、三人实体卡牌回合和预录 P1/P2 阶段；[证据](evidence/weekly/W19_2026-12-15/README.md) · [新版演示](media/demo-W19-20261219/DEMO_FULL_01_02_NO_AUDIO.mp4) | **进行中，更新至 12 月 19 日；完整两幕实体长局未验收** |

W16 保留单张 DRAW 的原始 Native-reader `UNKNOWN`，并把现场确认与复核形成的综合完成状态单独记录。W17 已有两组真实顶部 AprilTag 帧和两次操作员接受的固定槽位 DRAW，但 PLAY、DISCARD、完整连续三卡、七区 Referee 接入和“语音/游戏意图→同一实体 task”仍未通过。两次 DRAW 或软件 Pass 不能被加起来当作完整游戏。

W19 把数字顺序、真实声学、顶部 AprilTag、DeepSeek、角色化语音、Unity ACK 和实体动作分别记录。下面是最新的 **88.2 秒无音轨演示**，由两段预录物理阶段拼接：P1 手牌 `S9→S24`，P2 人物牌 `A4→B4`。它展示正在形成的多元交互，但不是一次不中断的完整游戏；实时 ASR/LLM 链路、完整两幕实体长局和最终产品包仍未完成。

[观看新版无音轨演示视频](media/demo-W19-20261219/DEMO_FULL_01_02_NO_AUDIO.mp4)

[![W19 预录 P1/P2 阶段演示封面](media/demo-W19-20261219/DEMO_FULL_01_02_COVER.jpg)](media/demo-W19-20261219/DEMO_FULL_01_02_NO_AUDIO.mp4)

## 如何阅读这些材料

1. 先读对应周报，了解本周做了什么、留下什么阻塞。
2. 再读同周证据摘要，按 E065–E110 的编号核对来源身份、原始不确定项和结论边界。
3. [发布清单](PUBLICATION_MANIFEST.md)记录与私有归档字节一致的中文来源副本。原始照片、源码和设备记录不在公开仓库中，因此这里不能复跑私有工程或独立验收实体动作。

本仓库不发布私人照片与音频、设备日志、凭据、现场配置、完整产品 ZIP、未审阅源码或本机绝对路径。证据状态坚持区分 `SYNTHETIC_OFFLINE`、`STATIC`、`NOT_RUN_BLOCKED` 和 `UNKNOWN`；只有满足现场设备及任务绑定的回执才能升级为独立 `LIVE` 机器证据。

## English

This is a **curated public progress repository** for *Relic Core: Triad Heist*, an embodied-AI tabletop project. The goal is to connect game rules, agent decisions, tabletop perception, a Unity interface, and physical actions through an auditable state flow. It contains reviewed descriptions, weekly reports, and redacted evidence summaries, **not the complete runnable product or a physical-robot acceptance package**.

Start with [About the project](ABOUT.md), [Game rules](GAME_RULES.md), and [Progress and next steps](ROADMAP.md). The rules page summarizes the Arena v0.3 **design draft**; a written rule is not proof of implementation or playtest acceptance.

| Week | Dates | Report and evidence | Status |
|---|---|---|---|
| W13 | 2026-11-02—11-08 | [Report](reports/W13_2026-11-02_2026-11-08.en.md) · [Evidence](evidence/weekly/W13_2026-11-02/README.en.md) | Complete; software/static scope |
| W14 | 2026-11-09—11-15 | [Report](reports/W14_2026-11-09_2026-11-15.en.md) · [Evidence](evidence/weekly/W14_2026-11-09/README.en.md) | Complete; full physical game not accepted |
| W15 | 2026-11-16—11-22 | [Report](reports/W15_2026-11-16_2026-11-22.en.md) · [Evidence](evidence/weekly/W15_2026-11-16/README.en.md) | Historical progress snapshot |
| W16 | 2026-11-23—11-29 | [Report](reports/W16_2026-11-23_2026-11-29.en.md) · [Evidence](evidence/weekly/W16_2026-11-23/README.en.md) | Complete week; full physical flow not accepted |
| W17 | 2026-11-30—12-06 | [Report](reports/W17_2026-11-30_2026-12-06.en.md) · [Evidence](evidence/weekly/W17_2026-11-30/README.en.md) | Historical progress snapshot |
| W18 | 2026-12-07—12-14 | [Report](reports/W18_2026-12-07_2026-12-14.en.md) · [Evidence](evidence/weekly/W18_2026-12-07/README.en.md) · [Historical demo](media/demo-W18-2026-12-14/P1_A3_TO_A2_DEMO_20261214_NO_AUDIO.mp4) | Historical; one bounded P1 transfer, full game not accepted |
| W19 | 2026-12-15—12-21 | [Report](reports/W19_2026-12-15_2026-12-21.en.md) · [Evidence](evidence/weekly/W19_2026-12-15/README.en.md) · [Latest demo](media/demo-W19-20261219/DEMO_FULL_01_02_NO_AUDIO.mp4) | In progress; updated 12-19; full two-scene physical run not accepted |

W16 closes the supplemental evidence for one DRAW while retaining the raw Native-reader `UNKNOWN` separately from the composite completion. W17 reports two real top-camera tag frames and two operator-accepted fixed-slot DRAWs. It does not establish physical PLAY/DISCARD, a complete three-card sequence, seven-zone Referee integration, or binding one multimodal game intent to the same physical task. Software tests and isolated pick/place events do not add up to a full game.

W19 records ordered digital and real-acoustic gameplay, a new active calibration epoch, a bounded three-actor physical card round, and two prepared physical demo stages. The latest **88.2-second silent demo** is a compilation of two source segments: P1 hand card `S9→S24` and P2 token `A4→B4`. It is not one uninterrupted complete game, a live ASR/LLM latency proof, or complete two-scene physical long play.

[Watch the latest no-audio demonstration](media/demo-W19-20261219/DEMO_FULL_01_02_NO_AUDIO.mp4)

[![W19 prepared P1/P2 stage demo cover](media/demo-W19-20261219/DEMO_FULL_01_02_COVER.jpg)](media/demo-W19-20261219/DEMO_FULL_01_02_NO_AUDIO.mp4)

The original engineering archive remains private because its early history includes local absolute paths and other material unsuitable for wholesale publication. This repository has independent history and did not import those commits. See the [publishing policy](PUBLISHING_POLICY.md). Ordinary Git history accumulates, so the launch scope of three weeks is **not** a promise of a permanently rolling visibility window.

Read a report, then its evidence summary (IDs E065–E110), and finally the [publication manifest](PUBLICATION_MANIFEST.md). Selected Chinese report/evidence files are byte-identical to reviewed private-archive copies; English companions are reviewed translations. W18 and W19 videos are silent public derivatives, not complete demonstration packages. Private original evidence is absent, so this repository cannot reproduce private engineering or independently accept full physical-game behavior. Private source audio, device logs, credentials, site configurations, complete product ZIPs, and local absolute paths are excluded.
