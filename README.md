# Project ORBIT

**ORBIT** is a personal, extensible, hybrid (local + cloud) AI operating system built around human-readable Markdown documentation, persistent memory, modular skills, and controlled automation.

> Status: **Phase 0 Complete — Environment Verified (Awaiting Installation Approval)**
> Last updated: `2026-12-28`

## Vision

ORBIT is designed to grow incrementally from a reliable Telegram-accessible assistant into a personal AI operating system capable of:

- Managing tasks, schedules, commitments, reminders, and accountability reviews.
- Retaining long-term context across conversations via human-editable Markdown and SQLite.
- Researching websites, GitHub repositories, documentation, and local PDFs/notes.
- Learning reusable workflows through modular `SKILL.md` skills.
- Integrating with external tools (email, calendar, webhooks) via n8n once the core assistant works.
- Routing simple tasks to lightweight/cheap models and complex tasks to stronger cloud models.

## Core Principles

- **Markdown as source of truth:** You can inspect, edit, and back up knowledge without depending on the agent.
- **Modular & non-redundant:** Complement Hermes Agent's built-in memory, skills, and cron scheduler instead of duplicating them.
- **Hybrid compute:** Keep orchestration, memory, and files local; send heavy reasoning to cloud APIs.
- **Security first:** Least privilege, secrets outside Git, human approval before consequential external actions.
- **Small verified milestones:** No premature vector databases, Docker, n8n, or multi-agent sprawl.

## Documentation Map

| File | Purpose |
| :--- | :--- |
| [README.md](README.md) | Project overview and navigation entry point. |
| [MASTER_CONTEXT.md](MASTER_CONTEXT.md) | Complete vision, hardware reality, domains, security rules, and working methodology. |
| [PROJECT_STATUS.md](PROJECT_STATUS.md) | Verified current status, Phase 0 audit summary, roadmap tracker, and open risks. |
| [DECISIONS.md](DECISIONS.md) | Architecture Decision Records (ADRs) explaining choices and trade-offs. |
| [CHANGELOG.md](CHANGELOG.md) | Chronological log of verified changes and milestones. |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Technical architecture, component interaction diagrams, Hermes vs. ORBIT boundaries, and data flow. |
| [docs/INSTALLATION_CHECKLIST.md](docs/INSTALLATION_CHECKLIST.md) | Step-by-step pre-installation and Phase 1 checklist tailored to this machine's real hardware. |

## Quick Next Step

Review [PROJECT_STATUS.md](PROJECT_STATUS.md) and [docs/INSTALLATION_CHECKLIST.md](docs/INSTALLATION_CHECKLIST.md), especially the **critical `D:` drive free-space warning (2.28 GB free)** and the **Native Windows vs. WSL2** decision in [DECISIONS.md](DECISIONS.md), before approving Phase 1 installation.
