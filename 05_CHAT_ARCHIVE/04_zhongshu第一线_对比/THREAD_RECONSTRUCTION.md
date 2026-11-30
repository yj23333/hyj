# Thread 4 — zhongshu第一线 对比

**Exact thread title:** zhongshu第一线 对比  
**Requested preservation window:** 2026-10-01 to 2026-11-30  
**Recovered evidence window:** 2026-11-09 to 2026-11-24, with earlier baseline context  
**Record type:** reconstructed chronology from project context and formal experiment reports; not a verbatim transcript.

## 1. Thread purpose

Track 1 formal paper comparison: establish a fair, reproducible comparison of continuous GSD estimation methods under strict group-disjoint splits, with multi-seed results, Unseen GSD evaluation, ablations, leave-one-source-GSD-out development, paired statistics and efficiency analysis.

Track 1 is the formal benchmark line. It must remain frozen and must not be modified by Track 2 exploratory work.

## 2. Recovered chronology

### 2026-11-09 — strict comparison scope and exclusion rules

The user specified:
- exclude Train Mean from the formal comparison;
- retain image-based continuous-GSD methods and Ours;
- do not mix historical 9.1 results with strict V3 Canonical results because the historical protocol had group overlap;
- SESN and SiConv historical results would require strict-protocol reruns before being considered comparable.

### 2026-11-13 — six-stage comparison plan

The formal plan ISAR_GSD_后续横向对比实验执行计划_2026-11-13.md defined:
A. freeze and audit V3 Canonical, splits, I/O, labels and adaptation;
B. migrate SiConv and SESN to the strict protocol;
C. add independent methods, prioritizing LISE (2021) and the 2025 Neural Network Assessment paper;
D. run at least seeds 42/43/44 and check input/fairness conditions;
E. use source-GSD leave-one-out development validation while preserving the already observed 0.15 set as a fixed report set;
F. produce method, scale-backbone transfer, ablation, subgroup error and reproducibility reports.

The plan distinguished:
- independent paper-method comparisons;
- transfer of scale-representation backbones;
- ablation studies.
These categories must not be counted as interchangeable methods.

### 2026-11-17 — V3 Canonical seed42 comparison

The recovered summary reports four methods in the seed42 V3 Canonical comparison:
- ResNet18 regression;
- Regression Tree CNN adaptation;
- PatchMSDNet adaptation;
- 9.16 Original (Ours).

Unseen 0.15 MAE:
- ResNet18: 0.069857;
- Regression Tree CNN: 0.055970;
- PatchMSDNet: 0.017409;
- Ours: 0.017692.

Nearest-level accuracy:
- Ours: 79.17%;
- PatchMSDNet: 75.69%.

LISE FIX2 code and tests had passed, but at that checkpoint no formal result was available. NNA25/SatDINO were blocked by provenance/implementation gates.

### 2026-11-18 — six-method comparison extension

The recovered summary records two additional independent adaptations:
- LISE FIX2: Seen/Unseen MAE 0.007342 / 0.027043;
- LEVIRDet-GSD scratch adaptation: Seen/Unseen MAE 0.009246 / 0.026964.

These are independent adaptations, not official pretrained reproduction. The final formal comparison was later expanded to six methods × three seeds.

### 2026-11-24 — formal three-seed completion and frozen handover

The final handover records six methods, each with seeds 42/43/44, totaling 18 formal model runs:
1. ResNet18 Regression;
2. Regression Tree CNN adaptation;
3. PatchMSDNet clean-room ISAR adaptation;
4. LISE FIX2 (official-source PyTorch port with numerical repair);
5. LEVIRDet-GSD scratch adaptation;
6. 9.16 Original (Ours).

Additional completed work:
- six ablation configurations across four source-GSD leave-one-out folds (24 runs);
- paired bootstrap and statistical comparisons;
- Aura/TG stratified errors;
- source-bin bias and generalization-gap analysis;
- efficiency timing and fairness audit;
- paper-ready Chinese/English tables, plots and captions.

The final formal conclusion was that 9.16 Original and PatchMSDNet were close on Unseen MAE; paired bootstrap did not support a statistically significant win for either. The correct wording is “close / no supported significant difference,” not a claim that Ours decisively wins.

### 2026-11-24 — corrected CSV pairing and audit

The handover reports a repaired sample_id formatting mismatch that had produced zero paired rows. The final paired table had 144 rows, zero duplicate keys, and tests passed. Formal canonical configs, run provenance and SHA256 were archived.

## 3. Historical SiConv/PCGrad comparison — separate evidence class

The retrieved context includes a historical SiConv+PCGrad seed42 result:
- Unseen accuracy 84.49%;
- Unseen MAE 0.01391;
- +2.91 percentage points in Unseen accuracy and about 11.45% lower MAE relative to its SiConv baseline.

This result belongs to a historical protocol / separate experiment lineage and requires strict-protocol multi-seed confirmation before being compared to the frozen six-method V3 table. It must not be inserted into the formal six-method ranking as if protocol-identical.

## 4. Method identity and reporting rules

- PatchMSDNet is a clean-room ISAR adaptation unless the exact official source/run linkage is independently verified.
- Regression Tree CNN is an adapted implementation, not automatically the exact original architecture/training setup.
- LISE FIX2 is a repaired port/adaptation; FIX1 had numerical divergence due to the target/MAPE behavior.
- LEVIRDet-GSD is a scratch adaptation, not a pretrained official model.
- Train Mean is excluded from the formal comparison.
- Historical 9.1 results with group overlap are references only.
- A single seed cannot support a significance claim.
- 0.15 is a fixed report-only Unseen set, not a development/tuning set.

## 5. Primary source artifacts

- ISAR_GSD_GPT_READABLE_HANDOFF_20261124.md — existing repository path 01_TRACK1/.
- ISAR_GSD_后续横向对比实验执行计划_2026-11-13.md — copied under SOURCES.
- ISAR_GSD_完整科研上下文交接_2026-11-13.md — copied under SOURCES.
- ISAR_GSD_WORK_DETAIL_20261111_20261127.md — existing repository path 01_TRACK1/.
- WEEKLY_REPORT_2026-11-10.md and WEEKLY_REPORT_2026-11-27.md — existing repository path 01_TRACK1/.

## 6. Missing original transcript material

No original turn-by-turn transcript for the exact title was retrieved. This dossier preserves the known decisions and reported metrics while distinguishing formal results from historical reference values. See 06_TRANSCRIPT_RECOVERY_STATUS.md.
