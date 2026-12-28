# ORBIT — Project Status

> **Current Phase:** Pre-Phase 1 — Decisions Confirmed (Ready for GitHub & Hermes Install Approval)
> **Next Milestone:** Review & run Hermes Native Windows installer + connect private GitHub repo + configure Gemini API
> **Last Verified:** `2026-12-28`

---

## 1. Completed Milestones

- [x] Workspace inspected (`d:\Anti gravity\Agent 47 - Orbit` — initially empty).
- [x] Hardware, OS, RAM, GPU/VRAM, disk layout, and installed developer tools verified directly on the machine.
- [x] Initial documentation system created (`README.md`, `MASTER_CONTEXT.md`, `PROJECT_STATUS.md`, `DECISIONS.md`, `CHANGELOG.md`).
- [x] Technical architecture documented ([docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)).
- [x] Hermes Agent vs. OpenClaw comparison and Hermes memory/skills layout researched.
- [x] Installation checklist and hardware risk register created ([docs/INSTALLATION_CHECKLIST.md](docs/INSTALLATION_CHECKLIST.md)).
- [x] Pre-Phase 1 decisions confirmed (`ADR-002`: Native Windows, `ADR-003`: Google Gemini API free tier → OpenRouter later, `ADR-006`: `D:` for critical files / `F:` for external storage & backups, private GitHub repo planned).
- [x] Strict `.gitignore` created and local Git repository initialized (`main` branch, `core.longpaths=true`).

---

## 2. Roadmap Tracker

| Phase | Goal | Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **Phase 0** | Environment verification | Verified system baseline & docs | **Complete** |
| **Phase 1** | Basic AI assistant | Hermes + cloud LLM + Telegram bot working & restartable | **Pending approval** |
| **Phase 2** | Memory | ORBIT Markdown KB + Hermes memory sync + SQLite where needed | Not started |
| **Phase 3** | Tasks & reminders | Deadlines, priorities, cron reminders, daily brief, weekly review | Not started |
| **Phase 4** | Skills | Custom ORBIT `SKILL.md` skills, GitHub/doc research workflows | Not started |
| **Phase 5** | Automation | n8n, calendar, email, webhooks, recurring workflows | Not started |
| **Phase 6** | Advanced intelligence | Model routing, tiny local model, doc intelligence, semantic search | Not started |
| **Phase 7** | Advanced interfaces | Voice, desktop/mobile UI, extra messaging channels | Not started |

---

## 3. Verified Environment Snapshot (`2026-12-28`)

- **OS:** Windows 11 Home Insider Preview Single Language (Build `26320`)
- **CPU:** AMD Ryzen 7 5800HS (8C / 16T)
- **RAM:** 23.41 GB usable (~5.17 GB free during audit; ~18.24 GB occupied by normal background usage)
- **GPU:** NVIDIA GeForce GTX 1650 — 4096 MiB VRAM (Driver `621.47`, CUDA UMD `13.5`, 65°C idle)
- **Drives (Re-verified `2026-12-28` after cleanup & connecting `F:`):**
  - `C:` NVMe SSD (OS) — **27.84 GB free** / 238.10 GB
  - `D:` NVMe SSD (Workspace) — **28.28 GB free** / 215.64 GB *(freed up from 2.28 GB!)*
  - `E:` USB SSD (`cablet MD202`) — **44.11 GB free** / 232.20 GB
  - `F:` USB HDD (`WD Elements 25A2`) — **804.96 GB free** / 931.48 GB *(primary external overflow & backup target)*
  - `G:` USB HDD (`WD Elements 2621`) — **548.71 GB free** / 931.48 GB *(secondary external HDD)*
- **Tools installed:** Python `3.13.5`, pip `25.2`, Git `2.54.0`, Node `v22.16.0`, npm `11.12.1`, VS Code `1.141.0`, WSL engine `2.5.9.0` (no distro installed), Winget `v1.30.320`, `curl`.
- **Tools missing:** `uv`, `gh`, `pnpm`, `docker`, `ollama`, PowerShell 7 (`pwsh`), WSL Linux distro.

