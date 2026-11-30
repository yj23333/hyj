# ISAR-GSD Research Archive

This repository is the migration hub for the user's ISAR-GSD research project.

## Start here

1. Read [Project state and handover](00_START_HERE/PROJECT_STATE_20261130.md).
2. Read the [latest research handover](02_TRACK2_RESEARCH/ISAR_GSD_HANDOVER_CONTEXT_20261127.md).
3. Follow the [new-chat start prompt](00_START_HERE/NEW_CHAT_START_PROMPT.md).
4. Use the [file and evidence index](00_START_HERE/CHAT_MIGRATION_INDEX.md) to locate source documents and understand what is, and is not, included.
5. Check the [GitHub file manifest](00_START_HERE/GITHUB_FILE_MANIFEST_20261130.md) and [original archive inventory](04_ARCHIVE_INVENTORY/ORIGINAL_ARCHIVE_INVENTORY_20261130.md) for provenance and binary packages not mirrored here.
6. For the five requested October–November research conversations, start at [05_CHAT_ARCHIVE/00_READ_ME_FIRST.md](05_CHAT_ARCHIVE/00_READ_ME_FIRST.md).

## Research boundary rules

- Track 1 (9.16 Original / 11.9 V3 Canonical) is frozen and read-only.
- Test/0.15 sample-level data must remain isolated. Do not open, copy, parse, summarize, infer from, or use it for model selection or research decisions.
- Do not reopen or use the isolated `manual_audit_manifest.csv`.
- Do not upload or process complete raw `aura.txt` / `tg.txt` labels.
- Do not start new training until the P0 source/coordinate/semantics gates, Phase 4 mathematical gate, and Phase 5 literature gate are satisfied and the user explicitly approves.
- Keep source facts, derived statistics, historical observations, mathematical deductions, literature claims, and hypotheses clearly separated.
- Never present synthetic-coordinate results as real ISAR performance.

## Evidence status

This repository contains selected research handovers, reports, weekly summaries, and task ledgers. It is **not** a byte-for-byte mirror of the server archive, original datasets, checkpoints, or every historical chat. Each source file retains its original date/version where available. The migration index records provenance and limitations.

## Privacy and publication note

This repository is currently public at the user's direction. It intentionally excludes sample-level held-out data, raw label dumps, checkpoints, and files explicitly marked as isolated or prohibited from redistribution. Review public visibility before adding any further research data.

## Project overview

The task is continuous cross-range GSD estimation (m/px) from a single satellite ISAR image, with emphasis on generalization to unseen GSD. The frozen formal benchmark uses 0.05 / 0.10 / 0.20 / 0.25 m/px as source scales and holds out 0.15 m/px as the Unseen test scale. The active research line is Track 2: data provenance, coordinate semantics, physical identifiability, keypoint uncertainty, and novelty review.
