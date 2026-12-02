# Architecture — Universal School Automation Platform

| Field | Value |
|---|---|
| Status | v0.2 — approved in principle (2026-12-02) |
| Related | [PRD.md](./PRD.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) · [SECURITY.md](./SECURITY.md) · [ROADMAP.md](./ROADMAP.md) |

---

## 1. Architectural principles

1. **The database is the security boundary.** Tenant isolation and authorisation are enforced by PostgreSQL Row Level Security (RLS), not only by application code. A bug in one client should not be able to leak another school's data.
2. **One backend, many thin clients.** Web, mobile and desktop all call the same Supabase backend through one shared, typed TypeScript layer. Business rules aren't re-implemented per platform.
3. **Put business logic where every client can reach it.** Multi-step writes live in Postgres functions (RPC) or Edge Functions, **not** in Next.js server actions that the mobile app can't call.
4. **Boring, managed infrastructure.** With about 2 hours a day, every hour spent operating servers is an hour not spent on the product.
5. **Typed end to end.** Database → generated types → Zod schemas → UI. Schema drift fails at compile time.
6. **Privacy by design.** Data minimisation, separate sensitive storage, no personal data in logs or analytics, AI with least privilege.
7. **Build for change.** Modular domains, feature flags and migrations-only schema changes.

## 2. System context

```mermaid
flowchart LR
  subgraph Clients
    W[Web app<br/>Next.js]
    M[Mobile app<br/>Expo / React Native]
    D[Desktop<br/>Tauri shell — later]
  end

  subgraph Supabase["Supabase (per environment)"]
    AUTH[Auth<br/>JWT, MFA]
    API[PostgREST API<br/>+ RPC functions]
    DB[(PostgreSQL<br/>RLS, triggers, audit)]
    ST[Storage<br/>private buckets]
    RT[Realtime]
    EF[Edge Functions<br/>privileged + 3rd-party work]
    CRON[pg_cron / queues]
  end

  subgraph ThirdParty["Third-party services"]
    EMAIL[Email provider]
    PUSH[Expo Push]
    AI[LLM provider<br/>zero-retention]
    PAY[Payment gateway — later]
    OBS[Sentry / logs]
  end

  W & M & D --> AUTH
  W & M & D --> API
  W & M & D --> ST
  W & M --> RT
  W & M & D --> EF
  API --> DB
  RT --> DB
  EF --> DB
  CRON --> EF
  EF --> EMAIL & PUSH & AI & PAY
  W & M --> OBS
```

## 3. Technology stack

| Layer | Choice | Why | Alternatives considered |
|---|---|---|---|
| Monorepo | **pnpm workspaces + Turborepo** | Shared packages, cached builds, simple | Nx (heavier), Yarn |
| Language | **TypeScript (strict)** everywhere; SQL for the database | One language across clients | — |
| Web | **Next.js (App Router)** + React Server Components | SSR for fast dashboards, mature ecosystem, Vercel hosting | Remix/React Router, Vite SPA |
| Web UI | **Tailwind CSS + shadcn/ui (Radix primitives)** | Accessible primitives, we own the component code, premium look | MUI, Chakra, Mantine |
| Tables / forms | **TanStack Table**, **React Hook Form + Zod** | Typed, headless, flexible | AG Grid (cost) |
| Data fetching | **TanStack Query** (client), RSC for server reads | Caching, mutations, offline support on mobile | SWR |
| Mobile | **Expo (managed) + Expo Router + React Native** | One codebase for iOS and Android, OTA updates, EAS builds | Flutter (different language), native |
| Mobile UI | **NativeWind** (Tailwind for RN) + our own primitives | Shared design tokens with web | Tamagui, RN Paper |
| Desktop | **Tauri v2** (later) | Small binaries, secure IPC, Rust core | Electron (heavier) |
| Backend | **Supabase**: Postgres, Auth, Storage, Realtime, Edge Functions | Postgres + RLS + auth in one managed product; open source, so self-hosting is possible | Firebase (no SQL/RLS), custom NestJS + RDS (more ops) |
| DB testing | **pgTAP** via `supabase test db` | RLS tests run inside Postgres | — |
| Unit tests | **Vitest** | Fast, TS-native | Jest |
| E2E (web) | **Playwright** | Reliable, multi-browser | Cypress |
| E2E (mobile) | **Maestro** (later) | Simple flows for Expo | Detox |
| Validation | **Zod** | Shared schemas for clients and edge functions | Valibot |
| i18n | **next-intl** (web), **i18next** (mobile), shared message catalogues (`en`, `ar`) | English + Arabic at launch, full RTL | — |
| PDF (bilingual) | HTML → PDF with embedded Arabic fonts and proper text shaping (headless Chromium in a Node function) | Arabic shaping and RTL in PDFs is unreliable in many lightweight PDF libraries | React-PDF (verify Arabic shaping first) |
| Email | **Resend** or **Postmark** | Developer-friendly transactional email | SES |
| Observability | **Sentry** (errors), Supabase logs, privacy-configured product analytics (PostHog, optional) | Low setup cost | Datadog (cost) |
| AI | Provider-agnostic gateway in Edge Functions (OpenAI / Anthropic / Google) | Avoid lock-in; one place for quotas and redaction | Direct client calls (**rejected**: leaks keys, no control) |
| Hosting | **Vercel** (web), **Supabase Cloud** (backend), **EAS** (mobile builds) | Zero-ops | Self-hosted |

