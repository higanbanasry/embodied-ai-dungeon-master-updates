# W16 Public Evidence Summary (2026-11-23–2026-11-29)

[中文原文 / Chinese source](README.md) · [English report](../../../reports/W16_2026-11-23_2026-11-29.en.md)

This is a redacted summary of private returns and reconciliation records. It contains no raw camera media, product source, device logs, or replayable physical package. The identifiers below are **not GitHub-openable paths**. The third column is a private-source Git blob object ID for the checkpoint used during review, **not a SHA-256**; the longer ZIP SHA-256 values appear inside the public result column where recorded.

| ID | Private source identifier | Git blob object ID of private source | Public conclusion and limitation |
|---|---|---|---|
| E083 | `docs/R12_UBUNTU_WINDOWS_CONSOLIDATED_RETURN_20261123.json` | `48aeaa0eff2c6d2d635379f24125af1ad0b62692` | Consolidated ZIP SHA-256 `8d0270b2bcf5d9472c1c6c4e33f5aae52a42f68cff38658846ef128b688db3ad`, 244 members, CRC PASS. Dispatch recorded `physical_io=true`, `motion_calls=8`, and contact heights `59.7/59.9 mm`. Status was `R12_CONSOLIDATED_RETURN_READY_WITH_POSTERIOR_UNKNOWN`. |
| E084 | `docs/R12_POSTERIOR_DRAW_COMPLETE_SUPPLEMENT_ALIGNMENT_20261123.json` | `f4abc14471b00e4ff0fd9962a6ede6af9d4ab25a` | Supplemental ZIP SHA-256 `bcc23e0e1754c04dd981ce5fe291b57f69f24e0fd2bc187f8e2e9a7589594fbe`, 47 members, CRC PASS. Task `r12task_3ee0a22dea00450c867a22fb2e2176ec`; composite `R12_POSTERIOR_DRAW_COMPLETE`, alongside raw Native-reader `UNKNOWN` and `physical_result_verified=false`. |
| E085 | `docs/R12_SUPPLEMENT_COMPLETE_INPUT_RETURN_20261123.json` | `06ededbc08d0db34a3445043df3300cce8c810bd` | Complete-input ZIP SHA-256 `c4362fe0283e319d39cf8db40ba930e5bf897aecc0d460250ff6b949452f9bd7`, 982 members, CRC PASS. Contains source/dependencies, reference calibration/site profile, tool configuration, current photo/depth, next-run trajectory assets, and PLAY/DISCARD contracts. Packaging had no motion, permit, or Referee commit; the next-run assets were not historically loaded by the completed DRAW. |

E083 establishes the physical action sequence and its receipt, but its original posterior was unknown. E084 is the single-DRAW composite closeout and preserves that raw reader uncertainty. E085 supplies next-run inputs; it does not retroactively change the successful action's loaded assets. PLAY, DISCARD, consecutive cards, a complete physical game, and physical Referee acceptance remain outside this week.
