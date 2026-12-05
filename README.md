### shu (shu-flow)

Tech & automation specialist building practical, local-first tools and AI workflows for small teams and media projects — from 24/7 Python services on Linux VPS to structured Obsidian workspaces without heavy frameworks.

**Core Stack**
- **Automation & Backend:** Python 3.12+, aiogram v3, SQLite (WAL), LLM APIs (OpenRouter, multi-tier prompt caching, rate/budget guards, retry/backoff), PowerShell & Bash.
- **Infrastructure & Ops:** Ubuntu 24.04 VPS, systemd, automated backups, strict low-RAM operations (24/7 on 1 GB RAM), release rollback workflows, automated test suites.
- **Workspaces & UI:** Obsidian (Bases, DataviewJS, Templater, Web Clipper), modular OKLCH CSS/JS, Node.js config & invariant validators.

### Featured Projects

#### 1. [Obsidian Workspace Template](https://github.com/shu-flow/obsidian-workspace-template) — Public Template
A local-first desktop LifeOS workspace built on vanilla Obsidian (Default Dark) with zero external themes and zero network requests.
- **Architecture:** 22-line declarative `00_Home.md` Bento dashboard backed by standalone JS views (`home-header`, `home-today`, `area-header`), a single shared runtime (`window.__lifeos`), 6 Area Hubs on Obsidian Bases, and modular OKLCH CSS snippets.
- **Analytics & Workflow:** P1–P4 task prioritization with Tasks / Extra daily routing, 100-level piecewise sphere progression with a 3×P1/day anti-inflation cap, asymmetric 28-day EWMA Rhythm chart, and Web Clipper presets.
- **Verification:** Built-in Node.js regression validator (38/38 checks covering JS syntax, CSS `!important` budgets, Bases schemas, DOM/SVG invariants, and zero-Cyrillic hygiene).

<img src="https://raw.githubusercontent.com/shu-flow/obsidian-workspace-template/main/assets/dashboard.png" alt="Obsidian Workspace Template" />

#### 2. Stateful Telegram AI Assistant — Private · Production Case Study
Autonomous 24/7 Python Telegram service integrating LLM APIs, long-term memory consolidation, and Vision processing. Repository is private due to personal data; key production metrics below.
- **Cost & Reliability:** Two-tier prompt caching (90–96% cache hit rate), strict daily token budgets, and resilient API error handling (402/429/502/503 with exponential backoff).
- **Resource Footprint:** Runs 24/7 on a minimal Ubuntu 24.04 VPS (1 vCPU / 1 GB RAM, ~176 MB peak RAM) with SQLite WAL under a single write lock, automated nightly memory consolidation with loss-protection validation (Loss-Cap), and isolated Git audit history.
- **Operations:** 43 automated tests, scripted deployment, online SQLite backups, and checkpoint rollback scripts.

### Contact
- Telegram: [@uidshu](https://t.me/uidshu)
