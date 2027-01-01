# ORBIT — Changelog

All notable, verified milestones and documentation changes are recorded here in reverse chronological order.

---

## [Unreleased] — Phase 0 Complete

### `2027-01-02` — Phase 2 Completed (Cross-Session Memory Verified)

#### Verified
- Sent `/new` (fresh session) on Telegram and passed both tests:
  1. **Memory recall (`SOUL.md` + `USER.md` + `MEMORY.md`):** ORBIT accurately recalled identity, `D:`/`F:` storage rules (incl. no live SQLite DBs on USB `F:`), and explicit delete-approval safety rule.
  2. **On-demand `brain/` read:** ORBIT read `brain/PROJECTS.md` and listed all 6 planned domains.
- Phase 2 is complete; ready to begin Phase 3 (tasks, reminders, daily briefing, weekly review).

---

### `2027-01-01` — Phase 1 Completed & Phase 2 Memory/Identity Built

#### Verified (Phase 1 Close-Out)
- Tool-calling test passed via Telegram: ORBIT read `D:\Anti gravity\Agent 47 - Orbit\README.md` and returned an accurate 3-bullet summary.
- Restartability test passed: stopped gateway, restarted cleanly, reconnected to Telegram without errors.

#### Added (Phase 2)
- Created human-editable ORBIT knowledge base under [brain/](brain/):
  - `brain/USER.md`, `brain/MEMORY.md`, `brain/PREFERENCES.md`, `brain/GOALS.md`, `brain/PROJECTS.md`.
- Backed up original `SOUL.md` and `MEMORY.md` to `F:\ORBIT_Backups\pre-phase2-2027-01-01\`.
- Customized `D:\Hermes\SOUL.md` (`1,543 chars`) with ORBIT identity, plain-English/concise style, `brain/` pointer, and strict **Read / Prepare / Execute** approval rules.
- Seeded `D:\Hermes\memories\USER.md` (`779 / 1,375 chars`) and `D:\Hermes\memories\MEMORY.md` (`1,065 / 2,200 chars`, preserving Hermes's original line).
- Took first backup snapshot at `F:\ORBIT_Backups\2027-01-01_phase2\` (ORBIT workspace excl. `.git` + non-secret Hermes configs + consistent SQLite snapshot of `state.db` via `sqlite3.backup()`; `.env` explicitly excluded).

#### Verified (Hermes v1.1.2 Config)
- `memory_enabled: true`, `user_profile_enabled: true`, `memory_char_limit: 2200`, `user_char_limit: 1375`, `nudge_interval: 10`.
- Confirmed `memory.write_approval` is **not** a supported key in `v1.1.2` `config.yaml`; enforced via `SOUL.md` rules and Git-tracked `brain/` source of truth instead.

---

### `2027-01-01` — Phase 1: Gemini API & Telegram Gateway Verified Live

#### Verified (Read-Only Check — No Secrets Printed)
- `D:\Hermes\.env` now has `GOOGLE_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS` (allowlist locked), and `TELEGRAM_HOME_CHANNEL` set.
- `hermes status` confirmed:
  - Model: `gemini-3.5-flash-lite` (`provider: "gemini"`, Gemini API key).
  - Gateway: **running** | Platform: **Telegram** | Jobs: `0`.
- User sent a live Telegram message and received a reply from Hermes.
- `D:\Hermes\state.db` created (`651,264 B`). `SOUL.md` (`667 B`) and `config.yaml` (`140,501 B`) present. `memories/MEMORY.md` and `memories/USER.md` not yet created (ready for Phase 2).
- Free space: `D:` `60.86 GB`, `C:` `25.23 GB`, `F:` `772.32 GB`.

#### Remaining for Phase 1 Close-Out
- Safe read-only tool-calling test via Telegram.
- Gateway stop/restart verification.
- First backup snapshot of ORBIT + Hermes non-secret config to `F:\ORBIT_Backups\`.

---

### `2026-12-28` — Phase 1 Step 1: Hermes Agent v1.1.2 Installed

#### Added
- Created external folders `F:\ORBIT_Backups\` and `F:\ORBIT_Data\`.
- Committed initial Phase 0 docs locally (`a6fa8e3`) and added remote `origin` (`https://github.com/excodexe/Agent47.git`).
- Installed **Hermes Agent `v1.1.2` (`2026.9.24`, `d8778557d325`, `stable`)** natively to `D:\Hermes` (`D:\Hermes\bin\hermes.exe`, added to user `PATH`) with `-SkipBrowser -SkipComputerUse -NoGatewayService -NonInteractive`.

