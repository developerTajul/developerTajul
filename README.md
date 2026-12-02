### Senior WordPress & PHP Platform Architect | Specializing in CRM Integrations, Event-Driven APIs & AI Systems

With **10+ years of commercial web engineering experience** (active on WordPress.org since 2011), I specialize in architecting scalable WordPress/Laravel platforms, reusable plugin frameworks, and **fault-tolerant CRM integration pipelines** for B2B and B2B2C workflows. I treat frameworks strictly as delivery tools—keeping core business logic isolated (`core/`) and portable across PHP ecosystems.

---

### Core Engineering & Architectural Focus
* **CRM Integrations & Event-Driven Pipelines:** Architecting fault-tolerant WordPress and WooCommerce integrations with third-party and custom CRMs (HubSpot, Salesforce/Zoho-ready REST & GraphQL APIs) using the **Transactional Outbox** pattern (`wp_sync_events`), bidirectional webhook listeners (`HMAC-SHA256`), exponential backoff retries, WooCommerce abandoned checkout capture, and E.164 deduplication.
* **AI Lead-Generation & Conversational Agents:** Building standalone LLM-powered WordPress chatbots (`[ailgc_chat]`) using structured function/tool calling to qualify prospects and dispatch leads directly into CRM pipelines via authenticated REST endpoints.
* **Framework-Agnostic Platform & Database Architecture:** Designing decoupled PHP 8.2+ (`strict_types`), Laravel, and WordPress systems grounded in **Hexagonal Architecture, Clean Architecture, SOLID principles, and CQRS** (separating read-heavy projections from write-heavy transactional row-locking repositories across MySQL and PostgreSQL).
* **Specification-Driven AI Governance:** Enforcing uniform code quality and architectural boundaries across AI coding agents (Claude Code, Cursor) using structured rulesets (`AGENTS.md`, modular `.claude/rules`, and Architecture Decision Records).

---

### Flagship Systems & Open-Source Work

* **[Lead CRM](https://github.com/developerTajul/lead-crm)** — Event-driven WordPress & WooCommerce to HubSpot CRM integration plugin featuring a Transactional Outbox, bidirectional webhook sync, WooCommerce checkout/abandoned cart capture, Meta Lead Ads/WhatsApp ingestion, and E.164 deduplication.
* **[AI Lead-Gen Chatbot](https://github.com/developerTajul/ai-leadgen-chatbot)** — Decoupled WordPress chatbot plugin leveraging LLM APIs and structured tool-calling to qualify visitors and route leads directly to CRM webhooks.
* **[WP Mini Laravel](https://github.com/developerTajul/wp-mini-laravel)** — Laravel-shaped starter framework for WordPress plugins featuring constructor DI, `register`/`boot` Service Providers, unified `Route` facade (`web.php` & `api.php`), `FormRequest` validation, `JsonResource`, a `Schema` migration engine (`dbDelta()` boundary + MySQL `GET_LOCK()`), zero-config CLI (`php mini`), and one-command automated rebranding.
* **[devlinkstudios/wp-service-container](https://packagist.org/packages/devlinkstudios/wp-service-container)** ([GitHub](https://github.com/developerTajul/wp-service-container)) — Open-source, Laravel-inspired PSR-11 auto-wiring Dependency Injection container (`psr/container-implementation: 2.0.0`) built with the PHP Reflection API and PHPUnit test coverage for decoupled WordPress plugins.
* **[LeadBridge](https://github.com/developerTajul/lead-bridge)** — HubSpot-inspired CRM backend built in Laravel using Clean & Hexagonal Architecture across Lead, Contact, Company, Deal, Pipeline, and Activity modules.
* **[Custom PHP MVC Framework](https://github.com/developerTajul/custom-php-mvc)** — Lightweight PHP 8.2+ MVC framework built from scratch (HTTP lifecycle, middleware pipeline, regex router, and Reflection DI container) to master core framework internals.

---

### Technical Stack
* **CRM & Event-Driven Systems:** `REST & GraphQL APIs` • `HubSpot CRM API v3` • `Webhooks (HMAC-SHA256)` • `Transactional Outbox` • `Idempotency` • `Meta Graph / WhatsApp API` • `n8n`
* **Backend & Databases:** `PHP 8.2+` • `Laravel` • `WordPress Core` • `WooCommerce` • `MySQL / MariaDB` • `PostgreSQL` • `WP-CLI`
* **Frontend, AI & Tooling:** `JavaScript (ES6+)` • `React.js` • `Tailwind CSS` • `LLM Tool Calling` • `Schema.org JSON-LD (AEO)` • `Docker` • `Git`

---

### Collaboration & Availability
Open to **Remote Senior Engineering & Architecture roles** (Timezone-aligned for US/EST, UK/GMT, UAE/GST, and Australia/AEST) as well as async-first distributed teams.
