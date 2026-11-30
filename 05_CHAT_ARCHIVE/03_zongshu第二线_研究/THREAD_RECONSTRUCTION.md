# Thread 3 — zongshu第二线 研究

**Exact thread title:** zongshu第二线 研究  
**Requested preservation window:** 2026-10-01 to 2026-11-30  
**Recovered evidence window:** 2026-11-09 to 2026-11-27, with earlier project context from October  
**Record type:** reconstructed chronology; not a verbatim transcript.

## 1. Thread purpose

This is the Track 2 scientific research thread: model-mechanism analysis, mathematical and physical geometry, cross-GSD consistency, keypoint semantics and uncertainty, identifiability of absolute GSD, literature novelty review, and deciding what evidence must exist before a new architecture can be trained.

Track 2 is independent from the frozen Track 1 comparison line. Results from the two tracks must not be blended.

## 2. Recovered chronology

### 2026-11-09 — server and P6 counterfactual run context

The thread context records:
- image path: /home/lcwt/SSD1/hyj/z/data/images;
- active engineering project path: /home/lcwt/SSD1/hyj/z/11.8;
- earlier /SSD1/hyj/data path was corrected and rejected;
- preflight confirmed Train/Validation/config, seven core source files, CUDA PyTorch 2.1.0+cu121, and P6 seeds 42/43/44 checkpoints;
- GPU2 was occupied and needed explicit mapping before any launch;
- P6 counterfactual work used frozen P6, three seeds, 32 fixed batches, and 5/10/20% gradient budgets; no optimizer/checkpoint/Test-set access was permitted.
The exact output artifact was 11.8_P6_Counterfactual_Server_Run.zip.

### 2026-11-24 — formal Track 2 separation and historical source review

The user explicitly separated:
- Track 1: formal paper comparison, frozen;
- Track 2: mathematical model derivation and innovation/optimization.

The historical source archive ISAR_GSD_HISTORICAL_SOURCE_20261124.zip was reported as 612 entries and CRC-valid. P2/P6/P7, UPGC and Geometry V2 sources were located; independent P11 source was not found. The project still lacked complete raw data, checkpoints/weights in that archive, and a verified official ISAR generator.

The research audit reviewed 9.16/V3, P6/P7/P11 and related modules. The recovered summary lists scientific concerns:
- scale identifiability;
- possible satellite/pose shortcuts;
- GRL not necessarily constraining the final GSD output;
- cyclic supervision of x-resolution;
- residual information in ablations;
- lack of positive examples for a 0.15 classification head.
The recommended sequence was Phase A geometry/data audit, then theory/gradient-path review, then controlled experiments. No new training was authorized at that point.

### 2026-11-24 — candidate clean-room architecture discussion

A clean-room ISAR-DMSNet v1 concept was proposed, not approved as a final method:
- five-patch 112×112 sampling;
- directional convolution branches with horizontal and vertical kernels from 1×3 through 1×9 and 3×1 through 9×1;
- two stages;
- dynamic fusion;
- position-aware pooling.

This is a historical design proposal only. It is not evidence of an implemented or trained model, and it must not be retroactively described as the final architecture.

### 2026-11-25 — H1 and image-level scale relation

H1 tested whether correctly proportional image scaling better aligns same-state cross-GSD image pairs. Train/Validation results strongly favored the tested correct-scaling transform over no scaling and reverse scaling, but the overall scientific claim remained LIMITED_SUPPORT due to channel degeneracy, unresolved coordinate semantics, and missing official generation-chain evidence.

### 2026-11-26 — source/coordinate, radiometry, geometry and uncertainty work

The Track 2 work expanded into:
- P0 provenance and coordinate audit;
- D1 input and source checks;
- D2-C radiometry/intervention diagnostics;
- D2-D keypoint prediction geometry and residual diagnostics;
- D2-E synthetic loss-behavior checks;
- D2-F zero-mean contrast / Helmert representation design;
- Phase 4 conditional EIV/profile-GLS, uncertainty propagation, covariance estimability, physical-anchor identifiability, and conditioning;
- Phase 5 targeted literature review.

The D2-F design distinguishes three roles:
1. shape-invariant descriptor for structural identity/correspondence;
2. zero-mean contrast geometry for relative scale;
3. an independent physical anchor/calibration mechanism for absolute GSD.

Pairwise differences remove common translation but have correlated edge errors; shape-only representations discard absolute scale. Neither by itself solves single-image absolute GSD.

### 2026-11-27 — Phase 4/5 gate status and next evidence request

The Codex ledger records:
- Phase 4 synthesis complete, project-level gate NOT PASSED / BLOCKED;
- Phase 5 targeted review through Phase5-13, 27 unique matrix entries, project-level gate BLOCKED / PARTIAL;
- P0-1/2/4/5 still blocked or incomplete;
- no Phase 6, no new training, no new formal evaluation;
- next action is source-only evidence: exact 9.1 preparation scripts, metadata identity, official generation chain and physical keypoint semantics; plus lawful full-text acquisition for literature gaps.

## 3. Important scientific distinctions

- 9.16's 9-dimensional geometry-conditioned regression is a learned statistical mapping, not an analytic ISAR inversion.
- UPGC physical Oracle used GT keypoints and assumed dimensions; it is not deployable image-only inference.
- Geometry V2 unit tests do not establish scientific model performance.
- P6 validation MAE improvement is not proof of Unseen 0.15 performance improvement.
- P7 equivariance diagnostics showed a keypoint/geometry gradient conflict and should not be casually revived.
- The H1 image-pair evidence is limited-support and does not prove the official radar generation chain.
- Synthetic derivations and simulations are conditional mathematical checks, not real ISAR performance.

## 4. Research boundaries

- Track 1 remains frozen.
- Test/0.15 sample-level content must remain isolated.
- Do not reopen manual_audit_manifest.csv.
- Do not upload/process complete raw aura.txt/tg.txt.
- No new training, inference, GPU job, or architecture selection until P0, Phase 4, and Phase 5 gates pass and the user explicitly authorizes it.
- Candidate CSGE-Net / ISAR-DMSNet or other names must not be treated as finalized architecture decisions.

## 5. Key artifacts

- ISAR_GSD_新对话研究交接总纲_20261124.md — existing repository path 02_CODEX/.
- ISAR_GSD_HANDOVER_CONTEXT_20261127.md — existing repository path 02_TRACK2/.
- D2F_ZERO_MEAN_CONTRAST_AND_UNCERTAINTY_DESIGN_20261126.md — existing repository path 02_TRACK2/.
- PHASE5_9_LOCAL_PROGRESS_20261127.md — existing repository path 02_TRACK2/.
- ledger_20261127.md and NEXT_ACTION_20261127.md — existing repository path 02_CODEX/.
- ISAR_GSD_HISTORICAL_SOURCE_20261124.zip — 3,019,654 bytes in Library; not mirrored as a binary file.

## 6. Missing original transcript material

No verbatim transcript for this exact title was retrieved. The dossier combines available thread-specific summaries and source artifacts, and clearly marks proposals vs completed work. See 06_TRANSCRIPT_RECOVERY_STATUS.md.
