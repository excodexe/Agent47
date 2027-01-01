# ORBIT — Project Status

> **Current Phase:** Phase 2 — Complete! → Ready for **Phase 3: Tasks, Deadlines, Reminders & Briefings**
> **Next Milestone:** Create `tasks/active.md` & `tasks/completed.md`, update `SOUL.md`/`MEMORY.md` task conventions, configure Hermes `cron` reminders/briefings
> **Last Verified:** `2027-01-02`

---

## 1. Completed Milestones

- [x] Workspace inspected (`d:\Anti gravity\Agent 47 - Orbit` — initially empty).
- [x] Hardware, OS, RAM, GPU/VRAM, disk layout, and installed developer tools verified directly on the machine.
- [x] Initial documentation system created (`README.md`, `MASTER_CONTEXT.md`, `PROJECT_STATUS.md`, `DECISIONS.md`, `CHANGELOG.md`).
- [x] Technical architecture documented ([docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)).
- [x] Hermes Agent vs. OpenClaw comparison and Hermes memory/skills layout researched.
- [x] Installation checklist and hardware risk register created ([docs/INSTALLATION_CHECKLIST.md](docs/INSTALLATION_CHECKLIST.md)).
- [x] Pre-Phase 1 decisions confirmed (`ADR-002`: Native Windows, `ADR-003`: Google Gemini API free tier → OpenRouter later, `ADR-006`: `D:` for critical files / `F:` for external storage & backups, private GitHub repo planned).
- [x] Strict `.gitignore` created and local Git repository initialized (`main` branch, `core.longpaths=true`), committed, and **pushed to `https://github.com/excodexe/Agent47.git`** (`main` tracking `origin/main`).
- [x] Created external storage folders: `F:\ORBIT_Backups\` and `F:\ORBIT_Data\`.
- [x] **Hermes Agent `v1.1.2` (`d8778557d325`, `stable`) installed natively to `D:\Hermes`** (`D:\Hermes\bin\hermes.exe`, added to user `PATH`) with `-SkipBrowser -SkipComputerUse -NoGatewayService`.
- [x] Verified with `hermes doctor`: Python `3.14.9`, SQLite `3.53.1`, OpenAI SDK `2.54.0`, `config.yaml` (v61), `.env`, `SOUL.md`, `memories/`, `cron/`, `sessions/`, `logs/`, 43 bundled skills, 0 active security advisories.
- [x] **Google Gemini API configured & verified:** `GOOGLE_API_KEY` set in `D:\Hermes\.env` (never committed), active model `gemini-3.5-flash-lite` (`provider: "gemini"`).
- [x] **Telegram Gateway live & secured:** `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS`, and `TELEGRAM_HOME_CHANNEL` all set in `D:\Hermes\.env`.
- [x] **Phase 1 fully verified:** Read-only tool-calling test (Telegram read & summarized `README.md`) and clean gateway stop/restart reconnection test both passed.
- [x] **ORBIT `brain/` created:** Human-editable Markdown KB (`USER.md`, `MEMORY.md`, `PREFERENCES.md`, `GOALS.md`, `PROJECTS.md`).
- [x] **ORBIT identity & Hermes memory seeded:** Original `SOUL.md` & `MEMORY.md` backed up to `F:\ORBIT_Backups\pre-phase2-2027-01-01\`. Customized `D:\Hermes\SOUL.md` (`1,543 chars`) with ORBIT persona + strict Read/Prepare/Execute approval rules. Seeded `D:\Hermes\memories\USER.md` (`779 / 1,375 chars`) and `MEMORY.md` (`1,065 / 2,200 chars`, preserving Hermes's existing line).
- [x] **First backup snapshot taken:** `F:\ORBIT_Backups\2027-01-01_phase2\` (ORBIT workspace excl. `.git` + non-secret Hermes configs + consistent SQLite snapshot of `state.db`; `.env` explicitly excluded).
- [x] **Phase 2 cross-session memory verified:** After `/new` on Telegram, ORBIT accurately recalled its identity, `D:`/`F:` storage rules, and delete-approval rule, AND read `brain/PROJECTS.md` on demand to list all 6 planned domains.

---

## 2. Roadmap Tracker

| Phase | Goal | Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **Phase 0** | Environment verification | Verified system baseline & docs | **Complete** |
| **Phase 1** | Basic AI assistant | Hermes + cloud LLM + Telegram bot working & restartable | **Complete** |
| **Phase 2** | Memory | ORBIT Markdown KB + Hermes memory sync + SQLite where needed | **Complete** |
| **Phase 3** | Tasks & reminders | Deadlines, priorities, cron reminders, daily brief, weekly review | **Ready to start** |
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
- **Drives (Re-verified `2027-01-01`):**
  - `C:` NVMe SSD (OS) — **25.23 GB free** / 238.10 GB
  - `D:` NVMe SSD (Workspace + `D:\Hermes`) — **60.86 GB free** / 215.64 GB
  - `F:` USB HDD (`WD Elements 25A2`) — **772.32 GB free** / 931.48 GB *(`F:\ORBIT_Backups\`, `F:\ORBIT_Data\` ready)*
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
- [x] **Hermes Agent install:** Installed `v1.1.2` (`d8778557d325`) natively at `D:\Hermes`.
- [x] **GitHub push:** Connected as `excodexe` and pushed `main` to `https://github.com/excodexe/Agent47.git`.
- [x] **Gemini API setup:** `GOOGLE_API_KEY` set; active model `gemini-3.5-flash-lite`.
- [x] **Telegram gateway setup:** Running live; `TELEGRAM_ALLOWED_USERS` & `TELEGRAM_HOME_CHANNEL` configured.
- [x] **Phase 1 closing tests:** Read-only tool-calling test + clean gateway stop/restart reconnection test both passed.
- [x] **Phase 2 setup & first backup:** `SOUL.md`, `brain/`, `D:\Hermes\memories\`, and `F:\ORBIT_Backups\2027-01-01_phase2\` complete.
- [x] **Phase 2 closing test:** Fresh `/new` Telegram session verified memory recall + on-demand `brain/PROJECTS.md` read.
- [ ] **Phase 3 next (awaiting schedule preference):** Create `tasks/active.md` & `tasks/completed.md`, wire task-management rules into `MEMORY.md`, and set up Hermes `cron` daily briefing + weekly review delivered to `TELEGRAM_HOME_CHANNEL`.

---

## 6. Unresolved Items

- `hermes doctor` notes `D:\Hermes\cache\pnpm\` (~3.8 GB reported; total `D:\Hermes` measured `3.36 GB` due to hardlinks) outside automatic cache pruner — harmless with 59.80 GB free on `D:`, can revisit if disk gets tight.
- `python-telegram-bot` optional package is not installed yet — needed when setting up the Telegram gateway.
- `web` & `ui-tui` npm workspaces each report 1 high upstream dependency vulnerability (upstream lockfile fix required; tracked for future `hermes update`).
- Set `HERMES_HOME=D:\Hermes` permanently as a User environment variable (verify in a new terminal whether `hermes` automatically targets `D:\Hermes`).
