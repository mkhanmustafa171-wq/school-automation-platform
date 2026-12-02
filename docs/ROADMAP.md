# Roadmap — Universal School Automation Platform

| Field | Value |
|---|---|
| Status | v0.2 — approved in principle (2026-12-02) |
| Capacity assumption | ~2 h/day → **about 12 productive hours per week** (allowing for missed days, context switching and learning) |
| Related | [PRD.md](./PRD.md) · [ARCHITECTURE.md](./ARCHITECTURE.md) · [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) |

---

## 1. Planning principles

1. **A secure, working Release 1 first.** All platforms stay in the architecture, but nothing from Release 2 or 3 is built before Release 1.0 is demonstrable.
2. **Vertical slices.** Each milestone ends with something demonstrable end to end (database → API → UI → tests).
3. **Security foundations before features.** Tenancy, RBAC, RLS tests, audit logging and the real-data gate come before any module.
4. **Configuration over code.** Currency, grading, authentication methods, student access, pricing and data residency are data from the first migration.
5. **Bilingual from the first screen.** English and Arabic (RTL) are built together, never retrofitted.
6. **Two-hour sessions.** Tasks fit one or two sessions, and each ends in a committed, green state.
7. **Estimates are ranges** that include tests and polish. Expect to use a 20–30% buffer.

## 2. Release overview

```mermaid
gantt
  title Indicative timeline (~12 h/week)
  dateFormat  YYYY-MM-DD
  axisFormat  %b %y
  section Release 1 (web)
  Phase 0 Planning                   :done, p0, 2026-12-02, 7d
  R1.0 Pilot core (Phases 1-4)       :      r10, after p0, 161d
  R1.1 Academics                     :      r11, after r10, 70d
  R1.2 Finance, phone OTP, grants    :      r12, after r11, 56d
  R1.3 Completion and hardening      :      r13, after r12, 35d
  section Release 2
  Mobile, desktop, AI                :      r2, after r13, 133d
  section Release 3
  Enterprise, integrations, analytics:      r3, after r2, 180d
```

| Release / increment | Scope | Effort (h) | Calendar at ~12 h/wk | Cumulative |
|---|---|---|---|---|
| Phase 0 | Planning and documentation | 8–12 | 1 wk | 1 wk |
| **R1.0 Pilot core** | Foundation, auth, organisations/tenancy, RBAC, i18n/RTL, real-data gate, entitlement model, academic setup, people, attendance, homework, announcements, portals, org statistics | 220–280 | ~23 wks | **~24 wks → controlled demonstration** |
| R1.1 Academics | Timetable, configurable grading, exams/marks, bilingual report cards, guardian-managed student accounts | 100–125 | ~10 wks | ~34 wks |
| R1.2 Finance and access | Fees in OMR (3 decimals), phone OTP + SMS metering, organisation access grants, subscription usage reports | 75–95 | ~8 wks | ~42 wks → **pilot evaluation** |
| R1.3 Completion | Library, notification preferences, break-glass support, hardening for a paid pilot | 45–60 | ~5 wks | ~47 wks |
| **Release 2** | Expo mobile apps, Tauri desktop, AI assistant, AI drafting/reporting, automation packages | 180–240 | ~19 wks | ~66 wks |
| **Release 3** | SSO, custom roles, white-label, integrations (payments, accounting, ministry/exam boards, LMS, public API), analytics warehouse, auto-timetable, more deployments | 220+ | ongoing | — |

**Realistic expectations at this capacity:**
- **Controlled demonstration (R1.0):** about 6 months.
- **Pilot evaluation (R1.2):** about 10 months.
- **Release 2:** in the second year.

Taking anything out of R1.1–R1.3, or raising weekly hours, shortens this directly.

## 3. Release 1.0: pilot core

### Phase 1: Foundation (65–80 h)

#### Phase 1.1: Repository and development environment (10–14 h) ← **current**