#### Verified
- Signed in as `excodexe` and pushed `main` (`a6fa8e3..d8ce291`) to `https://github.com/excodexe/Agent47.git` (`origin/main` tracking configured).
- First install run failed only at the final wheel download (`google-api-python-client`) due to a brief DNS hiccup on `files.pythonhosted.org`; resumed cleanly from stage `python-deps` → `config` → `products` → `complete` (exit code `0`).
- `hermes doctor` passed core checks: Python `3.14.9` (isolated), SQLite `3.53.1`, OpenAI SDK `2.54.0`, `config.yaml` (v61), `.env`, `SOUL.md`, `memories/`, `cron/`, `sessions/`, `logs/`, 43 bundled skills, 4 default plugins (`google`, `hermes-mobile-app-connector`, `qqbot`, `weixin`), 0 security advisories.
- Disk footprint verified: `D:\Hermes` = **3.36 GB** (`3,445 MB`). Free space: **`D:` 59.80 GB**, **`C:` 27.61 GB**, **`F:` 804.96 GB**.

#### Known Issues / Pending User Actions
- `git push -u origin main` returned `403` (cached GitHub credential belongs to `weworksoftware`, repo is under `excodexe`).
- `D:\Hermes\.env` has no API key yet — ready for user to enter `GEMINI_API_KEY` locally.
- `python-telegram-bot` optional package not installed yet (needed for Telegram gateway).

---

### `2026-12-28` — Pre-Phase 1 Decisions Confirmed & Git Initialized

#### Added
- Created strict [.gitignore](.gitignore) blocking `.env`, API keys, tokens, SQLite DBs, logs, caches, virtualenvs, and large binaries.
- Configured `git config --global core.longpaths true` and initialized local Git repository (`main` branch).

#### Updated
- Confirmed decisions in [DECISIONS.md](DECISIONS.md), [PROJECT_STATUS.md](PROJECT_STATUS.md), and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md):
  - `ADR-002`: **Option A — Native Windows**.
  - `ADR-003`: **Google Gemini API** (free tier first) → **OpenRouter** later.
  - `ADR-006`: **`D:`** (`28.28 GB` free, up from `2.28 GB`) for essential/live files; **`F:`** (`804.96 GB` free, WD Elements USB HDD) for everything else (heavy files, archives, backups).
- Re-verified DNS resolution for `github.com`, `raw.githubusercontent.com`, `hermes-agent.nousresearch.com`, and `generativelanguage.googleapis.com` (all reachable).

---

### `2026-12-28` — Initial Workspace Setup & Environment Audit

#### Added
- Created core project documentation files:
  - [README.md](README.md)
  - [MASTER_CONTEXT.md](MASTER_CONTEXT.md)
  - [PROJECT_STATUS.md](PROJECT_STATUS.md)
  - [DECISIONS.md](DECISIONS.md)
  - [CHANGELOG.md](CHANGELOG.md)
- Created detailed technical architecture document: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
- Created tailored installation checklist: [docs/INSTALLATION_CHECKLIST.md](docs/INSTALLATION_CHECKLIST.md).

#### Verified (Read-Only Inspection)
- Confirmed workspace `d:\Anti gravity\Agent 47 - Orbit` was empty.
- Verified real hardware (correcting two original assumptions):
  - **RAM:** `23.41 GB` usable (24 GB physical; ~5.17 GB free during check), not 16 GB.
  - **Storage:** 476.94 GB internal NVMe SSD split into `C:` (27.90 GB free) and `D:` (**2.28 GB free** — critical constraint), plus external USB SSD `E:` (44.11 GB free) and external USB HDD `G:` (578.67 GB free).
  - **OS:** Windows 11 Home Insider Preview Single Language (Build `26320`).
  - **CPU:** AMD Ryzen 7 5800HS (8C / 16T).
  - **GPU:** NVIDIA GeForce GTX 1650 (4096 MiB VRAM, Driver `621.47`, CUDA UMD `13.5`, 65°C idle).
- Verified software baseline: Python `3.13.5`, pip `25.2`, Git `2.54.0`, Node `v22.16.0`, npm `11.12.1`, VS Code `1.141.0`, Winget `v1.30.320`, WSL `2.5.9.0` (no Linux distro installed). Confirmed `uv`, `gh`, `pnpm`, `docker`, `ollama`, and `pwsh` are not installed.
- Researched Hermes Agent architecture (`SOUL.md`, `memories/USER.md`, `memories/MEMORY.md`, `skills/*/SKILL.md`, `state.db` SQLite + FTS5, `config.yaml`, `.env`, cron scheduler, Telegram gateway) and compared against OpenClaw.

#### Not Changed (By Design)
- Did **not** install Hermes Agent, WSL distributions, Ollama, Docker, n8n, or packages.
- Did **not** create API keys, Telegram bots, Git commits, or external accounts.
- Waiting for user confirmation on `ADR-002` (Native Windows vs. WSL2), disk-space cleanup plan, and cloud provider choice.
