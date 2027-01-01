# ORBIT — Architecture Decision Records (ADRs)

This document records important technical decisions, alternatives considered, trade-offs, and approval status. Decisions marked **Proposed** require user confirmation before execution.

---

## ADR-001: Primary Agent Framework — Hermes Agent (Provisional) vs. OpenClaw

- **Date:** `2026-12-28`
- **Status:** **Accepted (Provisional)** — re-evaluate only if Phase 1 reveals blockers.

### Context
ORBIT needs persistent memory, modular editable skills, scheduled tasks/reminders, tool calling, and Telegram integration without rebuilding an agent loop from scratch.

### Comparison

| Criterion | Hermes Agent (`NousResearch/hermes-agent`) | OpenClaw (`openclaw/openclaw`) |
| :--- | :--- | :--- |
| **Language / Runtime** | Python (managed via `uv`, Python 3.11+) | TypeScript / Node.js (Node 22/24+) |
| **Primary Focus** | Self-improving assistant, persistent Markdown memory (`MEMORY.md`, `USER.md`), modular `SKILL.md` skills, SQLite FTS5 session search, built-in cron scheduler, Telegram gateway | Multi-channel chat gateway (WhatsApp, Telegram, Slack), browser automation, native Windows Hub companion app |
| **Windows Support** | Native Windows installer (`install.ps1`) & WSL2 (`install.sh`, battle-tested POSIX) | WSL2 recommended & Native Windows (requires Node 22+, Git longpaths, prefers PowerShell 7) |
| **Memory & Skills Fit** | Native Markdown files (`SOUL.md`, `memories/USER.md`, `memories/MEMORY.md`) + `SKILL.md` (`agentskills.io` standard) | Skills/gateway architecture; less aligned with Python AI/data tooling |
| **Extensibility for User** | Python ecosystem matches future electronics/data/PDF/automation scripts | Node.js/TS already installed (`v22.16.0`), stronger native multi-channel desktop Hub |
| **Cost** | Free / open-source (API costs only) | Free / open-source (API costs only) |

### Decision
Proceed with **Hermes Agent** first, as specified in the project direction. Its native Markdown memory (`USER.md`, `MEMORY.md`, `SOUL.md`), `SKILL.md` convention, SQLite FTS5 session store, and built-in cron scheduler align closely with ORBIT's vision. Do **not** install OpenClaw alongside it.

### Revisit Trigger
If Hermes hits blocking Windows stability issues or lacks a critical messaging/automation feature during Phase 1, re-evaluate OpenClaw with explicit trade-offs before switching.

---

## ADR-002: Windows Runtime — Native Windows vs. WSL2 Ubuntu

- **Date:** `2026-12-28`
- **Status:** **Accepted — Option A (Native Windows)**

### Context
This machine has **27.9 GB free on `C:`**, **2.28 GB free on `D:`**, **~5.17 GB free RAM during normal use** (23.41 GB usable total), **WSL engine `2.5.9.0` installed with NO Linux distro**, and **Windows 11 Insider Preview Build `26320`**.

### Comparison

| Criterion | Option A: Native Windows (`install.ps1`) | Option B: WSL2 Ubuntu 22.04/24.04 (`install.sh`) |
| :--- | :--- | :--- |
| **Disk Footprint** | Low (~1–2 GB under `%LOCALAPPDATA%\hermes`) | Medium–High (~5–15+ GB VHD growing over time on `C:`) |
| **RAM Overhead** | Very low (just the Python gateway process, ~150–300 MB) | Higher (WSL2 Linux VM adds ~1–2+ GB baseline unless tuned with `.wslconfig`) |
| **POSIX / Shell Tools** | Occasional Windows path-escaping, CRLF line-ending, or bash-script quirks | Native Linux/POSIX compatibility; officially the most battle-tested Hermes path |
| **GPU Access Later** | Direct native Windows CUDA/Ollama | Works via WSL2 CUDA passthrough, slightly more setup |
| **Startup / Background** | Simpler Task Scheduler / startup script | Requires keeping WSL alive via `systemd` + Windows Task Scheduler + disabling Fast Startup |
| **Complexity for Beginner** | Lower | Moderate (two filesystems: Windows `C:/D:` vs. Linux `/home/...`) |

### Final Decision
User confirmed **Option A: Native Windows**. Revisit Option B (WSL2 Ubuntu) only if Phase 1 hits blocking Windows tool/shell limitations.

---

## ADR-003: Cloud-First Hybrid Inference Strategy

- **Date:** `2026-12-28`
- **Status:** **Accepted — Google Gemini API (Free Tier First → OpenRouter Later)**