| # | Task | Est. | Output |
|---|---|---|---|
| 1.1.1 | Verify the local toolchain (Node, pnpm, git) and install what's missing (GitHub CLI, WSL 2, Docker Desktop, Supabase CLI) | 1–2 h | All tools report versions; `docker run hello-world` works |
| 1.1.2 | Initialise the local git repository, set git defaults (`main`, line endings) | 0.5 h | First commit with docs |
| 1.1.3 | Create the **private** GitHub repository and push | 0.5 h | Remote `origin` |
| 1.1.4 | Monorepo foundation: pnpm workspace, Turborepo, shared TypeScript/ESLint/Prettier config, `.editorconfig`, `.gitattributes`, `.nvmrc`, `.env.example` | 3–4 h | `pnpm install`, `pnpm lint`, `pnpm typecheck` pass |
| 1.1.5 | `supabase init`, local stack start and stop, documented in DEVELOPMENT_SETUP | 1–2 h | Supabase Studio opens locally |
| 1.1.6 | GitHub Actions CI: lint, typecheck, test, build, database job, secret scan | 2–3 h | Green CI on the first pull request |
| 1.1.7 | GitHub settings: branch protection on `main`, Dependabot, secret scanning + push protection, pull request template | 1 h | Protected `main` |

**Exit:** a fresh clone can be set up by following [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md); CI is green; no application modules exist yet.

#### Phase 1.2 onwards: platform foundation (55–66 h)

| # | Task | Est. |
|---|---|---|
| 1.2 | Migrations: `organizations`, `organization_memberships`, `tenants`, `tenant_settings`, `branches`, `profiles`, `memberships`, `role_permissions`, `invitations`, `platform_admins`, `private.deployment_settings` (real-data gate) + helper functions + RLS | 10–12 h |
| 1.3 | Commercial model tables: `products`, `price_book_versions`, `prices`, entitlements, `subscriptions`, `usage_snapshots`, `usage_events`; `has_entitlement()` (no prices in code) | 5–6 h |
| 1.4 | Audit schema, generic trigger, partitions, `get_audit_log` RPC | 4–5 h |
| 1.5 | **pgTAP isolation harness**: two organisations, sibling schools, all roles, demo-only gate | 6–7 h |
| 1.6 | `packages/core` (money with ISO 4217 exponents and OMR = 3, allocation, decimal helpers), `packages/db` (generated types), `packages/api` skeleton | 5–6 h |
| 1.7 | i18n + RTL foundation: `packages/i18n` (`en`, `ar`), next-intl, `dir` handling, logical-properties lint rule, Latin + Arabic fonts | 5–7 h |
| 1.8 | Design tokens + `ui-web` primitives, light/dark, LTR/RTL stories | 8–10 h |
| 1.9 | Next.js app shell: auth pages, session middleware, tenant switcher, sidebar, permission-aware navigation, demo banner | 6–8 h |
| 1.10 | Invitation flow (email), MFA enrolment for admin roles, auth-method policy check | 5–7 h |
| 1.11 | Platform admin: create organisation and school, assign subscription, invite owners | 3–4 h |

**Exit:** two organisations exist, one with two sibling schools. Each user sees only their own school, with no access between siblings. Production tenants can't be created while the gate is closed. The app shell works in English and Arabic. CI is green with isolation tests.

### Phase 2: Academic setup and people (55–70 h)
- Academic years, terms, grade levels, sections, subjects, curriculum mapping, teaching assignments.
- **Student access policies** per school and grade (configuration only; independent accounts by invitation).
- Students (basic + sensitive split), guardians, links, enrolments; staff records and invitations.
- CSV import for students and guardians with a validation preview.
- Synthetic data generator (English + Arabic fake names, fixed random seed).
- Reusable DataTable, FormSection and detail-page patterns.

**Exit:** a school admin sets up an academic year end to end and imports 500 synthetic students in under 2 minutes.

### Phase 3: Attendance, homework, announcements (55–70 h)
- `mark_attendance` RPC (idempotent, audited edits, lock window), fast marking grid, admin corrections, reports.
- Homework with private attachments.
- Announcements with audience targeting; in-app notifications (Realtime); email through the outbox worker.

**Exit:** a teacher marks a class of 40 in ≤ 60 s; a parent receives an announcement in-app and by email.

