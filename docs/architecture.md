# Pita — Architecture & Engineering Trade-offs

## 1. Key Engineering Decisions

| Decision | Choice Made | Why (Trade-off Accepted) |
| :--- | :--- | :--- |
| **Runtime Dependencies** | Zero npm dependencies (Node.js >= 22.9 stdlib + FFmpeg) | Eliminates dependency churn and supply-chain bloat for a focused single-server tool; requires writing explicit multipart, auth, and rate-limit helpers (covered by unit tests). |
| **Proxy-Safe Large Uploads** | Automatic `16 MiB` chunked uploads via `/api/uploads` for files > `16 MiB` (up to `200 MiB`) | Works cleanly behind Cloudflare Free (`100 MB` request limit) without requiring paid proxy tiers or direct cloud bucket credentials in the browser. |
| **Whisper Duration Limits** | Sequential FFmpeg slicing into ≤2-minute chunks + optional silence skipping (VAD) | Keeps Workers AI payloads bounded and predictable; trades parallel chunk latency for simpler memory bounds and clean abort handling. |
| **Privacy by Default** | Ephemeral private temp directories deleted on finish/error/abort; results live in browser tab only | Prevents sensitive voice recordings or transcripts from accumulating on VPS disk; users must export TXT/SRT/VTT before closing the tab. |
| **Authentication** | Loopback-only by default; HTTPS origin (`PITA_ORIGIN`) activates mandatory `scrypt` login (`16B salt : 32B hash`) + proxy IP throttling | Safe local development without friction, strict fail-closed auth whenever exposed publicly. |

## 2. Persistence & Telemetry Boundary

When `PITA_DATA_DIR` is configured on the host, Pita persists only:
- `users.json` — salted `scrypt` credentials and account metadata managed via `/admin`
- `usage.ndjson` — lightweight Workers AI usage metadata (timestamps, account, call metadata) with **zero audio bytes and zero transcript text**

## 3. Known Limitations (Tracked Openly)

- In-browser microphone recording is capped at 5 minutes (longer recordings should be uploaded as files up to 200 MiB).
- Without `PITA_DATA_DIR`, admin-created accounts remain in memory only and reset on process restart (tracked in QA issue `#3` for explicit UI warning and persistence guard).
