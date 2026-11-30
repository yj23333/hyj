# Thread 2 — 交接完整性确认

**Exact thread title:** 交接完整性确认  
**Requested preservation window:** 2026-10-01 to 2026-11-30  
**Recovered evidence window:** 2026-11-25 to 2026-11-27  
**Record type:** reconstructed chronology; not a verbatim transcript.

## 1. Thread purpose

This conversation was centered on checking whether a new ISAR-GSD research session could safely inherit the project without losing the scientific constraints, source provenance, completed experiments, unresolved gates, and attached evidence packages.

The user specifically required preservation of:
- Track 1 freeze and Test/0.15 isolation;
- P0-1 through P0-5 evidence and blockers;
- real P0-3 heatmap export status;
- source and coordinate audits;
- file names, ZIP packages and hashes;
- the 2026-11-26 isolated-file incident;
- next actions without repeating completed work.

## 2. Recovered chronology

### 2026-11-25 — Codex handover boundary

A new Codex handover was prepared with D1 as the only immediate task. The instructions were not to rerun F1-F5, train a new model, or start a new architecture independently. The handover package was recorded as ISAR_GSD_CODEX_NEW_SESSION_HANDOVER_PACKAGE_20261125.zip, with server path and execution boundaries.

### 2026-11-26 06:49–06:53 — main research handover package

A 54.8 MB research handover package was created, described as approximately 74 files. It contained master context, timeline/decision log, artifact index, H1/D1/D2-C/D2-D/D2-E evidence, mathematical derivations, source material and 1,754 Train/Validation images. It did not contain Test/0.15 sample-level data or checkpoints.

### 2026-11-26 16:20–17:20 — exact handover completeness request and response

The user requested a detailed chronological preservation of the “交接完整性确认” work and emphasized that the research should continue only within the existing boundaries.

The handover package ISAR_GSD_HANDOVER_CONTEXT_20261127.zip was created and described as containing 22 files, together with DOCX/Markdown handover documents and a new-chat start prompt.

### 2026-11-26 17:17 — archive integrity and source evidence

The recovered assistant summary reports:
- 2,040/2,040 archive manifest SHA256 entries matched;
- nine frozen checkpoints matched their expected hashes;
- 1,754 D1 Train/Validation BMP image hashes passed;
- source archives were opened and checked;
- formal label exporter and official ISAR generation chain remained unconfirmed.

These are reported historical audit results; this reconstruction does not independently recompute those hashes.

### 2026-11-26 17:28 — P0-3 V2 real Validation heatmap export

The final report documents completion of the frozen P7 Validation export:
- 3 seeds: 42, 43, 44;
- 335 Validation images per seed;
- 1,005 image forwards;
- 1,988 effective keypoints per seed, 5,964 total;
- 335/335 Validation image hashes matched independent manifests;
- SoftArgmax reproduction maximum difference 0.0 for each seed;
- no raw heatmaps retained.

Decision:
- heatmap-derived inverse-variance / inverse-covariance weighting is NO-GO under the current proxy;
- TG narrow-but-wrong behavior was prominent;
- current heatmap spread/entropy did not provide a reliable general-purpose confidence weight;
- GT support statistics cannot be deployed as a single-image confidence measure.

### 2026-11-27 — corrected gate status

The final P0-3 report supersedes earlier handover text that still said the real Validation export was pending.

The project-level status remained:
- P0-1/2: blocked or partial due missing exact upstream preparation scripts and source lineage.
- P0-3: real Validation export complete, but uncertainty weighting NO-GO.
- P0-4: physical keypoint semantics and mapping not fully confirmed.
- P0-5: official ISAR generation/processing chain missing or unverified.
- Phase 4: conditional mathematical work completed, but project gate not passed.
- Phase 5: targeted literature review progressed, but systematic novelty gate not passed.
- Phase 6: not started; no new training or architecture selection authorized.

## 3. Boundary incident disclosure

The 2026-11-26 audit explicitly disclosed that manual_audit_manifest.csv was accidentally opened during physical-semantics review and contained held-out sample-level records. The file was isolated thereafter. The incident must remain disclosed; do not reopen, quote, parse, summarize, or use any of its contents. Existing conclusions claimed to be based on Train/Validation remain separately identified; the incident does not disappear because later exports were clean.

## 4. Key handover artifacts

- ISAR_GSD_HANDOVER_CONTEXT_20261127.zip — 871,591 bytes in Library; 22-file package described in prior context.
- ISAR_GSD_HANDOVER_CONTEXT_20261127.md — existing repository path 02_TRACK2/.
- P0_3_V2_REAL_VALIDATION_REPORT_20261127.md — existing repository path 02_TRACK2/.
- ISAR_GSD_P0_3_V2_REAL_VALIDATION_20261127.zip — 3,831,076 bytes in Library; binary not mirrored in this repository.
- ISAR_GSD_RESEARCH_HANDOVER_PACKAGE_20261126.zip — 57,438,387 bytes in Library; binary not mirrored.
- ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS_PART1_OF_2.zip — 361,694,849 bytes.
- ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS_PART2_OF_2.zip — 197,273,256 bytes.
- NEXT_ACTION_EVIDENCE_20261127.zip — 46,224 bytes; 26 manifest members, 0 hash failures according to the work-detail source.

## 5. Missing original transcript material

The exact chronological user/assistant transcript was not available in the retrieved sources. The recovered material is a handover prompt, research context, execution report, and summary of prior turns. It must not be labelled as a verbatim transcript. See 06_TRANSCRIPT_RECOVERY_STATUS.md.
