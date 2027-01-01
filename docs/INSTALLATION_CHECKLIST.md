# ORBIT — Installation Checklist (Phase 0 → Phase 1)

> **Important:** Nothing on this checklist has been installed yet. Follow items one milestone at a time, explaining and verifying each step before moving forward.

---

## A. Pre-Installation Checks & Decisions (Do First)

- [x] **1. Free disk space**
  - `D:` cleaned up to **28.28 GB free** (was 2.28 GB).
  - `C:` has **27.84 GB free**.
  - External drive `F:` (`WD Elements 25A2`) connected with **804.96 GB free**.
- [x] **2. Choose runtime mode (`ADR-002`)**
  - [x] **Option A — Native Windows** (Confirmed).
- [ ] **3. Check RAM headroom**
  - During the audit, **18.24 GB / 23.41 GB** RAM was in use (5.17 GB free). Check Task Manager before heavy installs to see what is holding RAM (browsers, IDE extensions, etc.).
- [ ] **4. Configure Git & Private GitHub Repo**
  - [x] Run `git config --global core.longpaths true`.
  - [x] Create strict `.gitignore` and initialize local Git repository in `d:\Anti gravity\Agent 47 - Orbit`.
  - [x] Created **private** GitHub repo (`https://github.com/excodexe/Agent47.git`) and pushed `main`.
- [x] **5. Choose initial cloud LLM provider (`ADR-003`)**
  - [x] **Google Gemini API** (free tier/credits first; shift to **OpenRouter** later when needed).
- [x] **6. Create backup & external storage folders on `F:`**
  - [x] Created `F:\ORBIT_Backups\` and `F:\ORBIT_Data\`.

---

## B. Phase 1 Installation — Basic AI Assistant

### Step 1: Install Hermes Agent *(Complete!)*
- [x] Inspected official `install.ps1` script from `hermes-agent.nousresearch.com`.
- [x] Installed **Hermes Agent `v1.1.2` (`d8778557d325`, `stable`)** natively to **`D:\Hermes`** (`-SkipBrowser -SkipComputerUse -NoGatewayService -NonInteractive`).
- [x] Verified `D:\Hermes\bin\hermes.exe --version` and `hermes doctor` (Python `3.14.9`, SQLite `3.53.1`, 43 bundled skills, `config.yaml` v61, `SOUL.md`, `.env`).
- [x] Actual footprint: **`3.36 GB`** on `D:` (**59.80 GB free** remaining on `D:`, **27.61 GB** on `C:`).

### Step 2: Configure Model Provider & Secrets *(Complete!)*
- [x] Obtained free-tier Google Gemini API key and stored privately in `D:\Hermes\.env` (`GOOGLE_API_KEY`).
- [x] Active model verified via `hermes status`: `gemini-3.5-flash-lite` (`provider: "gemini"`).
- [x] Confirmed no secrets exist inside the ORBIT Git repository.

### Step 3: Set Up Telegram Bot Interface *(Complete!)*
- [x] Created Telegram bot and saved `TELEGRAM_BOT_TOKEN` in `D:\Hermes\.env`.
- [x] Configured `TELEGRAM_ALLOWED_USERS` (allowlist locked to owner) and `TELEGRAM_HOME_CHANNEL`.
- [x] Gateway running live (`hermes status` → `Gateway: ✓ running`, `Platforms: Telegram`).
- [x] Live two-way Telegram test succeeded (`state.db` created: `651 KB`).

### Step 4: Test Tool Calling & Restartability *(Complete!)*
- [x] Tested safe read-only tool call via Telegram (read `README.md` and summarized Project ORBIT in 3 bullets).
- [x] Stopped the gateway, restarted it, and confirmed clean Telegram reconnection.

### Step 5: Document & Back Up Phase 1 *(Complete!)*
- [x] Recorded installed Hermes version, install path, model provider (no keys!), and disk footprint in `PROJECT_STATUS.md` and `CHANGELOG.md`.
- [x] Took first backup snapshot (ORBIT docs + `brain/` + non-secret Hermes configs + consistent `state.db` backup; `.env` excluded) to `F:\ORBIT_Backups\2027-01-01_phase2\`.

---

## C. Explicitly Deferred (Do NOT Install in Phase 1)

| Component | Deferred Until | Why |
| :--- | :--- | :--- |
| **OpenClaw** | Only if Hermes fails | Avoid redundant agent frameworks. |
| **Docker Desktop** | Only if strictly required | Heavy RAM/disk overhead (tight on `C:` and free RAM). |
| **n8n** | Phase 5 | Hermes cron scheduler handles Phase 3 basics first. |
| **Ollama / Local LLMs** | Phase 6 | GTX 1650 (4 GB VRAM) + tight free RAM; cloud first. |
| **Qdrant / Chroma (Vector DB)** | Phase 6 | Markdown + SQLite FTS5 first. |
| **GitHub CLI (`gh`), `pnpm`, `pwsh`** | When actually needed | Keep environment clean and lean. |