### Decision
Use **cloud LLM APIs** for Phases 1–5. Start with **Google Gemini API** (free tier/credits from Google AI Studio) to keep initial cost at ₹0/$0 while building and testing Phases 1–3. Transition to **OpenRouter** (or add it as a secondary provider for model routing) when free-tier rate limits or multi-model needs justify it. Do **not** install Ollama or download local model weights until Phase 6.

### Initial Provider Options (User to Pick One)

| Provider | Cost Profile | Strengths | Considerations |
| :--- | :--- | :--- | :--- |
| **OpenRouter** (Recommended) | Pay-as-you-go (plus free-tier models available) | Single API key accesses Gemini, Claude, GPT, DeepSeek, Llama, Qwen; avoids vendor lock-in; easy future model routing | Requires creating an account and optional small top-up for reliable paid models |
| **Google Gemini API** | Generous free tier (rate-limited) + paid tier | Very cost-efficient for starting out; strong long-context PDF/document support | Locked to Google models unless paired with another key later |
| **OpenAI API** | Pay-as-you-go | Very reliable tool calling | Higher cost per token than Gemini/OpenRouter budget models |

---

## ADR-004: Memory Source of Truth — Avoiding Duplication with Hermes

- **Date:** `2026-12-28`
- **Status:** **Accepted**

### Context
Hermes maintains its own home directory (`%LOCALAPPDATA%\hermes` on Native Windows or `~/.hermes` on WSL2) containing `config.yaml`, `.env`, `SOUL.md`, `memories/USER.md`, `memories/MEMORY.md`, `skills/`, and `state.db` (SQLite + FTS5). Creating a completely separate, disconnected memory system would cause stale, conflicting facts.

### Decision
Define strict authority boundaries (detailed in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)):
- **ORBIT workspace (`d:\Anti gravity\Agent 47 - Orbit`):** Authoritative human-edited documentation, long-form knowledge base, project notes, and custom `SKILL.md` sources (version-controlled in private Git).
- **Hermes runtime home (`D:\Hermes`):** Authoritative runtime config (`config.yaml`), secrets (`.env`), session transcript DB (`state.db`), and concise auto-injected prompt memories (`memories/USER.md` ≤ `1,375` chars, `memories/MEMORY.md` ≤ `2,200` chars — verified in `v1.1.2`).
- Note: `memory.write_approval` is **not** a config key in Hermes `v1.1.2`; approval discipline is enforced via `SOUL.md` safety rules plus keeping `brain/` version-controlled in Git.
- No vector database (Chroma/Qdrant) until plain Markdown + FTS5 proves insufficient (Phase 6).

---

## ADR-005: Defer n8n, Docker, and Vector Databases

- **Date:** `2026-12-28`
- **Status:** **Accepted**

### Decision
- **No Docker** in Phases 0–4 (saves several GB of disk and 2+ GB RAM; unnecessary complexity).
- **No n8n** until Phase 5 (Hermes already includes a built-in cron scheduler for Phase 3 reminders/briefings).
- **No vector database** until Phase 6 (avoid premature infrastructure).

---

## ADR-006: Storage & Backup Allocation

- **Date:** `2026-12-28`
- **Status:** **Accepted**

### Context
Re-verified on `2026-12-28`: **`D:`** was cleaned up to **28.28 GB free** (NVMe SSD), **`C:`** has **27.84 GB free** (NVMe SSD), and external drive **`F:`** (`WD Elements 25A2` USB HDD, **804.96 GB free**) was connected.

### Decision
- **`D:` (28.28 GB free, internal NVMe):** Reserved strictly for critical files that need internal NVMe speed/reliability and cannot live on an external USB drive — ORBIT workspace (`d:\Anti gravity\Agent 47 - Orbit`), Markdown knowledge base, Git repo, and (recommended) Hermes runtime/live SQLite (`D:\Hermes`, using `-HermesHome` / `-InstallDir`) so `C:` isn't crowded either.
- **`C:` (27.84 GB free, internal NVMe):** Windows OS and system apps.
- **`F:` (804.96 GB free, USB HDD "Elements"):** Primary storage for everything that does **not** need to be on internal NVMe — backups (`F:\ORBIT_Backups\`), heavy PDFs/documents, archives, video/3D assets, exports, and future offline model weights/archives (`F:\ORBIT_Data\`). Never run live SQLite DBs directly off USB `F:` to prevent corruption on disconnect.
- **`E:` (44.11 GB free, USB SSD) & `G:` (548.71 GB free, USB HDD):** Leave untouched for user's other files (secondary backup copy optional later).