> **Versions:** exact versions are pinned in the repository (lockfile + `packageManager` field). Toolchain baseline checked on 2026-12-02: Node 24 LTS, pnpm 12, Turborepo 2, **TypeScript 6.0.x**, ESLint 10, Prettier 3, Vitest 5, Playwright 1.6x, Supabase CLI 3, Next.js 16, Tailwind 4, Zod 4.
> TypeScript 7 is available but **not** adopted yet: `typescript-eslint` currently supports TypeScript below 6.1 only. Revisit when the lint tooling supports it.
> One known pain point is that the Expo SDK pins a specific React version, and Next.js may need a different one. Packages shared by both apps must not depend on a specific React version (see §11).

## 4. Repository structure (planned)

```
/
├── apps/
│   ├── web/                 # Next.js — admin, staff, parent and student portals
│   ├── mobile/              # Expo — teacher, parent and student apps (one app, role-based)
│   └── desktop/             # Tauri shell (later)
├── packages/
│   ├── core/                # Pure TS domain logic: rules, calculations, permissions map, Zod schemas
│   ├── db/                  # Generated Supabase types, typed client factory, query helpers
│   ├── api/                 # Typed service layer (students.list, attendance.mark, …) used by all apps
│   ├── design-tokens/       # Colours, spacing, typography, radii → Tailwind and NativeWind configs
│   ├── ui-web/              # shadcn-based component library for web
│   ├── ui-native/           # RN primitives (later)
│   ├── i18n/                # Message catalogues and locale helpers
│   └── config/              # Shared tsconfig, eslint, prettier, vitest presets
├── supabase/
│   ├── migrations/          # Timestamped SQL migrations (the only way the schema changes)
│   ├── functions/           # Edge Functions (Deno): ai-gateway, notifications, pdf, webhooks
│   ├── tests/               # pgTAP tests: RLS isolation, functions, constraints
│   ├── seed.sql             # Minimal deterministic seed
│   └── config.toml
├── tooling/
│   └── seed-generator/      # Synthetic data generator (fake names, fixed random seed)
├── docs/                    # These documents and ADRs (docs/adr/NNNN-title.md)
└── .github/workflows/       # CI pipelines
```

### Dependency rules (enforced with ESLint boundaries)

```
apps/*  →  packages/api  →  packages/db  →  (Supabase client)
   │            │
   │            └──────→  packages/core   (no I/O, no React; pure functions)
   └──→ packages/ui-*  →  packages/design-tokens
```

