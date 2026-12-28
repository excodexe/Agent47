# ORBIT — Technical Architecture

> **Status:** Provisional Architecture (Phase 0 Baseline)
> **Last Updated:** `2026-12-28`

This document explains how Project ORBIT's components fit together, how data flows through the system, how ORBIT complements **Hermes Agent** without duplicating it, and how security and hardware constraints shape every layer.

---

## 1. High-Level System Architecture

ORBIT follows a **hybrid local-first architecture**: orchestration, human-readable knowledge, memory, schedules, and files stay local on your Windows 11 laptop; demanding AI reasoning runs via cloud APIs.

```mermaid
flowchart TD
    subgraph User["User Interfaces"]
        TG["Telegram Bot (Phase 1)"]
        CLI["Local Terminal / VS Code (Phase 1)"]
        FUT["Voice / Web / Mobile UI (Phase 7)"]
    end

    subgraph Local["Local Windows 11 Laptop (Ryzen 7 5800HS | 24GB RAM | GTX 1650 4GB)"]
        subgraph Hermes["Hermes Agent Runtime (%LOCALAPPDATA%\\hermes or ~/.hermes)"]
            GW["Gateway & Approval Gate"]
            CORE["Agent Core Loop + Tool Router"]
            CRON["Built-in Cron Scheduler (Phase 3)"]
            MEM_RT["Injected Memory (SOUL.md, USER.md, MEMORY.md)"]
            STATE["state.db (SQLite + FTS5 Session Search)"]
            SK_RT["Active Skills Index (SKILL.md Metadata)"]
            ENV[".env (Secrets - NEVER in Git)"]
        end

        subgraph ORBIT["ORBIT Workspace (d:\\Anti gravity\\Agent 47 - Orbit)"]
            DOCS["Docs: README, MASTER_CONTEXT, STATUS, DECISIONS, CHANGELOG"]
            BRAIN["brain/ (Phase 2: Long-form Markdown KB)"]
            TASKS["tasks/ (Phase 3: active.md, completed.md)"]
            SKILLS["skills/ (Phase 4: Custom ORBIT SKILL.md Sources)"]
            PROJ["projects/ (Phase 2+: Domain Context)"]
        end

        N8N["n8n Automation Engine (Phase 5 - Deferred)"]
        OLLAMA["Ollama / Tiny Q4 Model (Phase 6 - Deferred)"]
        BACKUP["F:\\ Elements USB HDD (805 GB free: Backups & Heavy Assets)"]
    end

    subgraph Cloud["Cloud Inference & External Services"]
        LLM["LLM Provider: OpenRouter / Gemini / OpenAI"]
        EXT["Web / GitHub / Docs (Read Tools)"]
        APPS["Email / Calendar / Webhooks (Phase 5, Approved)"]
    end

    TG <--> GW
    CLI <--> CORE
    FUT -.-> GW
    GW <--> CORE
    CRON --> GW
    CORE <--> MEM_RT
    CORE <--> STATE
    CORE <--> SK_RT
    CORE -.reads.-> ENV
    CORE <--> ORBIT
    CORE <--> LLM
    CORE -.Phase 6.-> OLLAMA
    CORE --> EXT
    N8N -.Phase 5.-> GW
    N8N -.Phase 5.-> APPS
    ORBIT -.backup.-> BACKUP
    Hermes -.backup (excl. temp caches).-> BACKUP
```

---

## 2. How Hermes Agent Works Internally (Verified Research)

Before building custom ORBIT systems, we map what Hermes Agent already provides in its home directory (`%LOCALAPPDATA%\hermes` on Native Windows, or `~/.hermes` on WSL2):

