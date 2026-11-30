# Thread 1 — isar yanjiu

**Exact thread title:** isar yanjiu  
**Requested preservation window:** 2026-10-01 to 2026-11-30  
**Recovered evidence window:** 2026-10-12 to 2026-11-27  
**Record type:** reconstructed chronology from prior-conversation context and linked project artifacts; not a verbatim transcript.

## 1. Thread purpose

Long-running ISAR-GSD research conversation. It spans early temporal/five-frame GSD estimation and later source/physics/geometry research. The central task is continuous cross-range GSD estimation (m/px) from Aura/TG satellite ISAR imagery, with emphasis on generalization to an unseen intermediate GSD. Over time the work separated into frozen Track 1 formal comparison and Track 2 scientific investigation.

## 2. Recovered chronology

### 2026-10-12 — five-frame temporal GSD model and project initialization

The available context records the then-current project as a five-frame temporal GSD estimation model, not a complete D4RT reproduction.

- Model: ResNet18 + SiConv; input is five consecutive ISAR frames from the same satellite/target, pose and GSD; output is continuous GSD; objective is log-GSD Smooth L1.
- Temporal aggregation variants: Center (central frame only), Mean (average frame features), and Gated (adaptive frame weights using keypoint geometry, time information and image features).
- Code workspace: C:\Users\11236\Desktop\zongshu\9.16.
- Server project at that stage: /home/lcwt/SSD1/hyj/z/9.28; data under /home/lcwt/SSD1/hyj/z/data/.
- 2,283 valid five-frame windows: Train 1,185; Validation 234; Seen Test 294; Unseen 0.15 test 570.
- Center three-seed Unseen MAE: 0.025999 ± 0.002051.
- Mean three-seed Unseen MAE: 0.025901 ± 0.003904. Mean improved Seen performance but gave little Unseen benefit.
- Gated quick-validation Unseen MAE was reported as 0.02122035; this was not to be treated as a final formal result without checking the exact run summary.
- A related Fast40 run had best validation MAE 0.00836 at epoch 25.
- Important unresolved issue: whether the gated method depends on keypoints available at test time, and whether the gain is attributable to geometry, time, or image features.

### 2026-11-02 — data availability and empirical cross-GSD geometry

The retrieved user facts state that the available data consist of 2D ISAR images, class, GSD, pose index, time index and keypoints. There are no 3D structures, raw radar echoes, or complete imaging-processing parameters available in the dataset.

An audit of 722 same-class + pose + time groups reported:
- horizontal span multiplied by GSD is approximately constant;
- range-direction / y span is approximately invariant;
- median CV of GSD × x-span: Aura 0.0131%, TG 0.0400%;
- median CV of y-span: Aura 0.000182%, TG 0.000371%.

The working geometric description was anisotropic scaling: centered x changes approximately in inverse proportion to GSD, while y remains approximately unchanged. This is an empirical coordinate relationship, not proof that every ISAR image was created by a simple image resize or that the radar physics is fully known.

### 2026-11-24 — historical source recovery and Track 2 transition

- The historical-source ZIP ISAR_GSD_HISTORICAL_SOURCE_20261124.zip was reported CRC-valid with 612 entries.
- P2/P6/P7, UPGC and Geometry V2 source material was found.
- An independent P11 source was not found.
- The archive did not provide a complete original dataset, all checkpoints, or all weights.
- The conversation shifted toward reviewing what the 9.16/11.9 model actually learns, physical identifiability, cross-scale geometry, keypoint uncertainty and mathematical foundations.
- No new model was to be selected or trained merely because a candidate architecture looked promising.

### 2026-11-25 — H1 cross-GSD image consistency

The H1 audit compared three image-pair transformations using Train/Validation only:
- correct proportional scaling: Train NCC 0.6610, Validation NCC 0.6638;
- no scaling: Train 0.4043, Validation 0.3996;
- reverse scaling: Train 0.2485, Validation 0.2492.

The positive result supports the tested proportional-scaling hypothesis for the examined image pairs and feature representation. It was explicitly limited-support evidence, not a universal physical law and not proof of the official image-generation chain.

### 2026-11-26 — P0, coordinates, heatmap uncertainty and physical identifiability

The recovered context records:
- P0 source/coordinate audit work and heatmap uncertainty V2 package preparation.
- A distinction between /224 and /256 coordinate normalization branches.
- Strict Train/Validation counts: Train 1,419 images / 470 groups; Validation 335 / 109 groups.
- A TG pose99_time601 four-point anomaly requiring careful handling; no near-match substitution.
- Need to separate relative-scale estimation from absolute GSD identifiability.
- The user at one point asked to defer the heatmap export and continue with other research tasks; later work in the separate handover-confirmation conversation completed the real Validation export. The later 2026-11-27 P0-3 V2 report governs the final status.

### 2026-11-27 — Phase 4/5 and P0-3 V2 result

The final same-day evidence reports:
- P0-3 real frozen P7 Validation export complete: 335/335 Validation images hash-matched, 3 seeds, 1,005 image forwards, 5,964 effective keypoints.
- Heatmap-derived inverse-covariance weighting: NO-GO under the tested proxy; Aura showed limited potential, TG failed to support the approach.
- Phase 4 conditional mathematics and diagnostics had advanced substantially, but the project-level Phase 4 gate remained blocked by unresolved source, semantic, physical-anchor and deployable-reliability issues.
- Phase 5 targeted literature matrix had progressed, but the project-level literature gate remained partial/blocked; not a systematic review or novelty clearance.
- Phase 6 architecture selection and new training were not authorized.

## 3. Decisions and constraints carried forward

1. Keep Track 1 (9.16 Original / 11.9 V3 Canonical) frozen.
2. Do not access, copy, parse, infer from, or use Test/0.15 sample-level data.
3. Do not reopen the isolated manual_audit_manifest.csv.
4. Do not upload or process complete raw aura.txt / tg.txt.
5. Do not treat GT-keypoint Oracle results as deployable image-only inference.
6. Do not call synthetic-coordinate checks real ISAR performance.
7. Do not present the empirical x-scaling relation as proof of the official radar/ISAR generator.
8. Do not start new training, GPU work, or architecture selection until the source and scientific gates are closed and the user explicitly approves.

## 4. Related source artifacts

- ISAR_GSD_project_progress_summary.txt (2026-10-12 snapshot; copied under SOURCES).
- ISAR_GSD_完整科研上下文交接_2026-11-13.md (copied under SOURCES).
- ISAR_GSD_NEW_CHAT_COMPLETE_HANDOFF_20261124.zip (3.92 MB; 443 entries; CRC-valid per prior context; binary not mirrored here).
- ISAR_GSD_HISTORICAL_SOURCE_20261124.zip (612 entries; CRC-valid per prior context).
- ISAR_GSD_HANDOVER_CONTEXT_20261127.md (existing repository path 02_TRACK2/).
- P0_3_V2_REAL_VALIDATION_REPORT_20261127.md (existing repository path 02_TRACK2/).
- ledger_20261127.md (existing repository path 02_CODEX/).

## 5. Missing original transcript material

No original message-by-message transcript for this exact title was returned by the accessible conversation-context or file searches. This dossier is a chronological reconstruction, not a substitute for the raw ChatGPT conversation export. See 06_TRANSCRIPT_RECOVERY_STATUS.md.
