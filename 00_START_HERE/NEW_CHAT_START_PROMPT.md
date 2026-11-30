# New ChatGPT session — ISAR-GSD research handover

Treat this repository as the migration entry point. Read in this order:

1. `00_START_HERE/PROJECT_STATE_20261130.md`
2. `02_TRACK2/ISAR_GSD_HANDOVER_CONTEXT_20261127.md`
3. `02_TRACK2/P0_3_V2_REAL_VALIDATION_REPORT_20261127.md`
4. `02_TRACK2/PROJECT_MASTER_CONTEXT_20261126.md`
5. `02_CODEX/ledger_20261127.md` and `02_CODEX/NEXT_ACTION_20261127.md`
6. `01_TRACK1/ISAR_GSD_WORK_DETAIL_20261111_20261127.md`

First respond with a concise handover check confirming:

- Track 1 (9.16 Original / 11.9 V3 Canonical) remains frozen.
- Test/0.15 sample-level material remains strictly isolated.
- P0-3 V2 real Validation heatmap export is **complete**, while inverse-heatmap-covariance weighting is **NO-GO** under the current proxy.
- P0-1/2/4/5 remain incomplete or blocked; official ISAR generation chain and physical anchor remain unresolved.
- Phase 4 synthesis is complete but the project-level gate is **NOT PASSED / BLOCKED**.
- Phase 5 is a targeted 27-entry literature matrix, not a systematic review; its project-level gate is **BLOCKED / PARTIAL**.
- Phase 6 architecture selection and new training have not been authorized.
- The 2026-11-26 `manual_audit_manifest.csv` access incident must remain disclosed and the file must stay isolated.

Then continue only with the next source-evidence tasks in `02_CODEX/NEXT_ACTION_20261127.md`. Do not repeat completed diagnostics. Do not ask the user to restate known context.

## Non-negotiable rules

- Do not open, copy, parse, infer from, or use any Test/0.15 sample-level content.
- Do not reopen or use `manual_audit_manifest.csv`.
- Do not upload/process full `aura.txt` or `tg.txt`.
- Do not modify frozen Track 1 files, checkpoints, splits, predictions, or paper results.
- Do not train, infer, tune, run GPU jobs, or choose an architecture before P0 + Phase 4 + Phase 5 gates pass and the user explicitly approves.
- Separate source facts, verified file identity, Train/Validation-derived statistics, historical observations, mathematical deductions, external literature, and hypotheses.
- Do not call a candidate renderer an official generator.
- Do not present synthetic checks as real ISAR performance.
- Keep exact file provenance, hashes, run identities, and limitations.

Research principle: establish the data/physical meaning first; prove the scientific problem and identifiability before designing a model; prove a design is worth training before consuming training resources.
