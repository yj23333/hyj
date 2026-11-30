# ISAR-GSD project state — migration snapshot 2026-11-30

**Evidence cut-off:** Latest research evidence available in this migration is dated 2026-11-27. The repository migration itself began on 2026-11-30. Do not infer additional experiments after 2026-11-27 unless new source evidence is added.

## 1. One-sentence status

Track 1's formal benchmark is frozen; Track 2 has completed substantial source, geometry, uncertainty, and literature diagnostics, but the project-level P0 / Phase 4 / Phase 5 gates remain blocked or partial. No Phase 6 architecture selection or new training is authorized.

## 2. Track 1 — frozen formal benchmark

- Formal method family: 9.16 Original / 11.9 V3 Canonical.
- Six methods × seeds 42/43/44 = 18 formal model runs.
- Formal source GSDs: 0.05, 0.10, 0.20, 0.25 m/px.
- Formal Unseen target: 0.15 m/px. This is a held-out test scale and must not be accessed for new research decisions.
- 9.16 Original Unseen MAE: 0.017688 ± 0.001019 m/px.
- PatchMSDNet adaptation Unseen MAE: 0.018230 ± 0.000756 m/px.
- Paired bootstrap does not support a statistically significant win for either method. Report them as close; do not overclaim.
- The formal benchmark, checkpoints, configs, predictions, splits, and paper results are read-only. Never patch or replace them with Track 2 experiments.

## 3. Track 2 — latest evidence status

### P0: data, coordinate, semantics, physical generation chain

- P0-1/2 upstream label/data provenance: **BLOCKED / PARTIAL**. Exact 9.1 `prepare_data.py` and `run_prepare.sh` remain unavailable. 10.12 metadata original is missing; only a previously recorded SHA identity is available. The 11.3 manifest provides Train/Validation file hashes that match the canonical files, but the archived 11.3 CSV originals are not present for direct byte comparison. Keep this distinction explicit.
- Coordinate contract: 512×512 source frame, center (256,256), center-relative coordinates, y-down are recorded in the available contract. Track 1 uses `/224`; historical P7 uses `/256`. This is a high-confidence coordinate-scale inconsistency risk, but exact upstream label exporter is missing; do not call it a proven historical training bug and do not modify the frozen baseline.
- P0-4 keypoint physical semantics: **BLOCKED**. Configured point numbering / edge groups are known, but authoritative manual/CAD confirmation of physical corner identities, panel correspondence, long-edge mapping, and visibility rules is missing.
- TG Validation anomaly: current Validation evidence confirms one 4-point record; exact same-state Aura comparison image is missing. Do not repair, remove, or infer its label.
- P0-5 official ISAR generation chain: **MISSING / BLOCKED**. No source has been verified as the official Aura/TG ISAR generator and radar processing chain. Optical renderers and third-party projects are candidates only, not substitutes.
- The metric/physical anchor required to identify absolute GSD independently remains unresolved.

### P0-3 V2 — actual Validation heatmap export

**This was completed on 2026-11-27 and supersedes the earlier handover text that still described the export as pending.**

- Three frozen P7 seeds (42/43/44); 335 Validation images per seed; 1,005 image forwards.
- 1,988 valid keypoints per seed; 5,964 effective points total.
- All 335 Validation image hashes matched independent manifests; CSV and checkpoint/source identities were checked.
- SoftArgmax reproduction max difference was 0.0 for all three seeds.
- No raw heatmaps were retained; exported statistics and checksums were delivered.
- Decision: heatmap-derived inverse-variance weighting is **NO-GO** under the current proxy. Spread/entropy does not reliably outperform sigmoid peak, especially for TG; ellipse area is epsilon-sensitive. Do not use heatmap covariance inverse, `kp_conf`, or GT-support as a downstream geometry weight.
- This does not close P0-1/2/4/5 or the overall physical identifiability problem.

### D2 / geometry

- D2-A/B: completed on a stratified 180-pair diagnostic subset; do not describe as a 2,000-pair full re-analysis.
- D2-C V2.2: 6,030 frozen-model Validation predictions; input interventions show absolute calibration sensitivity and some ranking stability, not causal proof of a radiometric shortcut or proof of physical geometry learning.
- D2-D: GT coordinate laws, frozen predictions, and P7 diagnostics completed. GT labels show a strong empirical horizontal-scale relation; frozen predictions do not preserve that relation well.
- P7: historical equivariance experiment failed as a reliable improvement; keypoint quality deteriorated. Do not revive it or reuse its loss weights without a new scientific gate.
- D2-E: 5,000 synthetic coordinate trials; algebraic properties only, not real ISAR performance.
- D2-F: zero-mean Helmert/orthogonal contrast representation; a mathematical design, not a model-performance result. Pairwise differences remove common translation but introduce correlated/noise sensitivity; shape-only loses absolute scale.

