### Senior CRM Integration & Platform Architect | B2B/B2B2C Pipelines, WordPress, Laravel & AI Systems

I specialize in architecting **fault-tolerant B2B & B2B2C CRM integration pipelines, bidirectional sync engines, and framework-agnostic WordPress/Laravel platforms**. With **10+ years of commercial web engineering experience** (active on WordPress.org since 2011), I treat frameworks strictly as delivery tools—keeping core business logic isolated (`core/`) and portable across PHP ecosystems while building scalable, event-driven customer acquisition systems.

---

### Core Engineering & CRM Architecture Focus
* **B2B & B2B2C CRM Integration Pipelines:** Designing event-driven architectures connecting multi-channel customer touchpoints (WooCommerce orders/abandoned checkouts, forms, Meta Lead Ads, WhatsApp Cloud API, and `n8n` workflows) directly to **HubSpot CRM** via **Transactional Outbox** queues, idempotent webhook listeners (`HMAC-SHA256`), exponential backoff retries, and E.164 deduplication.
* **AI Lead-Generation & Conversational Agents:** Building decoupled LLM-powered chatbots using structured function/tool calling to qualify visitors and dispatch leads into CRM pipelines via authenticated REST endpoints.
* **Framework-Agnostic Platform & Database Architecture:** Architecting decoupled PHP 8.2+ (`strict_types`), Laravel, and WordPress systems grounded in **Hexagonal Architecture, Clean Architecture, SOLID principles, and CQRS** (segregating read-heavy projections from write-heavy transactional row-locking repositories across MySQL and PostgreSQL).
* **Specification-Driven AI Governance:** Enforcing uniform code quality and architectural boundaries across AI coding agents (Claude Code, Cursor) using structured rulesets (`AGENTS.md`, modular `.claude/rules`, and Architecture Decision Records).

---

### Flagship Systems & Open-Source Work

* **[Lead CRM](https://github.com/developerTajul/lead-crm)** — Production-ready WordPress & WooCommerce to HubSpot CRM integration engine featuring a Transactional Outbox (`wp_sync_events`), bidirectional webhook sync, WooCommerce checkout/abandoned cart capture, Meta Lead Ads/WhatsApp ingestion, and E.164 deduplication.
* **[AI Lead-Gen Chatbot](https://github.com/developerTajul/ai-leadgen-chatbot)** — Decoupled WordPress chatbot plugin (`[ailgc_chat]`) leveraging LLM APIs and structured tool-calling to qualify prospects and route leads directly to CRM webhooks.
* **[WP Mini Laravel](https://github.com/developerTajul/wp-mini-laravel)** — Laravel-shaped starter framework for WordPress plugins featuring constructor DI, `register`/`boot` Service Providers, unified `Route` facade (`web.php` & `api.php`), `FormRequest` validation, `JsonResource`, a `Schema` migration engine (`dbDelta()` boundary + MySQL `GET_LOCK()`), zero-config CLI (`php mini`), and one-command automated rebranding.
* **[devlinkstudios/wp-service-container](https://packagist.org/packages/devlinkstudios/wp-service-container)** ([GitHub](https://github.com/developerTajul/wp-service-container)) — Open-source, Laravel-inspired PSR-11 auto-wiring Dependency Injection container (`psr/container-implementation: 2.0.0`) built with the PHP Reflection API and PHPUnit test coverage for decoupled WordPress plugins.
* **[LeadBridge](https://github.com/developerTajul/lead-bridge)** — HubSpot-inspired B2B CRM backend built in Laravel using Clean & Hexagonal Architecture across Lead, Contact, Company, Deal, Pipeline, and Activity modules.
* **[Custom PHP MVC Framework](https://github.com/developerTajul/custom-php-mvc)** — Lightweight PHP 8.2+ MVC framework built from scratch (HTTP lifecycle, middleware pipeline, regex router, and Reflection DI container) to master core framework internals.

---

### Technical Stack
* **CRM & Event-Driven Systems:** `HubSpot CRM API v3` • `Webhooks (HMAC-SHA256)` • `Transactional Outbox` • `Idempotency` • `Meta Graph / WhatsApp API` • `n8n`
* **Backend & Databases:** `PHP 8.2+` • `Laravel` • `WordPress Core` • `WooCommerce` • `MySQL / MariaDB` • `PostgreSQL` • `REST APIs` • `WP-CLI`
* **Frontend, AI & Tooling:** `JavaScript (ES6+)` • `React.js` • `Tailwind CSS` • `LLM Tool Calling` • `Schema.org JSON-LD (AEO)` • `Docker` • `Git`
