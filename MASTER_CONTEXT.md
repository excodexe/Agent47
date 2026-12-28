# ORBIT — Master Context

This document is the persistent context anchor for Project ORBIT. Any new work session should read this file together with [PROJECT_STATUS.md](PROJECT_STATUS.md) and [DECISIONS.md](DECISIONS.md) before making changes.

---

## 1. Project Vision & Non-Goals

ORBIT is a personal AI assistant intended to evolve into a personal AI operating system:

- Task, schedule, commitment, reminder, and accountability management.
- Brainstorming, ideation, conceptualisation, and problem-solving.
- Understanding projects, business activities, interests, and long-term goals.
- Web, GitHub, and documentation research.
- Modular capability growth via editable skills.
- Searching and maintaining a personal knowledge base (Markdown, PDFs, notes, project files).
- Controlled external integrations and automations.
- Eventually: voice interaction, desktop/mobile interfaces, and proactive recommendations.

**Non-goals (for now):**

- No basic throwaway chatbot.
- No premature Docker, n8n, vector databases (Qdrant/Chroma), or multi-agent frameworks.
- No building every domain-specific workflow before the general assistant works reliably.

---

## 2. Verified Hardware & Environment Reality

Verified on `2026-12-28` via Windows PowerShell and `nvidia-smi` (replacing earlier estimates):

| Component | Original Estimate | Verified Actual | Impact |
| :--- | :--- | :--- | :--- |
| **OS** | Windows 11 | Windows 11 Home Insider Preview Single Language (Build `26320`) | Insider builds may occasionally introduce driver/WSL quirks. |
| **CPU** | AMD Ryzen 7 5800HS | AMD Ryzen 7 5800HS (8 cores / 16 threads) | Strong enough for orchestration, Python, SQLite, light automation. |
| **RAM** | 16 GB | **23.41 GB usable** (24 GB physical; ~0.5 GB reserved for iGPU); **5.17 GB free** during check | Better ceiling than assumed, but typical background usage consumes ~18 GB. Avoid heavy daemons. |
| **Internal Storage** | 256 GB SSD | **INTEL SSDPEKNU512GZ** (476.94 GB NVMe SSD) split into `C:` (238.10 GB, **27.9 GB free**) and `D:` (215.64 GB, **2.28 GB free**) | **Critical constraint:** `D:` is nearly full; `C:` is tight. |
| **External Drives** | Not listed | `E:` (`cablet MD202` USB SSD, 232.2 GB, **44.11 GB free**); `G:` (`WD Elements 2621` USB HDD, 931.48 GB, **578.67 GB free**) | Good for backups/archives (`G:`), NOT reliable for live WSL VHDs or active SQLite DBs if unplugged. |
| **GPU** | GTX 1650 | **NVIDIA GeForce GTX 1650**, **4096 MiB (4 GB) VRAM**, ~3.7–3.8 GB free, Driver `621.47`, CUDA UMD `13.5` (65°C idle) | Turing arch (compute 7.5). Suitable only for tiny quantized local models (1.5B–3B/4B Q4). |
| **iGPU** | Radeon Graphics | AMD Radeon(TM) Graphics (0.5 GB VRAM reserved) | Handles display output. |
| **Internet** | Broadband / Wi-Fi | Broadband / Wi-Fi | Cloud inference is viable. |

### Verified Software Baseline

