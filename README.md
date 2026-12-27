# Igor (`shu-flow`)

Automation, integration, and tooling engineer for remote **Media, Traffic, and Digital Ops** teams. I build lean Linux/Python/Go services, proxy/routing infrastructure, and local-first desktop tooling without bloated frameworks.

## Core Stack

| Area | Tools & Focus |
| :--- | :--- |
| **Infrastructure & Ops** | Debian 13 VPS, `systemd`, `Caddy` (auto-TLS 1.3), `Xray` / `3x-ui`, `Hysteria2`, `AmneziaWG`, `realm`, domain-based split-routing & static ISP proxy ops, Bash & PowerShell automation |
| **Automation & Backend** | `Python 3.15` (stdlib, `aiogram` v3), `Go 1.26` (`Wails` v3), SQLite (WAL), LLM APIs (prompt caching, token budgets, retry/backoff), automated tests & rollback scripts |
| **Local-First Tooling & UI** | Obsidian (`DataviewJS`, `Templater`, `Task Count`), zero-dependency JS views, scoped OKLCH CSS, `Node.js 26` regression validators |

## Featured Work

### 1. [Obsidian Workspace Template](https://github.com/shu-flow/obsidian-workspace-template) — Public Flagship

Local-first desktop workspace built on vanilla Obsidian Default Dark — zero external themes, zero bundlers, and zero network requests.

- **Architecture:** Declarative Bento dashboard backed by 5 zero-dependency JS views, a single shared runtime, 5 Area Hubs, and a scoped OKLCH *Smoked Indigo Glass* CSS system.
- **Verification:** Built-in zero-dependency Node.js regression validator (`42/42` checks covering JS syntax, CSS specificity budgets, schemas, DOM/SVG invariants, and strict ASCII/English hygiene).
- **Maintainability:** Machine-readable architecture contracts (`AGENTS.md`, `.agents/rules/`) keeping human contributors and AI coding agents aligned without drift.

### 2. Linux VPS & Split-Routing Infrastructure — Live Ops

Self-hosted multi-node Debian 13 environment (`Caddy` auto-TLS 1.3, `Xray/3x-ui`, `Hysteria2`, `AmneziaWG`, `realm` relay) with explicit domain-based split-routing, dedicated US Static ISP proxy egress, key-only SSH hardening, and automated Bash/PowerShell health checks.

### 3. Stateful Telegram AI Assistant — Private · Archived

Previously operated 24/7 Python service (`aiogram` v3, SQLite in WAL mode under a single write lock) integrating LLM APIs with two-tier prompt caching, daily token budgets, exponential retry/backoff (`402/429/502/503`), online backups, checkpoint rollbacks, and `43` automated `pytest` checks. Repository is private due to personal data; architecture walkthrough available on request.

## Contact

- Telegram: [@uidshu](https://t.me/uidshu) · Remote · Async-friendly · UTC+4
