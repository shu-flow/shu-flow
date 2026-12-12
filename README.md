# Igor (`shu-flow`)

Automation, integration, and tooling engineer for remote **Media, Traffic, and Digital Ops** teams. I build lean Linux/Python services, proxy/routing infrastructure, and local-first JS/Node workspaces without bloated frameworks.

## Core Stack

| Area | Tools & Focus |
| :--- | :--- |
| **Infrastructure & Ops** | Debian 13 VPS (`1 vCPU / 2 GB RAM`), `systemd`, `Caddy` (auto-TLS 1.3), `Xray/3x-ui`, domain-based split-routing & static ISP proxy ops, Bash & PowerShell automation |
| **Automation & Backend** | Python 3.12+, `aiogram` v3, SQLite (WAL), LLM APIs (OpenRouter, prompt caching, token budgets, retry/backoff), automated tests & rollback scripts |
| **Local-First Tooling & UI** | Obsidian (`Bases`, `DataviewJS`, `Templater`, `Web Clipper`), zero-dependency JS views, scoped OKLCH CSS, Node.js regression validators |

## Featured Work

### 1. [Obsidian Workspace Template](https://github.com/shu-flow/obsidian-workspace-template) — Public Flagship

Local-first desktop workspace built on vanilla Obsidian Default Dark — zero external themes, zero bundlers, and zero network requests.

<a href="https://github.com/shu-flow/obsidian-workspace-template">
  <img src="https://raw.githubusercontent.com/shu-flow/obsidian-workspace-template/main/assets/dashboard.png" alt="Obsidian Workspace Template Dashboard" />
</a>

- **Architecture:** Declarative Bento dashboard backed by 4 zero-dependency JS views, a single shared runtime, 5 Area Hubs (`Obsidian Bases`), and a scoped OKLCH *Smoked Indigo Glass* CSS system.
- **Verification:** Built-in zero-dependency Node.js regression validator (`42/42` checks covering JS syntax, CSS specificity budgets, Bases schemas, DOM/SVG invariants, and strict ASCII/English hygiene).
- **Maintainability:** Machine-readable architecture contracts (`AGENTS.md`, `.agents/rules/`) keeping human contributors and AI coding agents aligned without drift.

### 2. Linux VPS & Split-Routing Infrastructure — Live Ops

Self-hosted Debian 13 (`1 vCPU / 2 GB RAM`) environment running `systemd` services, `Caddy` (TLS 1.3), and `Xray/3x-ui` with explicit domain-based split-routing, dedicated US Static ISP proxy egress, and Bash/PowerShell automation for routine maintenance.

### 3. Stateful Telegram AI Assistant — Private · Archived Production Build

Previously operated 24/7 Python service integrating LLM APIs (OpenRouter), long-term memory consolidation, and Vision processing (built on an earlier Ubuntu 24.04 `1 GB RAM` VPS; next lightweight Debian 13 iteration planned). Repository is private due to personal data; architecture walkthrough available on request.

- **Stack & Storage:** Python 3.12+, `aiogram` v3, and SQLite in WAL mode under a single write lock, with automated nightly memory consolidation and loss-protection checks.
- **Cost & Resilience:** Two-tier prompt caching (measured on warm multi-turn sessions), strict daily token budgets, and exponential retry/backoff for upstream API errors (`402/429/502/503`).
- **Operations:** Automated `pytest` suite (`43` checks), scripted deployment, online SQLite backups, and checkpoint rollback scripts.

## Contact

- Telegram: [@uidshu](https://t.me/uidshu) · Remote · Async-friendly · UTC+4
