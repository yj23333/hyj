# Original archive inventory — 2026-11-30

The following source packages were found in the ChatGPT Library during migration. They are **not all copied into this GitHub repository**. This inventory prevents the curated Markdown migration from being mistaken for a complete binary mirror.

| Source package | Library size | Migration handling |
|---|---:|---|
| `ISAR_GSD_RESEARCH_HANDOVER_PACKAGE_20261126(1).zip` | 57,438,387 bytes | Main handover/evidence package exists in Library; not mirrored to GitHub in this upload. SHA256: `49e0a557b4f809cf2cf3f9bca29fc24ee250640a948efa4508ad0878f7fad798`. |
| `ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS_PART1_OF_2.zip` | 361,694,849 bytes | Large archive volume; not mirrored. SHA256: `d59b612a2e38c2fadb14fa2b8648dc743695d02796b95d2c76e84cf4490e0202`. |
| `ISAR_GSD_RESEARCH_ARCHIVE_FREEZE_20261126_195839_WINDOWS_PART2_OF_2.zip` | 197,273,256 bytes | Large archive volume; not mirrored. SHA256: `28125f65bc1a0eeead5a1d2d2747621e7827edaa0d28205634213dcca2797553`. |
| `ISAR_GSD_P0_3_V2_REAL_VALIDATION_20261127.zip` | 3,831,076 bytes | P0-3 export evidence package exists in Library; report is mirrored, binary package is not. |
| `ISAR_GSD_P0_P4_FINAL_LIGHTWEIGHT_V2_20261124.zip` | 4,278,399 bytes | Frozen Track 1 P0-P4 package exists in Library; not mirrored. SHA256: `24b5b79ee5b76fb56ed715a61793cd6bb3cce7f304d0c6a65718f5de09220b21`. |
| `ISAR_GSD_HISTORICAL_SOURCE_20261124.zip` | 3,019,654 bytes | Historical source archive exists in Library; not mirrored. |
| `ISAR_GSD_D2C_INPUT_20261126.zip` | 185,630,398 bytes | D2-C input package exists in Library; not mirrored. SHA256: `12b00dc04b8eba8c66e355b139052dc5e54ccfcf02227e11ac8dae21da656fe3`. |
| `ISAR_GSD_D2C_INPUT_AUDIT_PACKAGE_20261126.zip` | 47,258 bytes | D2-C audit package exists in Library; not mirrored. |
| `D1_RAW_IMAGES_SHA256_ONLY_20261126.zip` | 25,923,162 bytes | Image package exists in Library; not mirrored. |
| `ISAR_GSD_P0_SOURCE_EVIDENCE_EXPORT_20261126_184600.zip` | 1,608,016 bytes | **Do not repackage or mirror**: handover says it contains complete raw label TXT files; these must remain isolated. SHA256: `5635f3d0411aca76bfad8d0d5e5efd473a3e33aa76ccf5a2ec2c6791841d4771`. |

## Important boundaries

- Do not upload the complete raw `aura.txt` / `tg.txt` files.
- Do not upload or reopen the isolated `manual_audit_manifest.csv`.
- Do not upload any Test/0.15 sample-level material.
- Do not treat the archive integrity audit as proof that every scientific interpretation is correct.
- The 2026-11-27 P0-3 report is mirrored and supersedes the earlier handover's stale "export pending" status.
- If binary evidence packages are added later, use a controlled allowlist and re-check their internal manifests before publication.