- `core` must not import React, Next.js, Expo or Supabase. It is portable and unit-testable.
- `api` is the **only** place that talks to Supabase, so swapping or adding a transport later stays local.
- Apps never import from each other.

## 5. Multi-tenancy model

### 5.1 Decision: shared database, shared schema, `tenant_id` on every row

| Option | Isolation | Cost / ops | Cross-tenant platform reporting | Verdict |
|---|---|---|---|---|
| Database per tenant | Strongest | High: N migrations, N backups | Hard | Rejected for now |
| Schema per tenant | Strong | Medium-high; fights Supabase tooling | Hard | Rejected |
| **Shared schema + `tenant_id` + RLS** | Strong *if tested* | Lowest; one migration path | Easy | **Chosen** |

**Mitigations for the chosen model:**
- Every tenant table has `tenant_id NOT NULL`, and branch-scoped tables add `branch_id`.
- **Composite foreign keys** `(tenant_id, x_id)` make it impossible at the database level for a row to reference another tenant's row (details in DATABASE_DESIGN §3).
- RLS is enabled on **every** table in exposed schemas. CI fails if a table has RLS disabled.
- An automated pgTAP test suite tries cross-tenant reads and writes for every table.
- Escape hatch: a very large customer can later be moved to a **dedicated Supabase project** running the same migrations (the "silo" tier). The application code doesn't change, only the connection settings.

### 5.2 Hierarchy (decided: organisation → tenant → branch)

```
Platform
└── Organisation (the customer and billing account: a school group, or one school)
    └── Tenant (one school; THE isolation boundary for all school data)
        ├── Branches (campuses)
    │   └── Sections, timetable, attendance, … (branch-scoped)
        ├── Academic years → terms
        ├── Grade levels, subjects, grading scales (tenant-wide configuration)
        └── People: students, guardians, staff (tenant-wide, linked to branches through enrolment or assignment)
```

**Why the organisation sits above the tenant:**
- Schools in a group often have different curricula, grading, fee structures and principals. Keeping each school as its own tenant keeps configuration and isolation simple.
- The organisation owns billing, plan limits and **aggregated** cross-school reporting.
- `tenant_id` stays the isolation key on every school-data row. The organisation is **not** a second isolation key on every table. Only `tenants.organization_id` links upward.

**Organisation access rules:**
- Organisation roles (`org_owner`, `org_admin`) get **consolidated statistics only**, through dedicated `security definer` reporting functions such as `org_attendance_summary(org_id, range)`. These check organisation membership and return counts and rates, not student rows. Any figure based on fewer than a configurable minimum group size (default 5) is suppressed.
- Individual student record access requires an **organisation access grant** (`org_access_grants`): requested with a reason, approved by the school's owner, scoped, time-limited and revocable. While active, the grant gives the user a temporary, read-only tenant scope that RLS recognises. Student detail views read through audited RPCs, so every record viewed under a grant is logged.
- Moving a student between two schools in the same organisation is a **transfer**: the record is exported from one tenant and imported into the other with the guardian's consent. Records are never shared across tenants.

Trade-off: cross-school features such as a family with children in two schools of the same group need explicit linking. Guardians can still use one login, because memberships can span several tenants.

### 5.3 Active-tenant context

- A user can belong to several tenants. After login the client selects an **active tenant** (and optionally a branch), remembers it locally, and sends `tenant_id` explicitly in queries.
- RLS **never trusts** the client's choice. It checks that `auth.uid()` has an active membership granting the required permission in that tenant or branch.
- Later optimisation: a Supabase **Custom Access Token Hook** can put membership summaries into JWT claims to make RLS faster. The trade-off is that claims go stale until the token refreshes (about an hour), so revoking access becomes slower. Start with table lookups, which are always fresh, and measure first.

### 5.4 Data residency: deployments ("cells")

Data residency is **configurable** by running the same system in more than one place.

```
Control plane (small, holds NO student data)
  └── directory: organisation → deployment, login discovery, price book
Deployment "dev-local"        → local Docker Supabase, fictional data only
Deployment "staging"          → Supabase project, fictional data only
Deployment "<region>-1"       → Supabase project or self-hosted Supabase in an approved location
```

