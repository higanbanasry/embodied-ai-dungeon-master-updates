# 公开发布清单 / Public Publication Manifest

[中文](#中文) · [English](#english)

## 中文

日期：`2026-12-19`。下表核对 W13–W19 中**十四个与私有归档字节一致的中文来源副本**，不是公开仓库全部文件清单。英文伴随页以及中英双语项目介绍、规则草案和后续计划是公开展示层新编写内容，不与私有原件作字节相等声明。公开仓库没有导入私有 Git 历史或完整主证据索引。

| 文件 | SHA-256 |
|---|---|
| `reports/W13_2026-11-02_2026-11-08.md` | `b3ff25511e7ed9e59308ce7c8c623d6491590ebf565d5a234bd65ec88f98bef1` |
| `reports/W14_2026-11-09_2026-11-15.md` | `3cd582ba0c99e4f275b468e3401b5fcb7f4776b18fb1b9fe7c91708277bdbd71` |
| `reports/W15_2026-11-16_2026-11-22.md` | `3e320e401f5dce3a7fc419dd1c763373acc3d2bd3658d2cb0a8e18a4cafcf0ac` |
| `evidence/weekly/W13_2026-11-02/README.md` | `3e53ca857e2a6fda3933c79207c99e1fc187e8a865b8693485e11c0baf60e2b6` |
| `evidence/weekly/W14_2026-11-09/README.md` | `dc765b9ed3a77ca438e7e2d35a410b852d22fd33e021eede7a0e21e5527191b7` |
| `evidence/weekly/W15_2026-11-16/README.md` | `056b0b71a8b7354e7f01b66837b1837fb3259f5d1d7ae5efb6badcf3fb1e48dc` |
| `reports/W16_2026-11-23_2026-11-29.md` | `fd24fff5ec8d75e0babbb30c792fb60dc268e49780271e8606a9018368020c29` |
| `reports/W17_2026-11-30_2026-12-06.md` | `e40833a7762c611b6af0c00e53b5f5b0e4d1bba8034112f20b1aa9c0eaef7fa4` |
| `evidence/weekly/W16_2026-11-23/README.md` | `8e8895ef0de42a371900c489108a475b216e2ea0f5b72c6181e97fb0023ce79c` |
| `evidence/weekly/W17_2026-11-30/README.md` | `8a2eb139e61d21018ffd7f61cf8cf618b4c34f8868b7301b605926cdb29a2fa1` |
| `reports/W18_2026-12-07_2026-12-14.md` | `4acb5b7f0de5558546ab02b7504ca316720062c6975d3a42c238d8ada59af67a` |
| `evidence/weekly/W18_2026-12-07/README.md` | `2ed29a91c8c0f6d90583037db5b75cd00839e7a638bf94375ff58562544ea4d1` |
| `reports/W19_2026-12-15_2026-12-21.md` | `0b6f0123e6858931aaa8e9639a087207f0ed2f21f833a9b552e9af1e2d9b0a7e` |
| `evidence/weekly/W19_2026-12-15/README.md` | `7700b3e989dff9836eacf2cdeca7174e3e954b13730d8e15ed3d5b45d91a5a0a` |

校验值只证明这些公开副本与本次选定来源的字节一致；它不证明私有原始工程的全部结果已经公开复现，也不把用户确认升级为独立机器验收。英文页中的“私有来源 Git blob 身份”是核对对象身份，不是原始文件的 SHA-256。

英文伴随页：`reports/W13_2026-11-02_2026-11-08.en.md` 至 `reports/W19_2026-12-15_2026-12-21.en.md`，以及各周 `evidence/weekly/W##_.../README.en.md`。双语导览：[项目介绍](ABOUT.md)、[桌游规则](GAME_RULES.md)、[进展与后续](ROADMAP.md)。

W18 的 28.9 秒现场演示使用去音轨公开派生件：视频 SHA-256 `24688f955183548d8b920ac77d57859c10463a3e50b0a900abd90b4a3d2c6201`，封面 SHA-256 `0c54c5b73391465291049d1da2159d67c27c83af89cecf4865637e99f84a0a23`。原视频 SHA-256 为 `b0e200e06d4da60a7317bd5c6c653b7d7a608a87fa5d084c56b20dca81acde04`，原音轨和原文件不作为公开内容；视频只展示一次 `A3→A2` 取放。

W19 的 88.2 秒公开演示为无音轨 H.264 派生件：视频 SHA-256 `4174ba739af45e9a33d6085ea2e467d81b4453593fb1d694bb0b7c2a7b0afeb7`，封面 SHA-256 `d47c0b529de8ab63c4ec9ab15556785b4aa5e6092e1d247e365c7c8e8df5ce94`。原拼接成片 SHA-256 `b33ce51cc14c6839d2c8ccdfbab31a7fa11a51a193c11e9b78686e3b9eb72ea3` 保留在私有层；公开版从原始 01、02 两个源段重新编码，以便可靠拖动和跨播放器兼容，且不含原音轨。成片包含两段预录物理阶段，不是单次不中断的完整游戏。

## English

Date: `2026-12-19`. The table above verifies **fourteen selected Chinese source copies** across W13–W19 that are byte-identical to reviewed, merged private-archive files. It is **not** a complete inventory of public files. English companion reports and evidence summaries, plus bilingual [About](ABOUT.md), [Game rules](GAME_RULES.md), and [Progress and next steps](ROADMAP.md), are newly authored presentation content. No private Git history or full primary evidence index was imported.

Those hashes establish byte identity for the selected Chinese copies only. They do not independently reproduce the private engineering results or turn a user-confirmed physical action into independently accepted machine evidence. W16 keeps the raw Native-reader `UNKNOWN` distinct from its composite closeout; W17 keeps `full_demo_ready=false` after two DRAWs; W18 publishes a silent single-transfer derivative; W19 publishes a silent two-segment prepared-stage compilation and preserves the original P1 target failure and post-check misses. Public English counterparts are `.en.md` files alongside each report and evidence README; their facts and limitations must stay aligned on future updates.