### Phase 4: Portals, organisation statistics, hardening (40–55 h)
- Parent portal (child switcher, attendance, homework, announcements) and student portal (independent mode).
- **Organisation dashboard**: consolidated statistics only, with small-group suppression.
- Accessibility pass, responsive QA, **Arabic QA** with a native-speaker review.
- Playwright end-to-end tests for critical flows in both languages.
- Performance check with the large synthetic profile; Sentry with personal data scrubbing; security headers; Supabase advisors clean.
- Staging deployment on Vercel and Supabase (fictional data, gate closed).

**Exit = R1.0, controlled demonstration:** demo-ready on staging with fictional data.

## 4. Release 1.1–1.3

| Increment | Contents | Key acceptance criteria |
|---|---|---|
| **R1.1 Academics** | Bell schedule + timetable with database conflict checks; **configurable grading** (percentage, letter, GPA, points, pass/fail, custom; versioned; templates as data); weighted assessments; exams and marks entry; bilingual report card PDFs; **guardian-managed student accounts** | Two different invented grading systems work side by side in two fixture schools; a published report card is unchanged after the scale is edited |
| **R1.2 Finance and access** | Fee heads, structures, instalments, discounts, invoices, credit notes, manual payments, receipts, dues reports; configurable tax; **phone OTP** through the custom SMS hook with budgets, rate limits and metering; **organisation access grants**; subscription usage statements | OMR invoice totals are exact to the baisa, splits always add up, an SMS budget cap stops sending, and every record viewed under a grant is audited |
| **R1.3 Completion** | Library; notification preferences; break-glass support access; backup restore drill; penetration-test checklist (OWASP ASVS L2) | Ready for a paid pilot once the real-data gate is legally cleared |

**Real data:** onboarding a pilot school with real information needs all three of:
1. a signed DPA;
2. a completed security checklist;
3. the real-data gate opened on a deployment whose location has been verified under Oman's requirements.

Until then, pilot evaluation uses fictional data or a demonstration environment.

## 5. Release 2 and Release 3

**Release 2: native mobile, desktop and expanded AI**
- Expo app (one app, role-based navigation for teachers, parents and students), push notifications, offline attendance, RTL.
- Tauri desktop shell around the web app, with native printing and notifications.
- AI gateway, teacher assistant, student study assistant with guardrails, AI drafting (report comments, announcements), AI reporting through permission-checked tools, automation packages behind entitlements.

**Release 3: enterprise, integrations and analytics**
- Staff SSO, custom roles, white-labelling, public API and webhooks.
- Payment gateways, accounting export, ministry or exam-board reporting, LMS integration.
- Analytics warehouse, scheduled reports, automatic timetable generation.
- Additional data residency deployments, dedicated single-customer deployments, control-plane discovery.

## 6. Development dependencies