- A **deployment** is one complete backend (database, auth, storage, functions) in one hosting location, running the **same migrations and code**. Each organisation belongs to exactly one deployment, so its data never leaves that location.
- Release 1 runs **one** production-candidate deployment. The model is built in from the start (the `deployment` setting, the control-plane directory and the real-data gate) so adding a region later is an operations task, not a rewrite.
- Each deployment has a configuration value `REAL_DATA_APPROVED` (default `false`), plus a matching database setting. While it is false:
  - tenants can only have `environment = 'demo'`; a database constraint rejects `production`;
  - the web app shows a permanent demo banner;
  - production tenants can't be created.
- Turning it on is a documented, audited platform action that references the legal verification record. **No real student data is processed in a foreign hosting region until Oman's applicable requirements have been verified.**
- Client discovery: the user enters a school code or email. The control plane returns the deployment URL and publishable key, and the client then talks only to that deployment. Release 1 can hardcode the single deployment and add discovery later, without changing the data model.
- If in-country hosting is required, the deployment is **self-hosted Supabase** (open source) at an Omani provider, using the same migrations.

### 5.5 Subscriptions and entitlements

- Commercial model: **base school subscription + active-student tier + optional add-on packages + metered usage** (SMS, AI). See PRD §6.17.
- **Prices are data**, held in a versioned, currency-aware price book. There are no prices or plan names in code.
- The code checks **entitlements** only, through one function, `has_entitlement(tenant_id, key)` (SQL) or `entitlements.has(key)` (TypeScript). Examples: `module.fees`, `ai.assistant`, `automation.advanced`, `auth.phone_otp`, `limits.campuses`.
- Active students are counted by a daily `pg_cron` snapshot (`usage_snapshots`), which feeds tier calculation and usage reports. Over-tier usage produces a notice, never a lockout of school data.
- Billing in Release 1 is manual: generated usage statements and invoices. Payment-provider integration comes in Release 3.

### 5.6 Configuration over code (international readiness)

| Concern | Where it lives | Notes |
|---|---|---|
| Currency | `tenants.currency` + `core/money` | ISO 4217 minor-unit exponent table (OMR, BHD, KWD = 3; AED, SAR, USD = 2; JPY = 0). Amounts are integers in minor units. Arithmetic uses integers or a decimal library, **never floating point**. Allocation helpers split totals exactly (largest-remainder method). |
| Grading | `grading_scales` / `grading_scale_bands` | Percentage, letter, GPA, points, pass/fail, custom. Calculation is pure TypeScript in `core/grading` with decimal arithmetic, mirrored by SQL where the database must enforce it. |
| Calendar and week | `tenants.timezone`, `week_days`, `holidays` | Gregorian by default; Hijri display later |
| Language | `packages/i18n` catalogues | `en`, `ar` at launch; adding a locale is a catalogue plus a QA pass |
| Phone numbers | E.164 + `libphonenumber-js` | Default country per tenant |
| Tax | `tax_rates` per tenant | Never hardcoded |
| Authentication options | `tenant_settings.auth` | See §7 |
| Data residency | Deployments | See §5.4 |

## 6. Data access patterns

There are three paths, chosen by the kind of operation:

| Path | Used for | Security |
|---|---|---|
| **A. Direct table access** through `supabase-js` (PostgREST) | Simple reads and single-row creates or updates (lists, profiles, announcements) | RLS |
| **B. Postgres RPC functions** (`security invoker` by default) | Multi-step transactional business operations: `mark_attendance(section, date, records[])`, `promote_students(...)`, `issue_invoice(...)`, `publish_report_cards(...)` | RLS + explicit permission checks inside the function; atomic |
| **C. Edge Functions** (Deno, server-side secrets) | Third-party calls and privileged work: AI gateway, email and push, PDF generation, payment webhooks, CSV import processing, invitations | Verifies the user JWT; uses the secret key only when unavoidable and **re-checks permissions itself** |

