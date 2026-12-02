<div align="center">

# Hi, I'm Mohammad Tajul Islam 👋
### Senior WordPress & PHP Platform Architect | CRM Integrations, Event-Driven APIs & AI Systems

[![WordPress.org](https://img.shields.io/badge/WordPress.org-Active%20Since%202011-21759B?style=flat-square&logo=wordpress&logoColor=white)](https://profiles.wordpress.org/tajul2010/)
[![Envato / ThemeForest](https://img.shields.io/badge/ThemeForest-Commercial%20Author%20(2018--2025)-82B541?style=flat-square&logo=envato&logoColor=white)](https://themeforest.net/item/medidove-health-and-medical-wordpress-theme/24019196)
[![Packagist](https://img.shields.io/badge/Packagist-wp--service--container-F28D1A?style=flat-square&logo=packagist&logoColor=white)](https://packagist.org/packages/devlinkstudios/wp-service-container)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/webdevtajul/)
[![Remote Ready](https://img.shields.io/badge/Availability-Global%20Remote%20(EST%20%7C%20GMT%20%7C%20GST%20%7C%20AEST)-10B981?style=flat-square)](#collaboration--availability)

</div>

---

### 🧭 Engineering Philosophy & Commercial Track Record
With **10+ years of commercial web engineering experience** (active on WordPress.org since 2011), I specialize in architecting scalable WordPress/Laravel platforms, reusable plugin frameworks, and **fault-tolerant CRM integration pipelines** for B2B and B2B2C workflows.

* **Commercial Product Leadership (ThemeForest, 2018–2025):** Led engineering teams as a **Team Lead** to architect, ship, and scale multiple Envato Elite Author WordPress products (**800+ combined commercial sales**, **4.7–5.0★ ratings**, and **ThemeForest Featured** recognition across *[MediDove](https://themeforest.net/item/medidove-health-and-medical-wordpress-theme/24019196)*, *[Zomata](https://themeforest.net/item/zomata-organic-food-wordpress-theme/23795156)*, *[Kormo](https://themeforest.net/item/kormo-multipurpose-business-corporate-wordpress-theme/22912679)*, and *[Donik](https://themeforest.net/item/donik-charity-fundraising-wordpress-theme/50269309)*)—achieving 98% GTmetrix performance scores, WooCommerce integration, and RTL/WPML compatibility maintained through WordPress 7.x.
* **Framework-Agnostic Architecture:** I treat frameworks strictly as delivery tools—isolating pure domain and application logic inside a framework-agnostic `core/` boundary (**Hexagonal & Clean Architecture**) so business modules remain portable across PHP ecosystems without rewrites.

---

### 🏗️ Core Architectural & CRM Focus

| Domain | Engineering Capabilities & Patterns |
| :--- | :--- |
| **🔄 CRM & Event-Driven Pipelines** | Fault-tolerant integrations with third-party & custom CRMs (**HubSpot, Salesforce/Zoho-ready REST & GraphQL APIs**) via **Transactional Outbox** (`wp_sync_events`), bidirectional webhook listeners (`HMAC-SHA256`), exponential backoff retries, WooCommerce abandoned checkout capture, and E.164 deduplication. |
| **🤖 AI Lead-Gen & Agents** | Decoupled LLM-powered WordPress chatbots (`[ailgc_chat]`) using structured function/tool calling (`capture_lead`) to qualify visitors and dispatch leads into CRM pipelines via HMAC-signed REST webhooks. |
| **🧱 Framework-Agnostic Platforms** | PHP 8.2+ (`strict_types`), Laravel, and WordPress systems grounded in **Hexagonal Architecture, Clean Architecture, SOLID, and CQRS** (segregating read-heavy projections from write-heavy transactional row-locking repositories across MySQL & PostgreSQL). |
| **🎨 Commercial WP & Theme Architecture** | High-performance theme architecture, custom Elementor component libraries, Core Web Vitals optimization (98% GTmetrix), and semantic **Schema.org JSON-LD (AEO)** implementation backed by 7+ years of Envato marketplace leadership. |
| **🛡️ AI Agent Governance** | Specification-driven workflows (`AGENTS.md`, modular `.claude/rules`, and `DECISIONS.md`) enforcing uniform code quality, DB optimization, and security audits across AI coding assistants. |

---

### 🚀 Flagship Systems & Open-Source Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔗 <a href="https://github.com/developerTajul/lead-crm">Lead CRM</a></h4>
      <p>Event-driven WordPress & WooCommerce to HubSpot CRM integration plugin featuring a <b>Transactional Outbox</b>, bidirectional webhook sync, abandoned cart capture, Meta Lead Ads/WhatsApp ingestion, and E.164 deduplication.</p>
      <code>PHP 8+</code> <code>WordPress</code> <code>WooCommerce</code> <code>HubSpot API</code>
    </td>
    <td width="50%" valign="top">
      <h4>💬 <a href="https://github.com/developerTajul/ai-lead-gen-chat">AI Lead-Gen Chatbot</a></h4>
      <p>Standalone, privacy-first WordPress chatbot plugin (<code>[ailgc_chat]</code>) leveraging LLM APIs and structured tool-calling (<code>capture_lead</code>) to qualify prospects and route leads via HMAC-signed webhooks.</p>
      <code>LLM Tool-Calling</code> <code>HMAC-SHA256</code> <code>WP-CLI</code> <code>REST API</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>⚡ <a href="https://github.com/developerTajul/wp-mini-laravel">WP Mini Laravel</a></h4>
      <p>Laravel-shaped starter framework for WordPress plugins with constructor DI, Service Providers, unified <code>Route</code> facade (<code>web.php</code> & <code>api.php</code>), <code>FormRequest</code>, <code>Schema</code> migration engine (<code>dbDelta()</code> + <code>GET_LOCK()</code>), CLI (<code>php mini</code>), and one-command rebranding.</p>
      <code>Laravel Parity</code> <code>CQRS</code> <code>Hexagonal</code> <code>WP-CLI</code>
    </td>
    <td width="50%" valign="top">
      <h4>📦 <a href="https://packagist.org/packages/devlinkstudios/wp-service-container">wp-service-container (Packagist)</a></h4>
      <p>Open-source, PSR-11 compliant auto-wiring Dependency Injection container (<code>psr/container-implementation: 2.0.0</code>) built with the PHP Reflection API and PHPUnit test coverage for decoupled WordPress plugins.</p>
      <code>PSR-11</code> <code>Reflection API</code> <code>Composer</code> <code>PHPUnit</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🏢 <a href="https://github.com/developerTajul/lead-bridge">LeadBridge</a></h4>
      <p>HubSpot-inspired B2B CRM backend built in Laravel using Clean & Hexagonal Architecture across Lead, Contact, Company, Deal, Pipeline, and Activity modules.</p>
      <code>Laravel</code> <code>Clean Architecture</code> <code>DDD</code> <code>MySQL</code>
    </td>
    <td width="50%" valign="top">
      <h4>⚙️ <a href="https://github.com/developerTajul/custom-php-mvc">Custom PHP MVC Framework</a></h4>
      <p>Lightweight PHP 8.2+ MVC framework built from scratch (HTTP lifecycle, middleware pipeline, regex router, and Reflection DI container) to master core framework internals.</p>
      <code>PHP 8.2</code> <code>MVC</code> <code>Middleware</code> <code>Architecture</code>
    </td>
  </tr>
</table>

---

### 🛠️ Technical Stack

<p>
  <img src="https://img.shields.io/badge/PHP%208.2+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel" />
  <img src="https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white" alt="WordPress" />
  <img src="https://img.shields.io/badge/WooCommerce-96588A?style=for-the-badge&logo=woocommerce&logoColor=white" alt="WooCommerce" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

* **CRM & Event-Driven Architecture:** `REST & GraphQL APIs` • `HubSpot CRM API v3` • `Webhooks (HMAC-SHA256)` • `Transactional Outbox` • `Idempotency` • `Meta Graph & WhatsApp Cloud API`
* **AI, SEO & Engineering Governance:** `LLM Function/Tool Calling` • `Schema.org JSON-LD (AEO)` • `AGENTS.md Spec-Driven AI Workflows` • `CQRS & Row-Level Locking`

---

### 🤝 Collaboration & Availability
Open to **Global Remote Senior Engineering & Platform Architecture roles** (Timezone-aligned for **US/EST, UK/GMT, UAE/GST, and Australia/AEST**) as well as async-first distributed engineering teams.