| Tool | Status | Version / Path |
| :--- | :--- | :--- |
| PowerShell | Installed (5.1 only) | `5.1.26100.10270` (`pwsh` 7+ NOT installed) |
| Python | Installed | `3.13.5` (`C:\Python313\python.exe`) — note `python3` alias points to WindowsApps stub |
| pip | Installed | `25.2` |
| Git | Installed | `2.54.0.windows.1` (`core.longpaths` currently unset) |
| Node.js / npm | Installed | `v22.16.0` / `11.12.1` (`D:\software\Installed\node js\`) |
| VS Code | Installed | `1.141.0` (`D:\software\Installed\Microsoft VS Code\`) |
| WSL | Engine installed, **no distro** | WSL `2.5.9.0` (no Linux distro installed yet) |
| Winget | Installed | `v1.30.320` |
| `uv`, `gh`, `pnpm`, `docker`, `ollama` | **Not installed** | Install only when actually needed |

---

## 3. Architectural Direction (Provisional)

- **Primary agent framework:** **Hermes Agent** by Nous Research (`https://github.com/NousResearch/hermes-agent`, docs: `https://hermes-agent.nousresearch.com/`).
  - **Alternative evaluated (not installed):** OpenClaw (`https://github.com/openclaw/openclaw`). See [DECISIONS.md](DECISIONS.md).
  - Do not switch frameworks without documented technical justification and user approval.
- **Model providers (provider-agnostic):** OpenRouter (recommended starting point for multi-model access), Google Gemini API, OpenAI API, and Ollama later for small local models.
- **Initial interface:** Telegram Bot (private single-user access locked to owner's Telegram user ID).
- **Memory:** Human-readable Markdown + SQLite (FTS5 built into Hermes). No vector database initially.
- **Automation (Phase 5):** n8n — deferred until core assistant works.
- **Containerisation:** Avoid Docker initially.

---

## 4. User Domains & Personalisation Context

Separate future project areas (do NOT build all specialised workflows up front):

1. Industrial electrical business operations.
2. Arc Global trading and export business.
3. 3D printing and maker projects.
4. Electronics, drones, and robotics (Arduino, ESP32, circuits, sensors).
5. Video editing and content creation (Premiere Pro, After Effects, Photoshop, storyboarding).
6. Personal productivity and learning.

**User values:** Practical implementation, realistic planning, cost efficiency, open-source tooling, clear technical explanations, honest trade-offs, clean documentation, and long-term extensibility. Avoid fluff, hype, and unnecessary complexity.

---

## 5. Planned ORBIT Folder Evolution

Do NOT create empty folders prematurely. Add folders only in the phase that uses them:

```text
ORBIT/
├── README.md                  # [Now] Entry point
├── MASTER_CONTEXT.md          # [Now] This file
├── PROJECT_STATUS.md          # [Now] Live verified state
├── DECISIONS.md               # [Now] Architectural decisions
├── CHANGELOG.md               # [Now] Milestone history
├── docs/                      # [Now] Technical architecture & checklists
├── brain/                     # [Phase 2] USER.md, MEMORY.md, PREFERENCES.md, GOALS.md, PROJECTS.md
├── tasks/                     # [Phase 3] active.md, completed.md
├── skills/                    # [Phase 4] Custom ORBIT SKILL.md directories (linked to Hermes)
├── projects/                  # [Phase 2+] Domain project workspaces
├── inbox/                     # [Phase 2+] Unprocessed notes/PDFs
├── database/                  # [Phase 2+] Custom SQLite DBs if needed beyond Hermes state.db
├── logs/                      # [Phase 1+] Action/audit logs
└── backups/                   # [Phase 1+] Local backup manifests (actual copies mirrored to G:\)
```

---

## 6. Security Principles

1. **Secrets hygiene:** Store API keys and Telegram tokens only in `.env` (git-ignored) or OS secrets manager. Never commit credentials to Git.
2. **Private repository:** Keep the GitHub repository private initially.
3. **Least privilege:** Restrict filesystem access and lock Telegram bot responses to the user's explicit Telegram ID.
4. **Action tiers (Read / Prepare / Execute):**
   - **Read:** Searching, summarizing, inspecting files (safe autonomously).
   - **Prepare:** Drafting emails, messages, scripts, skill changes, or delete lists (safe autonomously).
   - **Execute:** Sending external messages/emails, deleting or heavily modifying files, executing unfamiliar downloaded code, or spending money (**requires explicit user approval**).
5. **Audit & backup:** Log consequential actions and maintain regular backups of Markdown memory and configs (recommended destination: `G:\ORBIT_Backups\`).
6. **Review third-party code/skills:** Inspect any downloaded skill or script before enabling it.
7. **No exposed admin interfaces:** Never expose dashboards, webhooks, or gateways publicly without authentication.

---

## 7. Working Methodology (Mentorship Rules)

1. **Explain before executing:** Before installing or configuring a major component, explain what it is, why we need it, how it fits, RAM/storage cost, monetary cost, and failure modes.
2. **Small milestones:** Manageable steps; wait for verification when subsequent steps depend on results.
3. **Never assume success:** Always verify versions, paths, and behavior; diagnose errors before reinstalling.
4. **Document truth:** Keep `PROJECT_STATUS.md`, `DECISIONS.md`, and `CHANGELOG.md` strictly accurate to verified state.
5. **Avoid redundancy:** Check if Hermes already provides a feature before adding another tool.
6. **Compare trade-offs:** Cost, hardware, performance, security, complexity, maintenance, extensibility.
7. **No premature optimisation:** Smallest useful working version first.
8. **User control:** Ask before architectural shifts, purchases, external account links, or destructive operations.