**Why not a custom REST/GraphQL server (NestJS etc.) in front of the database?**
It would duplicate authorisation logic, add a service to run, and slow a solo developer down. The path B and C combination covers the same needs. If the product later needs a public API for integrations, it can be added as a versioned Edge Function or a separate service **on top of** the same RLS-protected database.

**Next.js server components and actions** may be used for *web-only presentation concerns* (SSR reads with the user's session, cookies, redirects). They must call the same `packages/api` services and must not contain business rules the mobile app would also need.

### 6.1 Example flow: teacher marks attendance (mobile)

```mermaid
sequenceDiagram
  participant T as Teacher (mobile)
  participant API as packages/api
  participant PG as Postgres (RPC)
  participant AUD as audit.audit_log
  participant OB as notification_outbox
  participant EF as Edge Function (notifier)

  T->>API: attendance.mark(sectionId, date, records)
  API->>API: Zod validate (packages/core schema)
  API->>PG: rpc('mark_attendance', …) with user JWT
  PG->>PG: check teaches_section(auth.uid(), section) OR has_permission('attendance.manage')
  PG->>PG: upsert session + records (single transaction)
  PG->>AUD: trigger writes audit row (if this is an edit)
  PG->>OB: enqueue absence notifications
  PG-->>API: ok + summary
  CRON->>EF: every minute: process outbox
  EF->>EF: send push or email to guardians (respecting preferences)
```

## 7. Authentication and session architecture

- **Supabase Auth** issues JWTs. Web uses `@supabase/ssr` with httpOnly cookies. Mobile uses secure storage (Expo SecureStore) for the refresh token.
- **Login methods** (configurable per school in `tenant_settings.auth`):
  - email + password and magic link (R1.0);
  - **phone + SMS OTP** (R1.2), mainly for guardians;
  - staff SSO with Google or Microsoft (R3).
- **Authentication options are a property of the user, but enabled by schools.** Supabase Auth is project-wide, so the login screen offers every method enabled by any school in the deployment. After login, a check confirms the method is allowed by at least one of the user's active memberships; otherwise the session is rejected and the user is asked to use another method.
- **Phone OTP and SMS cost control:**
  - SMS goes through Supabase Auth's **custom Send SMS hook** to an Edge Function. That function enforces per-tenant budgets, per-number and per-IP rate limits and an allowed list of country codes (default `+968`), records usage in `sms_usage` for billing, and then calls the configured provider (pluggable adapter: a global provider or a local Omani aggregator).
  - CAPTCHA protects OTP requests to block SMS-pumping fraud.
  - Phone OTP requires the `auth.phone_otp` entitlement, because SMS is a pass-through cost.
- **Student accounts** follow the per-grade access mode (`none`, `guardian_managed`, `independent`):
  - `guardian_managed`: the account is created by a linked guardian through an Edge Function. It uses a username and password with an internal, non-deliverable login identifier (no real student email). The account is marked `managed_by_guardian`; guardians can reset, suspend and view activity, and features are limited by tenant settings.
  - `independent`: a normal invitation flow, with guardians retaining visibility.
  - When a grade's mode changes, a scheduled job suspends accounts that are no longer eligible.
- **MFA (TOTP) is required** for `platform_admin`, `org_owner`, `tenant_owner`, `school_admin` and `accountant`. RLS can require `aal2` for sensitive tables via `auth.jwt()->>'aal'`.
- User onboarding is **by invitation only** (email or phone): an admin creates an invitation, an Edge Function sends a signed link or code, and accepting it creates the membership. There is no public signup into a tenant.

Details are in [SECURITY.md](./SECURITY.md).

## 8. Background work and integrations

| Concern | Mechanism |
|---|---|
| Scheduled jobs (daily summaries, fee reminders, lock windows) | `pg_cron` → calls an Edge Function or a SQL procedure |
| Reliable side effects (email, push, AI jobs) | **Transactional outbox** table written in the same transaction as the business change, processed by a worker Edge Function with retries. Supabase Queues (pgmq) is an option once volume grows. |
| PDF generation (report cards, receipts) | Edge Function or Node route renders HTML/React-PDF → stored in a private bucket → short-lived signed URL |
| CSV import | Upload to a private bucket → Edge Function validates, returns a preview diff → admin confirms → RPC inserts in one transaction |
| Realtime | Supabase Realtime for in-app notifications and live attendance dashboards (RLS applies to Postgres Changes) |

## 9. AI architecture

```mermaid
flowchart LR
  U[User client] -->|JWT| GW[Edge Function: ai-gateway]
  GW --> Q{Quota and feature<br/>flag check}
  Q -->|ok| CTX[Context builder<br/>runs queries AS THE USER via RLS]
  CTX --> RED[PII minimisation /<br/>pseudonymisation]
  RED --> LLM[(LLM provider<br/>zero data retention)]
  LLM --> POST[Output filters<br/>safety + schema validation]
  POST --> LOG[ai_jobs / ai_usage<br/>metadata only]
  POST --> U
```

Key decisions:
- **No direct client-to-LLM calls.** All AI goes through one gateway that handles keys, quotas, redaction, logging and switching providers.
- **The AI never has more access than the user.** Context is fetched with the user's JWT, so RLS applies. The gateway does **not** use the secret key to gather context.
- **Tools, not raw SQL.** Reporting questions are answered by calling a fixed set of parameterised, permission-checked query functions (for example `attendance_summary(scope, range)`), never by running model-generated SQL.
- **Human in the loop** for anything sent to parents or written into records (comments, letters).
- **Student-facing assistant** has a stricter system prompt, topic guardrails, content filtering and teacher or admin visibility settings.
- Store **metadata** (tokens, cost, model, latency, status) by default. Storing prompts and responses is a per-tenant opt-in with retention limits.

## 10. Frontend architecture

### 10.1 Web (Next.js)
- Route groups: `(marketing)` later, `(auth)`, `(app)/[tenantSlug]/…` for tenant-scoped app routes, `(platform)` for platform admin.
- **Server Components** for initial dashboard reads (fast first paint), **client components + TanStack Query** for interactive grids and mutations.
- **Middleware** refreshes the Supabase session and redirects unauthenticated users. Permission checks in the UI are *cosmetic* (hiding buttons); RLS is the real enforcement.
- Security headers: strict Content Security Policy, HSTS, frame-ancestors none.

### 10.2 Mobile (Expo)
- **One app** with role-based navigation (teacher, parent, student), not three separate apps. That means fewer store listings and less release overhead. Trade-off: a larger bundle and more complex navigation. Revisit if the role experiences diverge a lot.
- Expo Router, TanStack Query with persisted cache, SecureStore for tokens, Expo Notifications for push.
- Offline attendance (P2): queue mutations locally, sync through the idempotent `mark_attendance` RPC (client-generated UUIDs make retries safe).

### 10.3 Desktop (Tauri, later)
- **Option A (recommended first):** a Tauri shell that loads the hosted web app, with native extras such as printing, file system export and tray notifications. Little extra code.
- **Option B:** a bundled static or SPA build of selected modules for offline-capable desktop use. Next.js SSR features don't carry over, so this would need a client-only build target.
- Decide when a real customer requirement exists (for example kiosk attendance or offline front office).

### 10.4 Design system
- `design-tokens` is the single source for colour (semantic: `bg.surface`, `fg.muted`, `status.absent` …), spacing (4/8 px scale), radii, shadows, typography and motion.
- Light and dark themes from tokens; tenant brand accent injected as a CSS variable or theme value.
- Component layers: **primitives** (Button, Input, Dialog) → **patterns** (DataTable, FormSection, EmptyState, StatCard, PageHeader) → **screens**.
- Accessibility enforced with eslint-plugin-jsx-a11y, Radix primitives and axe checks in Playwright.
- **RTL at launch (Arabic):**
  - Web: `<html dir lang>` set from the user's language; Tailwind logical utilities only (`ms-*`, `me-*`, `ps-*`, `start-*`); a lint rule bans physical `ml-*`/`mr-*`/`left-*`; Radix primitives receive the `dir` prop.
  - Mobile: `I18nManager.forceRTL` needs an app reload, so switching language triggers a controlled restart. Use `start`/`end` style properties.
  - Storybook (or equivalent) runs every component in both LTR and RTL, and Playwright visual snapshots cover key screens in both directions.
  - Bidirectional text: isolate user-entered names and mixed English/Arabic strings (`<bdi>`, `dir="auto"`) so phone numbers and IDs don't flip.
  - Numbers: Western digits by default, with Arabic-Indic digits as a user preference. Currency is formatted with `Intl.NumberFormat` (OMR has 3 decimals).
- **Fonts**: a Latin + Arabic pair, self-hosted with `next/font` and Expo fonts. No runtime calls to third-party font CDNs, for privacy reasons.

## 11. Shared code between web and mobile: what is realistic

| Shared | Not shared (initially) |
|---|---|
| `core` (rules, Zod schemas, permission map, grade calculations, date helpers) | UI components: web uses DOM/Radix, mobile uses RN primitives |
| `api` (typed service functions using supabase-js) | Navigation and routing |
| `db` types, `i18n` catalogues, `design-tokens` | Platform-specific storage and auth adapters |

Aiming for "write UI once" (react-native-web, Tamagui, Solito) is **deferred**. It adds a lot of build complexity for a solo developer, and the web admin UI (dense tables) and the mobile UI (quick tasks) are different products anyway.

## 12. Environments and delivery

| Environment | Backend | Web | Mobile | Data |
|---|---|---|---|---|
| Local | `supabase start` (Docker) | `next dev` | Expo Go / dev client | Synthetic seed |
| Staging | Separate Supabase project | Vercel preview/staging | EAS internal channel | Synthetic only |
| Production | Separate Supabase project (Pro plan, point-in-time recovery) | Vercel production | App stores + EAS Update | Real (after DPA) |

**Hosting region (Oman):** local and staging deployments hold fictional data only and have `REAL_DATA_APPROVED=false`. The production deployment's location is chosen only after Oman's applicable legal and regulatory requirements have been verified. The options are the nearest acceptable managed Supabase region, or self-hosted Supabase in Oman (see §5.4).

**CI/CD runs on GitHub Actions**, with branch protection on `main`, Dependabot, and GitHub secret scanning with push protection.

**CI pipeline (per pull request):**
1. Install with cache → lint → typecheck → Vitest.
2. `supabase start` → apply all migrations from scratch → `supabase test db` (pgTAP, including RLS isolation) → check generated types are up to date (fails on drift).
3. Build web; Playwright smoke tests against local Supabase.
4. Migration safety check: block destructive statements unless they are explicitly labelled.

**Release:** migrations are applied to staging automatically on merge to `main` and to production by a manual approval step. Migrations are written to be **backwards compatible** (expand → migrate → contract) so old mobile versions keep working.

## 13. Observability

- Sentry in web, mobile and Edge Functions with **personal data scrubbing** (no names, emails or student identifiers in events).
- A request ID is generated on the client and passed through to Edge Functions and audit rows for tracing.
- Product analytics, if used, records role and event names only, never student identifiers.
- Supabase advisors (security and performance linters) are run regularly, and before each release.

## 14. Key trade-offs

| Decision | Benefit | Cost / risk | Mitigation |
|---|---|---|---|
| Supabase as the backend | Very high velocity: auth, database, storage, realtime in one | Vendor coupling; Edge Function limits; RLS learning curve | Open-source stack, standard Postgres, migrations in the repo, so self-hosting or moving to plain Postgres is possible |
| RLS as the main enforcement | Defence in depth; one rule set for every client | Complex policies, performance pitfalls, harder debugging | Helper functions, indexes, pgTAP tests, `explain` on hot paths |
| Logic in SQL functions | Atomic, shared across clients | SQL is harder to unit test and refactor than TS | Keep functions small; pgTAP; pure calculations in `core` where possible |
| Shared schema multi-tenancy | Cheap, simple operations | A policy bug could expose data across tenants | Composite FKs, isolation test suite, CI guard on RLS |
| Organisation above isolated school tenants | Per-school configuration and isolation; group billing and reporting | Cross-school student moves and sibling links need explicit flows | Aggregate-only org reporting functions; audited transfers |
| Deployments ("cells") for data residency | Data stays in one location per organisation; same code everywhere | More environments to operate as regions are added; a small control plane is needed | One deployment in Release 1; automation for migrations across deployments before adding a second |
| Entitlements instead of plan checks | Pricing changes without code changes | An extra lookup on gated features | Cached per request; one helper |
| Phone OTP through a custom SMS hook | Provider choice, budgets and fraud control | More code than the built-in provider integration | Small adapter interface; built-in provider as fallback |
| Guardian-managed student logins with internal identifiers | No email needed for young children | Non-standard account recovery | Recovery only through the guardian; documented in an ADR |
| Arabic + RTL at launch | Fits the Omani market from day one | About 15–20% extra UI, QA and content effort; PDF shaping complexity | Logical CSS from the first component; RTL in Storybook and Playwright; HTML-to-PDF |
| Web-first MVP | Fastest route to a pilot; admin work happens on desktop | Teachers and parents prefer mobile | Responsive web from day one; mobile is the next phase |
| One mobile app for all roles | One release pipeline | Navigation complexity | Role-based route groups |
| No custom API server | Less to build and operate | Public integration API comes later | Add versioned Edge Function API when needed |

## 15. Architecture Decision Records

Significant decisions are recorded in `docs/adr/` (one file per decision: context, decision, consequences). Initial ADRs to write when scaffolding:

1. ADR-0001 Monorepo with pnpm and Turborepo
2. ADR-0002 Supabase as the backend platform
3. ADR-0003 Shared-schema multi-tenancy with RLS, composite foreign keys, and organisation → tenant → branch hierarchy
4. ADR-0004 Business logic placement (RPC, Edge Functions, not server actions)
5. ADR-0005 AI gateway and least-privilege AI
6. ADR-0006 Web-first MVP, single role-based mobile app
7. ADR-0007 Bilingual English/Arabic with RTL from day one
8. ADR-0008 Data residency through deployments and the real-data gate
9. ADR-0009 Hybrid subscription model with entitlements and a versioned price book
10. ADR-0010 Configurable authentication methods and SMS cost control
11. ADR-0011 Student access modes and guardian-managed accounts
12. ADR-0012 Organisation statistics and audited access grants
13. ADR-0013 Money and grading arithmetic (integer minor units, decimal grading)

## 16. Architecture by release

| Component | Release 1 (web core) | Release 2 (mobile, desktop, AI) | Release 3 (enterprise) |
|---|---|---|---|
| Web app (Next.js) | ✅ Full | Continued | Continued |
| Mobile (Expo) | Shared packages kept compatible; no app | ✅ Teacher, parent, student apps | Offline expansion |
| Desktop (Tauri) | — | ✅ Shell around web app + native print/notifications | Kiosk / offline modes |
| AI gateway | Entitlement keys and data model only | ✅ Assistant, drafting, AI reporting tools | Advanced automation |
| Deployments | One deployment + real-data gate | — | Additional regions, dedicated deployments |
| Billing | Manual statements from entitlements and usage | — | Payment-provider integration |
| Integrations | Email; SMS (R1.2) | Push | Payments, accounting, ministry/exam boards, LMS, public API and webhooks, SSO |
| Analytics | Dashboards on live data | AI summaries | Data warehouse, scheduled reports |

The repository structure in §4 already reserves `apps/mobile` and `apps/desktop`. They are created when Release 2 starts, so Release 1 doesn't carry unused build tooling.
