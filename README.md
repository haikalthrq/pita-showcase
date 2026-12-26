# Pita — Public Technical Showcase

**Live Deployment:** [https://pita.haikalathaya.cv](https://pita.haikalathaya.cv) *(Login-protected personal/invited web app)*  
**Codebase Status:** Private repository · Active deployment  
**Role:** Architecture, Specification, QA & Release Verification (`Haikal Thoriq Athaya`)

---

## Overview

**Pita** is a lightweight, **zero-npm-dependency** audio transcription web application built on **Node.js (>= 22.9)** and **FFmpeg**, powered by **Whisper Large V3 Turbo** (`@cf/openai/whisper-large-v3-turbo`) on Cloudflare Workers AI.

It is designed to run cleanly behind an HTTPS reverse proxy (including Cloudflare Free's 100 MB per-request limit) while supporting audio/video files up to **200 MiB** and preserving user privacy by leaving zero audio or transcript files on disk after a request finishes.

---

## Architecture & Processing Flow

```mermaid
flowchart LR
    UI[Browser Client<br/>Upload up to 200 MiB / 5-min Mic] -->|<=16 MiB direct or<br/>16 MiB chunks via /api/uploads| PROXY[HTTPS Reverse Proxy<br/>Host + X-Pita-Client-IP]
    PROXY --> AUTH[Node.js Server Zero-Dep<br/>scrypt Auth + Per-IP Rate Limit]
    AUTH --> TMP[Private Ephemeral Temp Dir]
    TMP --> FF[FFmpeg Slicer<br/>Sequential <=2-min Chunks + Optional VAD]
    FF --> CF[Cloudflare Workers AI<br/>Whisper Large V3 Turbo]
    CF --> OUT[Editable Transcript<br/>TXT / SRT / VTT Export]
    TMP -.->|Auto-delete on finish / error / abort| CLEAN[Zero Audio/Text on Disk]
```

**Core Capabilities:**
- **Zero external npm dependencies:** Pure Node.js standard library + `ffmpeg` binary.
- **Chunked large uploads:** Files above `16 MiB` upload sequentially in `16 MiB` parts (`/api/uploads`) to stay compatible with reverse proxies and Cloudflare's `100 MB` request cap up to a `200 MiB` file limit, with abort support.
- **Ephemeral processing:** Uploads live only in a private temporary directory sliced into ≤2-minute segments for Whisper inference and deleted immediately on completion, failure, or cancellation.
- **Multi-user security & admin telemetry:** `scrypt` password hashing (16-byte random salt + 32-byte key), per-IP login throttling behind reverse proxy headers (`X-Pita-Client-IP`), multi-origin validation (`PITA_ORIGIN`), and `/admin` session/usage management logging metadata only (`usage.ndjson`, zero audio/transcript content).

See [docs/architecture.md](docs/architecture.md) for detailed design trade-offs.

---

## Automated Testing & Live QA Evidence

- **4 local mocked unit-test suites (`npm test`)** running with **zero live Cloudflare quota consumption**:
  - `auth.test.js` (6 tests): API auth gating, session issuance/revocation, per-IP proxy throttling, multi-origin & multi-user login
  - `server.test.js` (4 tests): upload validation, forwarding audio & options, chunked upload flow, cancellation handling
  - `admin.test.js` (3 tests): `/admin` user management, instant session revocation, Workers AI usage logging, `PITA_DATA_DIR` persistence
  - `app.test.js` (1 test): frontend stale-transcript cleanup, user edit preservation, VTT blank-line formatting
- **Transparent QA Log (3 real issues tracked from live & repo audits):**
  - `#1` *(Closed)* — VTT downloads emitted per-word cues with leading spaces, inconsistent with per-sentence SRT output (caught on live 7-second sample QA).
  - `#2` *(Closed)* — Stale transcript persisted in the UI after deleting or replacing the loaded audio file.
  - `#3` *(Open — tracked)* — Admin-created accounts disappear silently after restart when `PITA_DATA_DIR` is unset, and usage metadata logs prior to upstream AI completion.

Full test breakdown and sanitized QA records: [docs/qa-and-testing.md](docs/qa-and-testing.md).

---

*This showcase repository intentionally excludes proprietary source code, credentials, and private deployment configs. Built via a specification-driven agentic workflow with human-owned specs, live black-box QA, and mocked regression verification.*
