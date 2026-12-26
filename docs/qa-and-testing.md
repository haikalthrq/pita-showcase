# Pita — Automated Test Coverage & Sanitized QA Log

## 1. Local Mocked Unit Test Suites (`npm test`)

All unit tests mock Cloudflare Workers AI responses locally so regressions can be verified repeatedly without spending API quota or requiring network access.

| Test File | Tests | Verified Behaviors |
| :--- | :---: | :--- |
| `auth.test.js` | 6 | Blocks unauthenticated API access; issues and revokes sessions; enforces login attempt rate limits per `X-Pita-Client-IP`; parses comma-separated `PITA_ORIGIN` and `PITA_USERS` alongside default `PITA_USERNAME`. |
| `server.test.js` | 4 | Validates file uploads and options; forwards valid audio payloads; handles multi-part `16 MiB` chunked uploads for large files; propagates request cancellation cleanly. |
| `admin.test.js` | 3 | Admin panel creates/updates accounts, revokes active sessions immediately, records Workers AI usage metadata, and persists state under `PITA_DATA_DIR`. |
| `app.test.js` | 1 | Frontend clears stale transcripts and status banners on audio change, preserves active user edits, and prevents duplicated blank lines in VTT output. |

## 2. Sanitized Live & Repository QA Log

| Issue | Date | Status | Source | Summary & Verification |
| :--- | :--- | :---: | :--- | :--- |
| **`#1`** | 2026-12-13 | **Closed** | Live QA (`pita.haikalathaya.cv`, 7s sample audio) | **VTT vs. SRT formatting mismatch:** SRT exported sentence-level cues while VTT exported per-word cues prefixed with leading spaces. Verified in both downloaded files and source code; fixed with regression check in `app.test.js`. |
| **`#2`** | 2026-12-13 | **Closed** | Live QA (`pita.haikalathaya.cv`, zero extra AI calls) | **Stale transcript persistence:** Removing or replacing an audio file left the previous transcript and export buttons active in the UI. Fixed and covered by `app.test.js`. |
| **`#3`** | 2026-12-17 | **Open** | Repo audit (`1866c54`, re-verified 2026-12-18) | **Admin persistence warning & usage timing:** (1) Admin-created accounts vanish silently on restart if `PITA_DATA_DIR` is unset; (2) Workers AI usage metadata logs before upstream call completion. Tracked as minor operational defects. |
