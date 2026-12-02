# Ji Jungmin

**AI-Native Senior Backend Engineer | Java/Spring · 18 yrs in Large-Scale Commerce · MSA · Kafka · Sharding · 3 yrs Team Lead · Ships AI Full-Stack Products · Claude Code-Driven Legacy Modernization**

✉️ kaos1025@gmail.com · 🔗 [github.com/kaos1025](https://github.com/kaos1025)

---

## Summary

> Senior backend engineer with 18 years in large-scale commerce, now pairing that depth with AI/full-stack indie products. End-to-end ownership from architecture and technical decisions through team execution and production operations.

- **16 years** at Auction/Gmarket; **3 years** leading the Item Engineering team (up to 19 engineers)
- Full-lifecycle architecture, build, and operations of a product platform at **300M+ records · thousands of TPS**
- Legacy modernization specialist — MSA migration, MySQL sharding, MSSQL→MongoDB migration, and zero-downtime large-scale data migration
- **Personally designs, ships, and operates AI/full-stack indie products** — including a released Google Play app (SuppleCut), a D2C commerce store taking live payments (jullyssy.shop), and a B2B hotel QR-ordering PWA delivered to a real client (Pizza of Legend)
- **AI-native engineering in practice**: applies a Claude Code-based development workflow directly to legacy modernization at work, solo full-stack product launches, and operations automation — and designs and builds the multi-LLM routing, cost controls, and safety guardrails behind them

---

## Skills

| Category | Technologies |
| --- | --- |
| **Backend** | Java 21 (primary), Spring Boot 3.x, C#.NET, Python 3.11 |
| **Frontend / Mobile** | Next.js 14 (App Router), Flutter / Dart, Preact + Vite |
| **DB / Storage** | MySQL (Sharding), MSSQL, Oracle, MongoDB (WiredTiger), PostgreSQL, Redis, Supabase |
| **Messaging / Pipeline** | Apache Kafka, Apache Spark (Streaming), APScheduler |
| **Infra / Ops** | Kubernetes (Private Cloud), Prometheus, Grafana, DataDog ｜ GitHub Actions (CI/CD), Docker, Vercel, Cloudflare Pages & Workers, Supabase Edge Functions, Firebase (App Check · Analytics) |
| **Middleware** | Apache ShardingSphere-JDBC |
| **AI / ML / LLM** | Gemini & Claude API integration, cost-tiered multi-model routing, routing via Cloudflare AI Gateway, LLM cost-control patterns (caching, rate limiting, spend-cap circuit breaker), AI-native development workflow (Claude Code-driven legacy conversion, architecture design, test and review automation) |
| **Payments** | TossPayments, Google Play Billing (IAP) |
| **Collaboration / Testing** | Git, Jira, Postman, Playwright (E2E), Vitest |
| **Architecture** | MSA, CQRS, Event-Driven, Saga Pattern, DDD, BFF/Proxy, Idempotent Job Queue |

---

## Experience

### 🏢 Bithumb — BOS 3.0 Modernization Project (Freelance)

**Backend PL (Project Leader)** · Aug 2026 – Present *(launch targeted for Jul 2027)*

> Backend PL on a back-office modernization project upgrading the internal operations system (BOS 1.0) to its next-generation replacement (BOS 3.0).

- **Full legacy modernization**: designed and led the conversion of roughly 100 PHP-based internal operations screens into a Java 17+ / Spring Boot REST API + React frontend architecture
- **Backend architecture & API development**: designed and built REST APIs for frontend integration, Oracle SQL and JPA-based data modeling and persistence layer, and integration with the client's shared components
- **Leading outsourced development**: coordinated API specs and schedules with outsourced frontend and publishing staff
- **AI-native legacy conversion**: applied a Claude Code-based AI-assisted development workflow end to end across the PHP → Spring Boot/React conversion (~100 screens), API design, and test authoring — maximizing productivity on a large-scale legacy migration
- **Stack**: `Java 17+`, `Spring Boot`, `Oracle SQL`, `JPA`, `REST API`, `React (integration)`, `Git`, `Claude Code`

---

### 🏢 Gmarket Inc.

**Item Engineering Team Lead** · Sep 2011 – Nov 2024 *(13 yrs 3 mos)*

> Led the core domain team owning the entire Gmarket/Auction product registration, edit, and query platform. Team of up to 19.

#### 📦 Product Description MongoDB Migration & MSA Transition

`Oct 2023 – Aug 2024` · **Role: Architecture design · Technical decisions · Project lead**

- **90% storage reduction** (13TB → 1.33TB): MSSQL dual-write → MongoDB BSON + Snappy/Zlib compression + MD5 deduplication
- Migrated **1B+ records / ~13TB** safely via a **zero-downtime 5-phase transition**
- Designed for Write **50–150 TPS / ~20ms avg latency**, Read **5,500 TPS steady / 16,000 TPS peak**
- Selected MongoDB after a quantitative comparison of 5 databases (PostgreSQL, Elasticsearch, Cassandra, Redis, MongoDB) — led the team's technical decision
- Split into 3 collections (`descriptionMeta / description / descriptionUpdateHistory`) to minimize update overhead
- Established an RDB-fallback strategy during MongoDB outages to preserve service continuity

#### ⚙️ ESM+ Product Registration/Edit Backend Re-architecture

`2022 – Jun 2024` · **Role: Project lead · Backend architect**

- **~30% productivity gain (est.)**: consolidated dual legacy/new systems into a single unified system; one shared module deployed across both Gmarket and Auction (estimated from eliminated per-site duplicate development effort)
- **~25% QA-time reduction (est.)**: module-level independent testing narrowed QA scope
- Completed **zero-downtime migration of 100M of 300M total records (30%)** — Facade pattern + progressive 3-stage transition
- Decomposed a monolith into 3 domain modules (core product info / shipping / options); Saga pattern + compensating transactions for data consistency
- Built real-time consistency-validation batches + auto-recovery; Kafka-based event sync
- Ran a 2.5-year roadmap, stakeholder alignment, and dev standards (code review, API design guides)

#### 🗄️ Sharded MySQL Cluster Product Query Platform

`2022` · **Role: System architect · Tech lead**

- **Stable 8,000 TPS under event traffic**: resolved single-MSSQL bottleneck (CPU/Memory limits during events) with a 4-shard MySQL cluster
- **Eliminated SPOF**: independent per-shard operation blocks single points of failure and prevents service-wide cascading outages
- Evenly distributed **~300M product records** across 4 shards (Modular Sharding strategy)
- Chose MySQL + ShardingSphere-JDBC after a PostgreSQL vs MySQL analysis — license-cost savings vs MSSQL
- Designed a custom near-real-time sync pipeline (`MSSQL → Kafka → MySQL`, Spark Job + Spring Boot Consumer) where standard CDC was not viable
- **Improved JVM cold start from 3s → 20–40ms** (root-caused via DataDog instrumentation, applied Spring WarmUp)

#### 🛍️ Gmarket/Auction Product 2.0 (Product DB Integration & Registration Overhaul)

`2017` · **Role: Backend lead · DB modeling · Project management**

- Unified Gmarket/Auction's dual product DBs and registration/edit systems — improved seller experience and internal operational efficiency
- Led full DB modeling and service architecture; designed an extensible structure for multi-channel and varied sales types (single/multi/bundle)
- **Led 8 external developers**, reviewed deliverable quality, managed schedule

#### 🔧 ESM+ Unified Seller Tools TF

`2011 – 2012` · **Role: Backend developer**

- Joined the Auction/Gmarket service integration (ESM+) task force; designed and integrated Auction product-domain APIs
- Secured cross-service data compatibility and removed redundancy

---

### 🏢 eBay Auction Co.

**Item Team** · May 2008 – Sep 2011 *(3 yrs 5 mos)*

- Backend/frontend development and maintenance for Auction product registration/edit/query
- Built the product auction system and a bulk-integration OpenAPI for sellers
- `C# .Net / MSSQL / Windows Server`

---

### 🏢 TmaxSoft Co.

**Staff Engineer** · Oct 2006 – Mar 2008 *(1 yr 6 mos)*

- Citibank PNC project: GIRO/CMS auto-transfer registration/change/query development, monthly fee batch jobs
- Voluntarily moved on to gain large-scale commerce domain experience (joined Auction)

---

## Side Projects (Indie Product Development)

> Using 18 years of backend experience plus AI-assisted development (Claude Code) to personally design, build, ship, and operate full-stack / AI / automation products. Applies senior backend depth across many domains — payment PG integration, multi-LLM routing, backend proxy & circuit-breaker patterns, and trading automation.

### 🐾 PetCut — AI Pet Food + Supplement Combo Analyzer (US pet market)

`2026 – ongoing` · **Solo Developer (Architect · Backend · Frontend)** · [github.com/kaos1025/PetCut](https://github.com/kaos1025/PetCut)

- **Combo-analysis engine design**: not single-product scanning but "food + supplement combo" analysis — simultaneously evaluates weight-based toxicity thresholds (D3, Iron, Ca), ingredient overlap, and mechanism conflicts, differentiating from single-scan services
- **LLM cost-control backend**: Supabase Edge Function (Deno/TS) proxy isolates API keys server-side + IP/device rate limiting + spend-cap circuit breaker + catalog cache pre-lookup to minimize LLM call cost
- **BM pivot decision, then the implementation**: live-validated a paid IAP report ($1.99) on the Android internal track, then pivoted to a web-only free model with Chewy/Amazon affiliate based on market data — and built the pivot out myself: staged affiliate redirect routing, product-type-aware link generation, routing-stage event tracking, and affiliate-network site verification
- **Guards against false positives**: data-provenance labelling on analysis output, a neutral `no_products` state that prevents stale results from lingering when nothing is recognized, and prompt parity-hash locks that detect unreviewed engine-prompt changes — plus domain corrections such as copper threshold banding and breed-name canonicalization
- **Stack**: Flutter, Supabase Edge Functions (Deno/TS), Supabase Postgres, Gemini Flash, Cloudflare Pages, Playwright E2E

### 🧪 SuppleCut — AI Supplement Stack Analyzer (app + web checker)

`2026 – ongoing` · **Solo Developer (full-stack)** · [supplecut.com](https://supplecut.com) · [github.com/kaos1025/yak-biseo_mvp](https://github.com/kaos1025/yak-biseo_mvp) · Released on Google Play

- **Multi-LLM routing**: Gemini Flash (free, deterministic analysis — OCR, dedup, UL calculation) → Claude Sonnet (paid IAP $1.99, narrative explanation) — "Decisions by Engine, Explanations by AI" to separate cost from quality
- **Key-isolating proxy backend (Cloudflare Workers)**: Firebase App Check verification middleware + rate limiting + CORS allowlist removed API keys from the client; Claude traffic moved behind Cloudflare AI Gateway (for geo routing), with a dedicated vitest suite (7 files) guarding the auth, rate-limit, and error contracts
- **Built a new free web-checker channel (`/check`)**: an install-free entry point as a Preact + Vite MPA — zero regression on the existing production landing page (1-line diff), a 26KB gzip bundle budget, defensive envelope parsing that never recomputes server verdicts (guards for blocked responses, missing candidates, markdown fences), 65 unit/render tests, and an independent code-review sign-off separate from the author
- **Passed 20/20 pharmacist-reviewed test cases** (3–12 product cases, including edge cases like 7-product GABA pathway overlap)
- **Designed a measurable product-validation system**: a funnel event contract (analysis start → complete → result → paywall → purchase) with an explicit privacy boundary (never send ingredients, doses, images, or identifiers), build-time cohort separation, a 9-scenario DebugView release gate, and pre-registered decision criteria (GO / ITERATE / STOP) for a 5-person pilot expanding to 25
- **Concept → Google Play closed beta in one month, now fully released** — Google Play Billing IAP integrated (verified on real devices), plus operational hardening such as content-hash analysis cache keys and duplicate-purchase prevention
- **Stack**: Flutter / Dart, Cloudflare Workers (proxy) · AI Gateway · Pages, Firebase App Check & Analytics, Preact + Vite, Google Gemini API, Anthropic Claude API, Google Play Billing, Vitest

### 🛒 Jullyssy Mall — Women's Fashion D2C Store (client project)

`2026 – ongoing` · **Solo Developer (full-stack)** · [jullyssy.shop](https://jullyssy.shop) (live, taking real payments)

- **Concept → live in ~1 month** — a real client project migrating a Naver Smart Store into an independent D2C store; bulk-imported existing products via the Naver Commerce API
- **Payment/order reliability**: TossPayments integration (card, bank transfer, KakaoPay, NaverPay) + raw-response JSONB retention (for dispute handling); atomic stock decrement via RPC + Order Snapshot pattern for concurrency and order accuracy — now past PG review and processing real payments
- **External-channel sync operations**: a cron that syncs Smart Store stock, sold-out state, and selling status; routed through a static-IP proxy to satisfy the external API's IP allowlist; 429 rate-limit backoff; and a no-op UPDATE / cache-invalidation skip when stock is unchanged, cutting needless writes
- **Automated SEO backend pipeline**: Supabase Edge Function (seo-generate-worker) + pg_cron schedule + dead-letter queue + stuck-recover logic for automated metadata generation and an approval workflow (cron frequency tuned to the DB IO budget)
- **Search-acquisition measurement loop**: Google Search Console performance snapshots (with URL-inspection timeouts bounded to fix 504s), a Naver RSS product feed + Search Advisor integration, BreadcrumbList / FAQPage JSON-LD on PDPs, and Naver Analytics (WCS)
- **Full commerce operations**: Kakao OAuth login, coupons (fixed/percentage, minimum-order), reviews (rating + image + height/weight/size tag-summary RPC), a 4-phase returns/exchanges flow (backend, admin, my-page, webhook sync), automatic delivery completion from tracking-number polling (dry-run preview gate → runbook promotion), admin (products, orders, tracking numbers, banners) — scaled progressively across 58 migrations
- **Operational hardening**: Sentry error monitoring, 8 passing Playwright E2E specs (auth, order, cancel, coupon, guest cart, admin), RLS + service-role separation, raw-source retention + HTML sanitization for imported product descriptions
- **Stack**: Next.js 14 (App Router), Tailwind + shadcn/ui, Supabase (PostgreSQL + Auth + Storage + Edge Functions), TossPayments, Sentry, Vercel, Playwright E2E

### 📈 KronosStock — Korean-Equity Research Ledger + Autonomous Paper Trading (real orders structurally blocked)

`2026 – ongoing` · **Solo Developer (Backend + ML Integration)** · [github.com/kaos1025/KronosStock](https://github.com/kaos1025/KronosStock)

- **Productionizing a research model**: vendored AAAI 2026 Kronos-mini directly into a KOSPI/KOSDAQ daily price-prediction pipeline — CPU inference with a once-per-process singleton load for resource efficiency
- **Permanent ledgers with a no-look-ahead contract**: inputs, scores, AI requests/responses, and settlement live in separate TTL-free append-only SQLite ledgers enforcing four canonical timestamps (`as_of`, `source_as_of`, `ingested_at`, `available_data_cutoff`) — tests fail if any post-cutoff data reaches a feature, corrections are appended as new events rather than overwriting, and every decision is settled at T+1 / T+5 / T+20
- **A deterministic control layer on top of LLM output**: the AI only emits schema-validated proposals and **the deterministic risk engine owns the final quantity** — malformed JSON, uncited claims, cross-symbol comparison, timeouts, and provider failures all fail closed into abstention, while position/aggregate exposure caps, a daily loss stop, and a drawdown kill switch are enforced in code
- **Real orders blocked by construction**: a paper fill can only use the *next* session's observation, never the one the decision was made from; broker order APIs are excluded by a static dependency scan; every execution gate is disabled by default behind a shadow-mode-first rollout; run/source/feature status taxonomies stay separate and license-unverified data contributes zero
- **External-API ops + testing/CI-CD**: 3-tier data fallback (incl. a brokerage Open API) with rate-limit handling; network-free tests via model stubs + fakeredis; large pytest suites over risk, ledger migrations, and the read-only API (single files exceeding 2,000 lines); systemd services/timers plus auto-deploy to a VPS via GitHub Actions
- **Stack**: Python 3.11/3.12, FastAPI, SQLite (append-only ledger), Redis, APScheduler, PyTorch CPU, Docker Compose, systemd, GitHub Actions

### 🍕 Pizza of Legend Express — B2B Hotel QR-Ordering PWA

`2026` · **Solo Developer (full-stack)** · [github.com/kaos1025/Pizza-of-Legend-Express](https://github.com/kaos1025/Pizza-of-Legend-Express) · **In real B2B operation**

- **Delivered to and operated by a real business client**: a QR-ordering system for a business serving foreign guests at 5 hotels in Yeongjong, Korea — no-sign-up, no-install QR-scan PWA, running on real users and real orders
- **Order integrity without authentication**: client-submitted prices are never trusted — the server re-reads the DB and recomputes the total; IP-based rate limiting (429 + Retry-After); bots caught by a honeypot field get a fake success response; room numbers are regex-validated server-side — removing login bought UX without trading away security
- **Business hours enforced at the DB trigger**: a Postgres BEFORE INSERT trigger reads the store's JSONB settings, decides in Asia/Seoul time, and handles hours that cross midnight; its exceptions map to 409 + an error code that drives localized messaging — closing the direct-API-call and stale-tab loopholes
- **Multilingual ordering + multi-channel order alerts**: EN / 中文 / 日本語 (next-intl), Supabase Realtime monitoring plus TTS voice, Web Push, and Telegram (configurable from the owner's admin UI) — a missed order is lost revenue for the store
- **Stack**: Next.js 14, next-intl, Zustand, Supabase (Realtime + Postgres + Edge Functions), PWA, 10 Playwright E2E specs

### 🧩 Other Projects

- **📨 Slack Webhook Hub** ([github.com/kaos1025/slack-webhook-hub](https://github.com/kaos1025/slack-webhook-hub)) — a retry-safe idempotent job queue + channel-routing Slack command hub. Next.js / TypeScript / Supabase.

---

## Education & Certifications

**Inha University** — B.S. in Computer Science · 1999 – 2006

- Engineer Information Processing (정보처리기사)
- 🏆 **Gmarket DNA Awards, H1 2023** — recognized for domain expertise and proactive problem-solving
