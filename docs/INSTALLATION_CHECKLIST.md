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

### Step 2: Configure Model Provider & Secrets
- [ ] Obtain API key from chosen provider (kept private — **never paste API keys into chat logs or Git**).
- [ ] Run `hermes setup` (or `hermes model`) to store the key locally in `.env` and select a tool-calling model with ≥64k context window.
- [ ] Inspect the generated `config.yaml` and verify no secrets were written into tracked ORBIT files.
- [ ] Run a minimal terminal conversation test ("Who are you? What model are you using?").

### Step 3: Set Up Telegram Bot Interface
- [ ] Open Telegram and message `@BotFather` → `/newbot` → choose name & username → save bot token privately.
- [ ] Retrieve your numeric Telegram User ID (so the bot responds **only** to you).
- [ ] Run `hermes gateway setup` and configure token + allowed user ID allowlist.
- [ ] Test starting the gateway (`hermes gateway start`) and send a test message from your phone.
- [ ] Confirm a stranger/unauthorized account cannot interact with the bot (if testable).

### Step 4: Test Tool Calling & Restartability
- [ ] Test a safe read-only tool call via Telegram (e.g., reading a note or summarizing a webpage).
- [ ] Confirm **explicit approval** behavior before any write/delete action.
- [ ] Stop the gateway, restart it (and optionally reboot Windows), and verify it reconnects cleanly and remembers basic session state.
- [ ] Check actual RAM and disk usage consumed by Hermes (update `PROJECT_STATUS.md`).

### Step 5: Document & Back Up Phase 1
- [ ] Record installed Hermes version, install path, model provider (no keys!), RAM/disk footprint, and any gotchas in `PROJECT_STATUS.md` and `CHANGELOG.md`.
- [ ] Take first backup of ORBIT docs + Hermes `config.yaml` + `SOUL.md` to `G:\ORBIT_Backups\`.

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