| Hermes Component | Location | Role |
| :--- | :--- | :--- |
| **Main Config** | `config.yaml` | Model choice, tool toggles, terminal backend, memory settings, write approvals. |
| **Secrets** | `.env` | API keys and Telegram bot token (git-ignored, local only). |
| **Persona** | `SOUL.md` | Agent identity, tone, safety rules (loaded first in system prompt). |
| **Persistent Fact Memory** | `memories/USER.md` & `memories/MEMORY.md` | Concise, character-limited facts injected into every conversation's system prompt. Supports pending-review queue (`pending/memory/`) when `memory.write_approval: true`. |
| **Session Database** | `state.db` | Local SQLite database with `FTS5` full-text search across past conversations. |
| **Skills Registry** | `skills/<category>/<skill-name>/SKILL.md` | Procedural playbooks following the `agentskills.io` convention (YAML frontmatter + Markdown instructions + optional `scripts/` and `references/`). Uses **progressive disclosure**: only skill names/descriptions are loaded globally; full instructions load on demand to save tokens. |
| **Scheduler** | Built-in `hermes cron` | Runs scheduled prompts/routines and sends output to Telegram. |
| **Messaging Gateway** | Built-in `hermes gateway` | Long-running listener connecting Telegram (and later other platforms) to the agent loop. |

> **Verification Note:** Exact folder names, config keys, and Windows paths will be double-checked against the installed Hermes version during Phase 1 (`hermes doctor` + inspecting the created home directory).

---

## 3. Authority Boundaries: ORBIT vs. Hermes (No Duplication!)

This boundary ensures we never maintain two conflicting copies of the same truth:

| Data Type | Authoritative Source | Runtime / Mirror | Rule |
| :--- | :--- | :--- | :--- |
| **Project docs & ADRs** | `ORBIT/*.md`, `ORBIT/docs/*.md` | — | Edited by user + coding assistant; versioned in private Git. |
| **API keys & tokens** | `Hermes/.env` (or OS secrets store) | — | **Never** copied into `ORBIT/` or Git. |
| **Agent persona & safety rules** | `ORBIT/MASTER_CONTEXT.md` (policy) | `Hermes/SOUL.md` (distilled runtime prompt) | Keep `SOUL.md` short and synced from ORBIT's principles. |
| **User profile & concise rules** | `ORBIT/brain/USER.md` & `PREFERENCES.md` (Phase 2) | `Hermes/memories/USER.md` & `MEMORY.md` | Hermes's injected files stay compact (high-signal summary only); ORBIT `brain/` holds full human-readable detail. |
| **Long-form project knowledge** | `ORBIT/projects/` & `ORBIT/brain/` (Phase 2+) | Read on demand by Hermes file tools | Never stuff entire project folders into system prompt memory. |
| **Chat transcripts & search** | `Hermes/state.db` (SQLite + FTS5) | — | Managed solely by Hermes. Do not build a duplicate transcript DB. |
| **Structured tasks (Phase 3)** | `ORBIT/tasks/active.md` & `completed.md` | Optional SQLite table only if queries get complex | Start Markdown-first so tasks are trivially editable in VS Code. |
| **Custom skills (Phase 4)** | `ORBIT/skills/<name>/SKILL.md` | Symlinked/copied or configured as extra skill dir in Hermes | Git-track custom skills in ORBIT; keep untrusted community skills quarantined until reviewed. |
| **Backups** | `F:\ORBIT_Backups\` | — | Periodic snapshots of `ORBIT/` + Hermes `config.yaml`, `SOUL.md`, `memories/`, `skills/`, and `state.db` (consistent SQLite backup, not raw copy mid-write). |

---

## 4. Skills vs. Tool Integrations (Important Distinction)

A common misconception in AI agent projects is assuming a Markdown file grants new capabilities automatically. ORBIT strictly separates the two:

- **Skill (`SKILL.md`):** *Instructions and judgment.* Teaches the agent **how** to do a task (steps, checklists, domain heuristics, output format, safety checks) using tools it already has. Example: `export-business/SKILL.md` teaches ORBIT how to evaluate export documentation and buyer credibility.
- **Tool / Integration (Python code, API, MCP server, or n8n workflow):** *Actual capability / permission.* Gives the agent the ability to **interact** with the outside world (read Gmail, write Google Calendar, call a GitHub API, read a local PDF). Example: without a Gmail integration/API tool, an "email skill" can only *draft* emails, not send them.

---

## 5. End-to-End Message & Safety Flow

```mermaid
sequenceDiagram
    participant U as User (Telegram)
    participant GW as Hermes Gateway
    participant C as Agent Core Loop
    participant M as Memory & ORBIT Files
    participant LLM as Cloud LLM API
    participant T as Local Tool / External Action

    U->>GW: Message (checked against allowed Telegram User ID)
    GW->>C: Forward authorized message
    C->>M: Load SOUL.md, USER.md, MEMORY.md, skill metadata
    C->>LLM: Prompt + tool schemas + relevant session context
    LLM-->>C: Response or Tool Call request
    alt Read-only action (search, read Markdown, check status)
        C->>T: Execute read tool
        T-->>C: Result
        C->>LLM: Continue reasoning
    else Consequential action (delete, overwrite, send email/msg, run unknown code)
        C->>U: Prepare action summary & request EXPLICIT approval
        U-->>C: Approve / Reject
        Note over C,T: Execute ONLY if approved; log action
    end
    C->>M: Persist session in state.db (stage memory updates if approval enabled)
    C-->>GW: Final response
    GW-->>U: Telegram reply
