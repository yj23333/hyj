# Transcript recovery status — five ISAR-GSD conversations

**Audit date:** 2026-11-30  
**Requested scope:** five exact ChatGPT conversation titles, primarily 2026-10-01 onward.

## 1. Result

The five requested threads have been reconstructed as separate chronological dossiers under 05_CHAT_ARCHIVE. The following source types were available:
- prior-conversation summaries and selected remembered user/assistant turns;
- Library handover documents, weekly reports, source audits and experiment plans;
- existing project reports and Codex execution ledgers;
- a legacy GitHub project repository with weekly report files.

**No complete verbatim transcript for any of the five exact ChatGPT thread titles was returned by the accessible sources in this recovery pass.** The five dossier files therefore carry the label “reconstructed chronology — not a verbatim transcript.” They preserve available facts, decisions, dates, files and boundaries without inventing missing messages.

## 2. The referenced 188-turn archive

The source document ISAR_GSD_WORK_DETAIL_20261111_20261127.md reports an artifact named:

- File: ISAR_GSD_CONVERSATION_PLAN_RESULT_ARCHIVE_20261124.zip
- Reported contents: 188 conversation turns, 19 pages, 9 plan-result mappings, 4 embedded ZIPs, and 1,761 scanned text files.
- Reported SHA256: a18ca954bb08771384db0874a7d99548d20ffc5b32b0e72e29657e5303c9f2bf

The exact ZIP was not found as a standalone file in the accessible Library listing or search results during this migration. It may have been stored in a local workspace or nested archive, but that was not established. The hash and contents above are transcribed from the work-detail report and have **not** been independently recomputed in this migration.

If the user has this exact ZIP locally, uploading it would be the highest-value next step. It may contain the plan/result chronology needed to improve the five dossiers.

## 3. What does not count as the ChatGPT transcript

- CODEX_HANDOFF.md and files under the user's .codex directory are Codex session/project records, not automatically the ChatGPT conversations with these five titles.
- Research handover ZIPs, project summaries, weekly reports and experiment ledgers are derived project artifacts, not the original chat transcript.
- The five reconstructed Markdown dossiers are not exact message-by-message transcripts.
- The 2026-11-27 work-detail document covers four named ISAR research sessions (“新竹县1”, “新主线2”, “zongshu项目新主线”, and a source-recovery session); it does not prove that those are identical to the five requested titles.

## 4. Best route to exact transcripts

Use ChatGPT account data export to obtain the original conversation data, then provide the export ZIP or the conversations.json file. The export should be searched for the five exact titles and filtered to messages from 2026-10-01 through 2026-11-30. Only those five conversations should be extracted into this public repository; unrelated conversations from the account export should not be copied.

When the export is available, create one raw JSON file and one readable Markdown transcript per thread, preserving:
- exact conversation title and conversation ID (if present);
- message timestamps and order;
- original user and assistant message text;
- tool messages and tool outputs where included;
- attachment names and IDs, without inventing unavailable binary attachments;
- explicit notes where attachments are no longer downloadable or where content was truncated.

Do not replace the reconstructed dossiers; retain them as navigation/decision summaries and add the exact transcripts beside them.

## 5. Exact-transcript recovery route

The most reliable route is to export the original account's ChatGPT history rather than infer messages from Codex logs or project summaries.

On ChatGPT web:
1. Open the profile menu.
2. Select Settings.
3. Select Data controls.
4. Under Export data, choose Export.
5. Confirm the export.
6. When the email/SMS notification arrives, download the ZIP while signed into the same account.

The export can take up to 7 days; the download link from Settings expires after 24 hours. The ZIP contains conversation data in JSON (often conversations.json, or numbered JSON files for larger exports), plus other account data and an export viewer. See the official [OpenAI Help Center instructions](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data).

**Privacy warning:** this ChatGPT account has been used by multiple people. The full export may contain conversations unrelated to these five ISAR-GSD threads. Do not publish the full export ZIP or the full conversations.json. Provide the export privately for filtering; only the five exact requested conversations and their relevant attachments should be extracted into this public repository.

If the Settings export is unavailable, the OpenAI Privacy Portal also supports a consumer-account data request. The export is a reference archive, not a full account merge: uploading it to another account does not recreate the old conversations as separate sidebar chats. See [transferring exported conversations between accounts](https://help.openai.com/en/articles/9106926-transferring-conversations-from-1-chatgpt-account-to-another-chatgpt-account).

## 6. Current confidence

| Item | Status |
|---|---|
| Five exact titles | Confirmed by user |
| October-to-November scope | Confirmed by user |
| Separate chronology dossiers | Created |
| Main research handover files | Recovered and copied or already present in repository |
| Original 188-turn plan-result archive | Referenced, not located as standalone accessible file |
| Complete verbatim transcript of each exact title | Not retrieved |
| Full binary attachment migration | Partial; inventory records large packages not mirrored |
