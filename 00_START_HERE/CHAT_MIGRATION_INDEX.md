# Chat / file migration index

**Repository created:** 2026-11-30  
**Latest research evidence currently indexed:** 2026-11-27

## What this repository is

A curated migration archive for the user's ISAR-GSD research work. It combines source handovers, experiment/report summaries, Codex execution ledgers, and a new state snapshot. It is intended to let a new account/session resume without reconstructing all known decisions from scratch.

It is **not** a complete verbatim export of every ChatGPT conversation, a byte-for-byte mirror of the server, or a substitute for original source code/data/checkpoints.

## Known ISAR-related conversation threads

The following titles/threads are recoverable from the available project context and work-detail source. They are identifiers for the research history, not claims that full transcripts are included:

- `GSD项目下一步计划` — early project planning, server/GPU constraints, fixed engineering path.
- `恢复研究进度` — historical data/source recovery, 2022/2023-era source chain discussions.
- `新竹县1` — early research work thread referenced in the 2026-11-27 work-detail document.
- `新主线2` — main research continuation referenced in the work-detail document.
- `zongshu第一线 对比` — formal comparison line and migration context.
- `zongshu第二线 研究` / `zongshu项目新主线` — Track 2 theory and research continuation.
- `isar yanjiu` — long-running Track 2 research, server evidence collection, Phase 4/5 work.
- `确认研究进度` — research status confirmation and source-file collection.
- `11.27周报` — weekly progress and result explanation.
- `ISAR-GSD 新对话研究交接` — migration/handover planning.

The work-detail source says it consolidates four named research sessions: `新竹县1`, `新主线2`, `zongshu项目新主线`, and the current evidence-recovery session. Use that file as the detailed date-by-date source.

## File map

| Path | Role |
|---|---|
| `00_START_HERE/PROJECT_STATE_20261130.md` | Current concise state snapshot; use this when older docs conflict. |
| `00_START_HERE/NEW_CHAT_START_PROMPT.md` | Ready-to-paste prompt for a new ChatGPT research session. |
| `01_TRACK1/ISAR_GSD_WORK_DETAIL_20261111_20261127.md` | Date-by-date factual work history and key results. |
| `01_TRACK1/ISAR_GSD_GPT_READABLE_HANDOFF_20261124.md` | Detailed P0-P4 frozen formal benchmark handover. |
| `01_TRACK1/WEEKLY_REPORT_2026-11-10.md` | Historical weekly report snapshot. |
| `01_TRACK1/WEEKLY_REPORT_2026-11-27.md` | Latest weekly report snapshot from the legacy research repository. |
| `02_TRACK2/ISAR_GSD_HANDOVER_CONTEXT_20261127.md` | Main current Track 2 handover. |
| `02_TRACK2/P0_3_V2_REAL_VALIDATION_REPORT_20261127.md` | Real three-seed Validation heatmap export and NO-GO weighting decision. |
| `02_TRACK2/PROJECT_MASTER_CONTEXT_20261126.md` | Master project context and reading order. |
| `02_TRACK2/ISAR_GSD_ARCHIVE_AUDIT_REPORT_20261126.md` | Server archive integrity, provenance, coordinate and missing-source audit. |
| `02_TRACK2/ISAR_GSD_P0_OFFLINE_SOURCE_AND_COORDINATE_AUDIT_20261126_EXTRACTED.md` | Readable text extraction of the four-page P0 offline source/coordinate audit DOCX; preserves the incident disclosure. |
| `02_TRACK2/D2F_ZERO_MEAN_CONTRAST_AND_UNCERTAINTY_DESIGN_20261126.md` | Extracted text of the D2-F mathematical design memo. |
| `02_TRACK2/PHASE5_9_LOCAL_PROGRESS_20261127.md` | Static PatchMSDNet adaptation identity review. |
| `02_CODEX/ledger_20261127.md` | Track 2 execution ledger through Phase5-13. |
| `02_CODEX/NEXT_ACTION_20261127.md` | Minimal source-only requests to Codex/server/advisor; not a training task. |
| `02_CODEX/ISAR_GSD_新对话研究交接总纲_20261124.md` | Earlier Track 2 handover overview. |

## Source hierarchy and update rules

1. Use the newest directly relevant execution report for a completed task.
2. Preserve older handovers unchanged as historical snapshots; do not rewrite them to match later status.
3. If a later report supersedes an older status, record the correction in the current state snapshot rather than silently editing the older report.
4. Never infer that a file, dataset, model checkpoint, or chat transcript is present just because another report mentions it.
5. For all new files, record source, date, scope, hash if available, and whether it is source text, extracted text, or a derived summary.

## Explicitly not included

- No verbatim export of every ChatGPT conversation.
- No full server archive or 2,000+ source-file mirror.
- No checkpoints, original image corpus, Test/0.15 samples, full raw `aura.txt` / `tg.txt`, or isolated `manual_audit_manifest.csv`.
- The conversation-plan/result archive is referenced in historical work notes as covering 188 turns / 19 pages, but its ZIP bytes were not available as a directly retrievable source in this migration turn; it is not claimed to be included.

## Important chronology correction

The 2026-11-27 handover initially described the P0-3 full Validation heatmap export as pending. The later same-day `P0_3_V2_REAL_VALIDATION_REPORT_20261127.md` documents the completed export and NO-GO inverse-covariance weighting decision. The report, not the stale pending line in the earlier handover, governs the current state.