---

## 4. Open Risks & Hardware Issues

| Severity | Issue | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| **LOW** | **`D:` drive freed to 28.28 GB** *(resolved from critical 2.28 GB)* | Now safe for ORBIT core files, docs, and lightweight config. Still avoid large media/model dumps here. | Keep only critical/internal files on `D:`; store heavy docs, archives, backups, and future media/assets on **`F:`** (`804.96 GB` free). |
| **MEDIUM** | **`C:` drive has only 27.9 GB free** | Installing WSL2 Ubuntu + Hermes + Playwright/browser deps + Windows Updates can quickly consume 15–25 GB. | Free space on `C:` before installing WSL2, or use the leaner **Native Windows** Hermes install first (~1–2 GB). |
| **MEDIUM** | **RAM pressure (5.17 GB free during audit)** | Although total RAM is 24 GB, typical apps consume ~18 GB. Running WSL2 VM (defaults up to 50% RAM) + Docker + local LLMs simultaneously will cause heavy paging. | Avoid Docker; if using WSL2, cap RAM in `.wslconfig` (e.g., `memory=4GB`). Keep Phase 1 cloud-only. |
| **MEDIUM** | **GTX 1650 has 4 GB VRAM (65°C idle)** | Cannot run 7B–8B+ models cleanly on GPU; sustained GPU inference raises laptop heat/fan noise. | Use cloud models for reasoning. Later, experiment only with small Q4 models (1.5B–3B/4B) for lightweight offline tasks. |
| **MEDIUM** | **Windows 11 Insider Preview (Build `26320`)** | Beta OS builds can occasionally break WSL networking, GPU drivers, or background daemons after updates. | Avoid assuming unattended 24/7 uptime initially; test restartability explicitly in Phase 1. |
| **LOW** | **Python 3.13.5 & PowerShell 5.1** | Python 3.13 can hit missing binary wheels for some AI packages; PS 5.1 lacks `&&`/`||` syntax. | Let Hermes manage an isolated Python `3.11`/`3.12` env via `uv`. Keep scripts PS 5.1-compatible unless `pwsh` is installed. |
| **LOW** | **`E:`, `F:`, `G:` are USB external drives** | Great for archives & backups (`F:`), but disconnecting while a live SQLite DB or venv runs risks corruption/errors. | Keep Hermes runtime & live `state.db` on internal NVMe (`D:\Hermes` or `C:\...`); put heavy assets, exports, and backups on **`F:\ORBIT\`** and **`F:\ORBIT_Backups\`**. |

---

## 5. Confirmed Decisions & Next Step

- [x] **Runtime environment (`ADR-002`):** **Option A — Native Windows**.
- [x] **Storage plan (`ADR-006`):** Keep only essential/live internal files on **`D:`** (28.28 GB free); store heavy files, archives, and backups on external drive **`F:`** (804.96 GB free).
- [x] **Cloud LLM provider (`ADR-003`):** Start with **Google Gemini API** (free tier/credits), migrate to **OpenRouter** later when needed.
- [x] **Version control:** Connect a **private** GitHub repository to push updates (`.gitignore` + local `git init` ready).
- [ ] **Remaining approval:** Confirm running the reviewed Hermes `install.ps1` script (installing runtime to **`D:\Hermes`** or default `%LOCALAPPDATA%\hermes` on `C:`), create the private GitHub repo, and create Gemini API key + Telegram bot token.

---

## 6. Unresolved Items

- Exact version of Hermes Agent runtime behavior on Native Windows vs. WSL2 (to be verified live once installation path is approved).
- Verify whether the user has an existing OpenRouter, Gemini, OpenAI, or Telegram account/bot token (never store secrets in this file).