```

---

## 6. Model Routing Strategy (Phased)

- **Phase 1–5 (Simple & Reliable):** Single cloud provider (recommended: OpenRouter) with one primary capable model (good tool calling, >=64k context window). Avoid premature routing complexity.
- **Phase 6 (Cost & Latency Optimisation):**
  - **Tier 0 (Rules / Deterministic):** Cron reminders, simple file reads, regex formatting — zero LLM cost.
  - **Tier 1 (Cheap Cloud or Tiny Local Q4):** Classification, tagging, simple summaries — e.g., Gemini Flash / budget OpenRouter model, or a 1.5B–3B Q4 Ollama model on the GTX 1650 (4 GB VRAM).
  - **Tier 2 (Strong Cloud):** Complex coding, deep research, multi-step planning, long PDF analysis — frontier reasoning model via OpenRouter/Gemini/OpenAI.

---

## 7. Security Architecture

1. **Authentication:** Telegram gateway restricted via allowlist to your numeric Telegram user ID only (ignores all strangers).
2. **Secret isolation:** All API keys and bot tokens live strictly in `.env` (outside Git, restricted filesystem permissions).
3. **Filesystem scoping:** Limit agent workspace access to the ORBIT folder and explicitly approved directories; do not give unrestricted system-wide write/delete access.
4. **Memory poisoning protection:** Prefer `memory.write_approval: true` (or review diffs in Git) so untrusted web content cannot silently rewrite persistent preferences or rules.
5. **Skill supply-chain safety:** Review every line of any external `SKILL.md` and bundled script before enabling it.
6. **No public ports:** Telegram polling needs zero inbound open ports on your router/firewall. When n8n is added in Phase 5, keep it bound to `localhost` unless properly authenticated behind a secure tunnel.
7. **Auditability:** Enable action/session logging (`state.db` + `logs/` for approved external actions).

---

## 8. Hardware-Aware Placement Strategy

| Component | Recommended Location | Reason |
| :--- | :--- | :--- |
| ORBIT Markdown & Git repo | `D:\Anti gravity\Agent 47 - Orbit` | Critical internal NVMe files (**28.28 GB free** on `D:`). |
| Hermes runtime & live `state.db` | `D:\Hermes` (via `-HermesHome` / `-InstallDir`) or default `%LOCALAPPDATA%\hermes` on `C:` | Needs internal NVMe speed & zero USB disconnect risk; `D:` is now clean (28.28 GB free). |
| Non-critical heavy assets, PDFs, exports, archives | `F:\ORBIT_Data\` (USB HDD, **804.96 GB free**) | Offloads internal NVMe drives as requested. |
| Scheduled backups | `F:\ORBIT_Backups\` (USB HDD, **804.96 GB free**) | Physically separate from internal NVMe SSD. |
| Future local LLM archives (Phase 6) | Store archived/cold weights on `F:\`, keep active small Q4 model (1–2.5 GB) on NVMe if needed | GTX 1650 has 4 GB VRAM; system RAM headroom is tight (~5 GB free at idle). |
