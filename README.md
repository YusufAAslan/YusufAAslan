# Yusuf Aslan

**Full-Stack Engineer · Laravel / PHP / PostgreSQL · AI-augmented development**
Istanbul, Türkiye · Arabic · Turkish · English

I build production CRM/ERP systems (payments, loyalty programs, REST APIs, system-to-system sync and data-heavy reporting) and I ship them with AI coding agents, kept honest by tests, static analysis and CI.

> **Open to new roles**: full-time, remote or hybrid.
> [LinkedIn](https://www.linkedin.com/in/yusuf-aslan-791086282/) · [Email](mailto:yusuf_aslannnn@outlook.com)

## What I work with

| Area | Tools |
|---|---|
| Backend | PHP 8, Laravel, CodeIgniter 3/4, REST APIs (OpenAPI/Swagger), queues and scheduled jobs |
| Data | PostgreSQL, MySQL, query tuning, MySQL → PostgreSQL migration, large Excel import/export |
| Frontend | JavaScript, Vue.js, React, jQuery, Bootstrap/AdminLTE, Vite |
| Integrations | iyzico payments, SMS and push notifications, İYS, WebSockets |
| Quality & DevOps | PHPUnit, PHPStan/Larastan, GitHub Actions CI/CD, Docker, Linux |
| AI | Claude Code, Cursor, Codex · LLM APIs (Claude, OpenAI) · voice AI (ElevenLabs) |

## How I work with AI agents

1. **Rules first.** Each repository gets an `AGENTS.md` / `CLAUDE.md` with its commands, conventions and test standard, so every agent starts from the same ground truth.
2. **Parallel, independent tasks.** Work is split so several agent sessions can run at once without touching the same files.
3. **Test-first.** The failing test comes before the change, on the same database engine as production.
4. **Gates, then a human.** PHPUnit, Larastan and CI must pass before review; nothing merges on an agent's word alone.

The aim is faster delivery with the same quality bar, not code nobody has read.

## Recent work (private repositories)

**Umran Oto: vehicle-inspection platform and CRM** (2025–2026, 380+ commits)
- iyzico payments: reconciliation for failed-but-charged payments, TCKN validation, atomic callback transactions
- Plus Card prepaid loyalty program: activity filters, queued exports, SMS + push notifications on credit expiry
- REST endpoints with OpenAPI docs, Umram Online ↔ CRM sync, role-scoped access for regional managers and dealers
- Large-export and list performance fixes; cross-repository architecture docs used by agents and developers

## Selected public projects

| Project | Stack | What it shows |
|---|---|---|
| [**finjan**](https://github.com/YusufAAslan/finjan) · [live](https://finjan.cafe) | Laravel 13, PHP 8.4, Bootstrap 5, Claude API | Coffee-shop platform running in production: bilingual storefront, online ordering, loyalty club, POS, sales analytics, an AI menu assistant (Claude) and 230+ tests |
| [mini-crm](https://github.com/YusufAAslan/mini-crm) | Laravel, PostgreSQL | REST API for employees and tasks |
| [fullstack-Blog-project](https://github.com/YusufAAslan/fullstack-Blog-project) | Laravel, React, MySQL | Full-stack app: API back end + React front end |
| [Clinic_And_Store](https://github.com/YusufAAslan/Clinic_And_Store) | PHP MVC, JavaScript | Multilingual (EN/AR) site with admin panel and e-payment |
| [PHP_MVC_UDEMY_CLONE](https://github.com/YusufAAslan/PHP_MVC_UDEMY_CLONE) | PHP MVC | Course platform with a control panel, no framework |
