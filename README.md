### Igor (`shu-flow`)

Systems-minded automation and tooling engineer building reliable 24/7 Python/VPS services and local-first JS/Node workspaces for remote media, digital, and operations teams — without heavy frameworks.

**Core Stack**
- **Automation & Integrations:** Python 3.12+, `aiogram` v3, SQLite (WAL), LLM APIs (OpenRouter, multi-tier prompt caching, rate/budget guards, retry/backoff), PowerShell & Bash.
- **Infrastructure & Ops:** Ubuntu 24.04 VPS, `systemd`, automated online backups, low-RAM 24/7 operations (`1 GB RAM`), checkpoint rollback scripts, and automated test suites.
- **Local-First Tooling & UI:** Obsidian (`Bases`, `DataviewJS`, `Templater`, `Web Clipper`), zero-dependency JS views, scoped OKLCH CSS systems, and Node.js regression validators.

### Featured Work

#### 1. [Obsidian Workspace Template](https://github.com/shu-flow/obsidian-workspace-template) — Public Template
A local-first desktop workspace system on vanilla Obsidian Default Dark with zero external themes and zero network requests.
- **Architecture:** 22-line declarative `00_Home.md` Bento cockpit backed by 4 zero-dependency JS views (`home-header`, `home-today`, `area-header`, `campaign-board`), a single shared runtime (`window.__lifeos`), 5 Area Hubs on `Obsidian Bases`, scoped OKLCH CSS snippets, and machine-readable maintainer contracts (`AGENTS.md`, `.agents/rules/`).
- **Workflow & Analytics:** Daily `## Tasks` capture with inline `P1–P4` priorities paired with `P1–P3` project campaign boards, 28-day asymmetric EWMA `Rhythm` analytics, 5-sphere resonance rings (`step-2000` curve, `3xP1/day` anti-inflation cap, Rhythm-isolated Project XP), and Web Clipper presets.
- **Verification:** Built-in zero-dependency Node.js regression validator (`42/42` checks covering JS syntax, CSS `!important` budgets, Bases schemas, DOM/SVG invariants, and strict zero-Cyrillic hygiene).

<img src="https://raw.githubusercontent.com/shu-flow/obsidian-workspace-template/main/assets/dashboard.png" alt="Obsidian Workspace Template" />

#### 2. Stateful Telegram AI Assistant — Private · Production Case Study
Autonomous 24/7 Python Telegram service integrating LLM APIs, long-term memory consolidation, and Vision processing. Repository is private due to personal data; architecture walkthrough available on request.
- **Cost & Reliability:** Two-tier prompt caching (`90–96%` cache hit rate), strict daily token budgets, and resilient API error handling (`402/429/502/503` with exponential backoff).
- **Resource Footprint:** Runs 24/7 on a minimal Ubuntu 24.04 VPS (`1 vCPU / 1 GB RAM`, `~176 MB` peak RAM) with SQLite WAL under a single write lock, automated nightly memory consolidation with loss-protection validation (`Loss-Cap`), and isolated Git audit history.
- **Operations:** `43` automated tests, scripted deployment, online SQLite backups, and checkpoint rollback scripts.

### Contact
- Telegram: [@uidshu](https://t.me/uidshu)