| Dependency | Needed by | Cost (indicative) | Notes |
|---|---|---|---|
| GitHub account + **GitHub CLI** | Phase 1.1 | Free (private repos) | Branch protection, secret scanning, Dependabot |
| **WSL 2 + Docker Desktop** | Phase 1.1 | Free for personal and small-business use (check Docker's licence terms if the company grows) | Required for local Supabase; needs hardware virtualisation |
| **Supabase CLI** | Phase 1.1 | Free | Installed as a dev dependency or with Scoop |
| Supabase staging project | Phase 4 | Free tier | Fictional data only |
| Supabase production deployment | Before real data | Pro plan + point-in-time recovery, **or** self-hosted in Oman | Location decided after legal verification |
| Vercel | Phase 4 | Free → Pro for commercial use | |
| Email provider + domain | Phase 3 | Low | SPF, DKIM, DMARC |
| Sentry | Phase 4 | Free tier | Personal data scrubbing |
| Arabic translation and native-speaker review | Ongoing | Ongoing | UI, emails, legal texts |
| **SMS provider** with Oman delivery | R1.2 | **Per message**: a recurring cost passed through as usage or bundles | Sender ID registration may be required; budget caps from day one |
| Omani legal counsel | Before real data | One-off | **Blocks the real-data gate** |
| Apple Developer / Google Play / Expo EAS | Release 2 | $99/yr, $25 once, usage-based | |
| AI provider (zero retention) | Release 2 | Usage-based | Region and data-transfer review |
| Payment gateway | Release 3 | Per transaction | |

## 7. Technical risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | RLS policy bug causes cross-tenant leak | Medium | Critical | Composite FKs, pgTAP isolation tests per table, CI RLS guard |
| R2 | RLS performance degrades on large tables | Medium | High | Denormalised scope columns, indexes, `(select auth.uid())`, large synthetic dataset |
| R3 | **Solo bandwidth / scope creep** (Release 1 is about 10 months) | High | High | Strict increments; R1.0 is the first real milestone; cut scope rather than quality |
| R4 | React version mismatch between Expo and Next.js | Medium | Medium | Shared packages are React-free; mobile created only in Release 2 |
| R5 | Business logic duplicated across clients | Medium | Medium | RPC + `packages/api` + `packages/core` |
| R6 | Supabase limits / lock-in | Low-Med | Medium | Standard Postgres; self-hostable; migrations in repo |
| R7 | Children's privacy compliance gaps | Medium | Critical | Fictional data only; real-data gate; legal review |
| R8 | Hosting location not acceptable under Oman's rules | Medium | High | Configurable deployments; self-hosted fallback; no real data until verified |
| R9 | Arabic/RTL defects | High | Medium | Lint rule, LTR/RTL stories and snapshots, native-speaker QA |
| R10 | Organisation users over-reach into student data | Low | Critical | Statistics only by default; audited, school-approved grants; tests |
| R11 | **SMS cost overrun or SMS-pumping fraud** | Medium | High | CAPTCHA, rate limits, country allow-list, budgets with hard caps, alerts, entitlement gate |
| R12 | Money rounding errors (OMR 3 decimals) | Medium | High | Integer baisa, ISO 4217 exponent table, largest-remainder allocation, property-based tests |
| R13 | Grading complexity across curricula | High | Medium | Generic scale model, versioning, templates as data, decimal arithmetic |
| R14 | Pricing model churn requiring code changes | Medium | Medium | Entitlements + versioned price book; code never checks plan names |
| R15 | Guardian-managed accounts: recovery and custody disputes | Medium | Medium | Recovery only through authorised guardian; school override; audit |
| R16 | Docker/WSL 2 issues on Windows slow local development | Medium | Medium | Documented setup; fallback to a free remote Supabase dev project with fictional data |
| R17 | TypeScript 7 / tooling ecosystem churn | Low | Low | Pin TypeScript 6.0.x until `typescript-eslint` supports 7 |
| R18 | Migrations breaking older mobile clients (Release 2) | Medium | Medium | Expand → migrate → contract; minimum app version |
| R19 | Secret key leakage | Low | Critical | Secret scanning + push protection, separate keys per environment, rotation runbook |
| R20 | Bilingual PDF rendering (report cards, receipts) | Medium | Medium | HTML-to-PDF with embedded fonts; spike early in R1.1 |

## 8. Definition of done (every task)

- [ ] Migration includes RLS, policies, indexes, triggers, comments.
- [ ] pgTAP tests: allowed role, denied role, cross-tenant attempt (including sibling schools).
- [ ] Types regenerated; no type drift.
- [ ] Zod validation for inputs; database constraints for invariants.
- [ ] No hardcoded prices, grading systems, currencies or country rules.
- [ ] Money in integer minor units; grading with decimal arithmetic.
- [ ] UI handles loading, empty, error and permission-denied states; keyboard accessible; responsive.
- [ ] Strings in both `en` and `ar`; screen checked in RTL.
- [ ] No personal data in logs; fictional data only.
- [ ] Unit and end-to-end tests updated; CI green.
- [ ] Audit trigger on sensitive tables.
- [ ] Docs or ADR updated when a decision changed.

## 9. Working rhythm (2 h/day)

| Day | Focus |
|---|---|
| Mon–Thu | One vertical-slice task per session (database → API → UI → test) |
| Fri | Tests, refactoring, accessibility and RTL polish, dependency updates |
| Weekend (optional) | Review, plan next week, update the roadmap |

Each session ends with a commit and a short note on where to resume.