### Phase 4 — mathematical identifiability

- Phase4A: conditional EIV/profile-GLS derivation and synthetic identity checks completed.
- Phase4B1/B2: conditional propagation and covariance estimability protocols completed; actual Validation residual covariance diagnostics later completed.
- Phase4B2-R: 387 group×scale-pair records / 1,161 repeated seed-pairs analyzed; covariance-aware shrinkage improved Gaussian log score in one diagnostic but worsened relative-scale error for TG; full covariance was ill-conditioned and worse for scale. No covariance weighting approved.
- Phase4C1/C2: conditional identifiability, gauge, anchor perturbation, and conditioning analyses completed on synthetic cases; physical anchor remains blocked.
- Phase4D1/D2: conditional representation equivalence/contamination analysis and frozen Validation robust-representation diagnostics completed. TG median-based pair representation showed a bounded-loss benefit in the analyzed diagnostic; Aura had no consistent benefit. No architecture decision follows.
- Phase4 Gate synthesis is complete, but **project-level Phase 4 is NOT PASSED / BLOCKED** because P0 source/semantic/physical anchors and deployable reliability remain unresolved.

### Phase 5 — literature review

- Targeted literature work has progressed through Phase5-13.
- The cumulative working matrix contains 27 unique entries; this is a targeted review, not a systematic database review.
- Prior art already includes ISAR cross-range/azimuth scaling with feature matching and RANSAC (Xu et al., 2014), satellite ISAR processing chains (Anger et al., 2024), physical range/cross-range resolution relationships (Czerwinski & Usoff, 2014), and CAD/EM/ISAR plus multi-frame pose regression (Guo et al., 2024).
- PatchMSDNet full text remains inaccessible in the reviewed source path (publisher fetch 403); its public code identity/license/official linkage are not fully confirmed.
- Akei et al. (1993) was located as a purchase-only journal listing; full text remains unavailable.
- Phase5 Gate synthesis is complete, but **project-level Phase 5 remains BLOCKED / PARTIAL**. Do not claim systematic novelty clearance.
- CSGE-Net is not an approved or finalized architecture.

## 4. Current next actions

1. Obtain exact 9.1 preparation scripts and approved, sample-free schema / coordinate documentation; verify 10.12 metadata identity only within the allowed boundary.
2. Obtain the official ISAR generator and radar/processing parameter schema, without running it or exporting sample data.
3. Obtain human/CAD confirmation of Aura/TG keypoint physical semantics and panel/edge mapping.
4. Resolve baseline source/run identity gaps from static, non-sample-level provenance only.
5. Lawfully obtain the missing full texts and continue the literature matrix; do not bypass access controls.
6. Reassess project-level Phase 4 and Phase 5 gates only after evidence arrives.
7. Only after all scientific gates pass and the user explicitly authorizes it may a new independent Phase 6/7 architecture and training project begin.

## 5. Hard boundaries

- No Test/0.15 sample-level access, copying, parsing, inference, statistics, tuning, validation, or architecture selection.
- Do not reopen, quote, analyze, or reuse the isolated `manual_audit_manifest.csv`.
- Do not upload or process complete raw `aura.txt` / `tg.txt` label files.
- Do not alter Track 1, its checkpoints, splits, configs, predictions, or results.
- No new training, inference, GPU job, or model selection without a separately approved protocol.
- No full-project archive dumps. Use explicit file allowlists and record provenance.
- Preserve the 2026-11-26 boundary incident disclosure in future handovers.

## 6. Primary source documents in this repository

- `01_TRACK1/ISAR_GSD_WORK_DETAIL_20261111_20261127.md`
- `01_TRACK1/ISAR_GSD_GPT_READABLE_HANDOFF_20261124.md`
- `02_TRACK2/ISAR_GSD_HANDOVER_CONTEXT_20261127.md`
- `02_TRACK2/P0_3_V2_REAL_VALIDATION_REPORT_20261127.md`
- `02_TRACK2/PROJECT_MASTER_CONTEXT_20261126.md`
- `02_TRACK2/ISAR_GSD_ARCHIVE_AUDIT_REPORT_20261126.md`
- `02_CODEX/ledger_20261127.md`
- `02_CODEX/NEXT_ACTION_20261127.md`

When source documents disagree, prefer the later dated, directly relevant execution report. In particular, the P0-3 V2 report dated 2026-11-27 supersedes the earlier handover's pending status for real Validation export.
