# Product Requirements Document — Universal School Automation Platform

| Field | Value |
|---|---|
| Status | v0.2 — architecture approved in principle (2026-12-02) |
| Owner | CTO / Principal Architect |
| Working name | **Iskills School OS** (placeholder) |
| Last updated | 2026-12-02 |
| Related | [ARCHITECTURE.md](./ARCHITECTURE.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) · [SECURITY.md](./SECURITY.md) · [ROADMAP.md](./ROADMAP.md) |

---

## 1. Summary

A premium, multi-tenant SaaS platform that runs the day-to-day operations of schools: setting up academic structure, managing students and staff, attendance, timetables, homework, exams, report cards, fees, communication and library. AI features help with academic support and administrative work. The product works on the web, on Android and iOS, and later on desktop, all backed by one shared backend.

The first market is the **Sultanate of Oman**. The product launches **bilingual (English + Arabic, full right-to-left support)** and uses **OMR** as the default currency, with exact three-decimal amounts. Nothing country-specific is hardcoded: currency, grading, calendar, week days, authentication options and data residency are all configuration, so the platform can expand internationally. The first commercial target is a **school or school group** with one or more campuses. The architecture is multi-tenant from day one, so onboarding the second, tenth or hundredth school is a configuration task, not a re-architecture.

## 2. Problem statement

Small and mid-sized schools typically run on a patchwork of spreadsheets, WhatsApp groups, paper registers and dated desktop software. This causes:

- **Fragmented data**: the same student details are kept in five places and none of them agree.
- **Slow and error-prone admin work**: attendance roll-ups, report cards and fee reminders are done by hand.
- **Poor parent experience**: no single place to see attendance, homework, results and fees.
- **No insight**: leadership can't easily answer questions like "which sections have falling attendance?"
- **Privacy risk**: student data is spread across personal phones and unprotected files.

## 3. Goals and non-goals

### 3.1 Product goals
1. **One source of truth** for each school's academic and administrative data.
2. **Fewer clerical hours**: attendance in under 60 seconds per class, report cards in minutes instead of days.
3. **Strong parent engagement** through a clean portal and mobile app.
4. **Commercial-grade trust**: strict tenant isolation, audit trails and privacy by design.
5. **Polished, premium UX** that sells itself in a demo.

### 3.2 Business goals
- Reach **Release 1**: a secure web application ready for controlled demonstration and pilot evaluation.
- Keep infrastructure costs predictable and low until revenue arrives (managed services, usage-based AI, metered SMS).
- Support the hybrid subscription model (§6.17) **without hardcoded prices** and without schema changes when pricing changes.

### 3.3 Non-goals (for the first 12 months)
- Learning management system features (course content, video lessons, quizzes). Integrate with existing tools instead.
- Payroll and HR beyond basic staff records.
- Transport, hostel, cafeteria and inventory modules.
- Fully automatic timetable generation (manual builder with conflict detection comes first).
- Self-serve public signup for schools. Onboarding is assisted by the platform team.
- Offline-first for every module. Only mobile attendance gets offline support, and later.

## 4. Personas

| Persona | Description | Primary needs | Main device |
|---|---|---|---|
| **Platform Admin** | Our internal operations team | Onboard tenants, manage plans, support customers safely | Desktop web |
| **School Owner / Principal** | Leader of a school or school group | Dashboards, approvals, cross-branch insight | Desktop + mobile |
| **School Admin / Registrar** | Office staff | Admissions, records, setup, communication | Desktop web |
| **Branch Admin** | Runs one campus | Same as school admin, limited to one branch | Desktop web |
| **Accountant** | Finance office | Fee structures, invoices, payments, dues reports | Desktop web |
| **Teacher** | Classroom staff | Attendance, homework, marks entry, class communication | Mobile first |
| **Librarian** | Library staff | Catalogue, issue and return, overdue items | Desktop web |
| **Parent / Guardian** | Linked to one or more students | Attendance, homework, results, fees, announcements | Mobile first |
| **Student** | Age-appropriate access | Timetable, homework, results, AI study help | Mobile + web |

## 5. Roles (RBAC baseline)

The hierarchy is **Organisation → Tenant (school) → Branch (campus)**. An organisation is the customer and billing account, for example a school group. Each school inside it is a separate, isolated tenant. A single-school customer is simply an organisation with one tenant.

Roles are **assigned per tenant**, and optionally narrowed to one branch. Organisation roles sit above tenants. One person can hold different roles at different schools, for example a teacher at School A who is also a parent at School B.

| Role | Scope | Summary of capabilities |
|---|---|---|
| `platform_admin` | Global (outside tenants) | Tenant lifecycle and plans. **No default access to tenant data.** Support access is audited and time-limited ("break-glass"). |
| `org_owner` | Organisation | Billing, create schools in the organisation, appoint tenant owners, **consolidated statistics only** by default. Individual student records require an explicit, time-limited, audited access grant approved at school level (§6.18). |
| `org_admin` | Organisation | Cross-school aggregated reporting and organisation-wide announcements |
| `tenant_owner` | Tenant | Everything in the tenant, including role management |
| `school_admin` | Tenant or branch | Academic setup, people management, communication |
| `accountant` | Tenant or branch | Fees and finance; read-only access to student basics |
| `teacher` | Assigned sections and subjects | Attendance, homework, marks for assigned classes only |
| `librarian` | Tenant or branch | Library module only, plus student and staff lookup |
| `parent` | Linked students only | Read-only for their children, plus acknowledging items and paying fees |
| `student` | Self only | Read-only for their own data, plus AI study assistant. **Eligibility is configured per school and grade** (§6.6.1). |

Full permission matrix: [SECURITY.md §4](./SECURITY.md#4-authorization-rbac--rls).

## 6. Functional requirements by module

Priority key: **P0** = Release 1.0 (pilot core) · **P1** = Release 1.x (completes the web application) · **P2** = Release 2 · **P3** = Release 3. Release contents are in §10.

### 6.1 Platform administration — P0 (minimal)
- Create organisations, then schools (tenants) inside them.
- Create, suspend and archive tenants. Assign subscription and entitlements (§6.17).
- Assign each organisation to a **data residency deployment** (§6.19). Only deployments approved for real data can host production tenants.
- Invite the first `tenant_owner`.
- Feature flags per tenant.
- Platform-level audit log viewer.
- Break-glass support access: has to be requested, is time-boxed, is audited, and the tenant can see it. **P1**
- Subscription management UI, usage reports, manual SaaS invoicing. **P1**
- Online SaaS billing through a payment provider. **P3**

### 6.2 School and branch management — P0
- Tenant profile: name **in English and Arabic**, logo, brand colour, address, timezone (default `Asia/Muscat`), default language, currency (default OMR), academic calendar pattern, **school week** (default Sunday–Thursday).
- Organisation dashboard: aggregated KPIs across the organisation's schools (enrolment, attendance rate, fee collection). **P1**
- Branches (campuses) with their own address, contact and principal.
- Academic years and terms. Exactly one "current" academic year per tenant.
- Holiday calendar per branch. **P1**
- Custom branding on the parent portal and report cards. **P1**

### 6.3 Classes, sections and subjects — P0
- Grade levels (for example "Grade 5"), ordered per tenant.
- Sections per grade, branch and academic year (for example "5-A"), with a class teacher and capacity.
- Subject catalogue per tenant. Subjects are mapped to grade levels (the curriculum).
- Teaching assignments: teacher × section × subject × academic year.

### 6.4 Student management — P0
- Admission: create a student with a unique admission number per tenant.
- Profile: name in English **and Arabic** (both optional, at least one required), preferred name, date of birth, gender (optional, configurable), photo, contact details, address.
- **Sensitive fields** (medical notes, allergies, national ID, special educational needs) are stored separately with tighter access. **P0 for structure, P1 for UI.**
- Guardians: multiple per student with relationship, primary contact, pickup authorisation and notification preferences.
- Enrolment per academic year: section and roll number. Promotion and transfer keep the history.
- Status lifecycle: `applicant → active → (transferred | graduated | withdrawn)`, with archive instead of delete.
- CSV bulk import with validation preview. **P0** (essential for onboarding)
- Documents (birth certificate and similar) in private storage. **P1**
- Admissions and enquiry pipeline. **P2**

### 6.5 Teacher and staff management — P0
- Staff records: employee number, designation, department, contact details, joining date.
- Link to a user account by invitation.
- Teaching assignments (see 6.3).
- Staff attendance and leave. **P2**

### 6.6 Parent and student portals — P0 (web, responsive) / P2 (mobile app)
- Parent dashboard: one card per child showing today's attendance, upcoming homework, latest announcements and fees due.
- Switching between children; multiple children across branches.
- Student dashboard: timetable, homework, results.
- Acknowledging announcements. **P1**
- Notification preferences. **P1**

#### 6.6.1 Student account eligibility — P0 (configuration) / P1 (guardian-managed accounts)
Each school sets a **student access mode per grade level** (with a school-wide default):

| Mode | Meaning | Typical use |
|---|---|---|
| `none` | Students have no login. Guardians see everything through their own account. | Kindergarten, lower primary |
| `guardian_managed` | The student has a restricted login that a **linked guardian creates and controls**. The guardian can reset credentials, suspend access and see account activity. Restricted features (for example no messaging; AI only if allowed). No student email address needed. | Upper primary |
| `independent` | The student has their own credentials, invited by the school. Guardians keep visibility. | Secondary |

Per-mode feature switches (AI assistant, homework submission, messaging) are school settings, not code. Changing a grade's mode never deletes data. Accounts that are no longer eligible are suspended, not removed.

#### 6.6.2 Parent authentication options — P0 (email/password) / P1 (phone OTP)
- Supported methods: **email + password** (and magic link), and **phone number + SMS one-time code (OTP)**.
- Each school chooses which methods are offered to its guardians: email only, phone only, or both. A user who belongs to several schools can use any method enabled by at least one of them.
- Phone numbers are stored in international E.164 format; Oman (+968) is the default country, with other countries configurable.
- **SMS costs money for every message.** The platform meters SMS per tenant, enforces monthly SMS budgets and rate limits, and treats SMS as a billable usage item or add-on (§6.17). It includes protection against SMS-pumping fraud (CAPTCHA, per-number and per-IP limits, allowed country codes).
- The SMS provider is pluggable: a global provider through Supabase Auth, or a local Omani provider through Supabase's custom SMS hook.

### 6.7 Attendance — P0
- Daily (homeroom) attendance per section. Period-wise attendance is a tenant setting (**P1**).
- Statuses: present, absent, late, excused, plus optional remark.
- Teachers mark only their assigned sections. Admins can mark or correct any section, and every correction is audited.
- "Mark all present, then change exceptions" flow, targeting under 60 seconds for 40 students.
- Edits after a configurable lock window need admin rights and are audited.
- Reports: per student, per section and per date range, with attendance percentage.
- Parent notification on absence (in-app + email). **P1**
- Offline marking on mobile. **P2**

### 6.8 Timetable — P1
- Bell schedule (periods) per branch.
- Weekly timetable grid per section; teacher and room views are derived.
- Hard conflict detection: a teacher or room can't be double-booked. This is enforced in the database.
- Substitutions. **P2**
- Automatic generation with a constraint solver. **P3**

### 6.9 Homework — P0 (basic) / P1 (submissions)
- Teacher creates homework for a section and subject with title, rich-text instructions, due date and attachments.
- Students and parents see it in a list or calendar.
- Online submissions and teacher feedback. **P1**
- Plagiarism and AI checks. **P3**

### 6.10 Examinations and grading — P1
- **No single country's grading system is hardcoded.** Grading is entirely tenant configuration.
- Supported scale types: **percentage**, **letter grades** (bands mapped from percentage ranges), **GPA** (bands with grade points, configurable maximum such as 4.0 or 5.0), **points**, **pass/fail**, and **custom / descriptive** scales (for example "Exceeds / Meets / Approaching").
- Each scale has configurable rounding (precision and method), pass thresholds, and an optional GPA calculation method (simple or credit-weighted).
- Scales are assigned per grade level, and optionally overridden per subject.
- Scales are **versioned**: once a scale has been used in a published report card it is locked, and edits create a new version so historic results never change.
- Optional starter templates (for example common letter or GPA scales) are shipped as **importable data**, never as code paths.
- Assessments can be weighted components (for example coursework 40%, final exam 60%).
- Exams per term: subjects, maximum marks and dates per grade level.
- Marks entry grid for teachers (only for their subjects), with draft, submitted and locked states.
- Automatic grade calculation from the scale, using exact decimal arithmetic (no floating point).
- Moderation: admins unlock or adjust, and every change is audited.

### 6.11 Report cards — P1
- Report card templates per tenant (layout, grading scale, comments, attendance summary).
- Generate PDFs in bulk per section and term.
- Workflow: draft, review, published. Parents see only **published** report cards.
- AI-drafted teacher comments, always edited and approved by a human. **P2**

### 6.12 Fees and finance — P1 (core, R1.2) / P3 (online payment gateways)
- All amounts are exact in the tenant currency. **OMR uses three decimal places** (1 OMR = 1,000 baisa) and is stored as integer baisa. Rounding rules for percentage discounts and instalment splits are explicit and configurable, and splits always add up exactly to the total.
- Tax rates are configurable per tenant (not hardcoded); fees can be marked exempt.
- Fee heads (tuition, transport and so on) and fee structures per grade, branch and year.
- Instalment schedules and due dates.
- Invoice generation. Issued invoices are **immutable**; corrections are made with credit notes or adjustments.
- Manual payment recording (cash, bank transfer, cheque) with receipts.
- Discounts and scholarships.
- Dues and collection reports.
- Late fees and automated email reminders. **P1**
- Online payment gateway and reconciliation. **P3**

### 6.13 Announcements and notifications — P0 (in-app + email) / P2 (push)
- Announcements targeted at a tenant, branch, grade, section or role, or a combination.
- Scheduling and optional attachments.
- Channels: in-app inbox (P0), email (P0), mobile push (P2), SMS notifications (P2, metered like OTP), WhatsApp (P3, region-dependent).
- System notifications (absence alerts, homework due, fee reminders) go through one notification service with user preferences.

### 6.14 Library management — P1 (R1.3)
- Catalogue (ISBN lookup optional), individual copies with barcodes.
- Issuing, returning and renewing; loan limits per role; overdue tracking and fines (linked to fees).
- Reservations. **P3**

### 6.15 AI academic assistant — P2
- Study help for students, limited to curriculum topics and **age-appropriate guardrails**.
- Teacher help: lesson plan drafts, question generation, rubric drafts.
- The assistant acts **with the requesting user's permissions only**. It can never read data the user can't read.
- Per-tenant quotas, usage metering, and the option to switch it off per tenant or role.

### 6.16 AI reporting and administrative automation — P2/P3
- Natural-language questions over the tenant's own data ("Which Grade 7 sections had attendance below 85% last month?"), using curated, permission-checked query tools rather than free-form SQL.
- Automated weekly summaries for principals.
- Drafting announcements and parent letters (a human always approves).
- Risk flags (attendance decline, grade drop) as **advisory** signals only, never automatic decisions.

### 6.17 Subscriptions and entitlements (platform commercial model) — P0 (data model + manual assignment) / P1 (usage reports, manual invoicing) / P3 (online billing)
A **hybrid subscription** model. **No prices are hardcoded**: all prices live in a versioned, currency-aware price book managed by platform admins.

| Component | Charged per | Notes |
|---|---|---|
| **Base school subscription** | School (tenant) per billing period | Includes core modules and a set number of campuses |
| **Active-student tier** | Tier band of active students per school (for example 1–200, 201–500 …) | "Active" means an active enrolment in the current academic year. It's measured by a daily snapshot, and the billing period uses the peak or average (configurable). |
| **Add-on packages** | School or organisation | For example AI assistant, advanced automation, additional SMS bundles, extra storage. Each package unlocks **entitlements**. |
| **Usage items** | Unit consumed | SMS messages, AI tokens beyond the included quota |

- The organisation is the billing account; subscriptions attach to each school.
- Features are enabled by **entitlements** (`ai.assistant`, `automation.advanced`, `auth.phone_otp` …) checked in one place. Code checks entitlements, never plan names or prices.
- Plans, tiers and prices can change without code changes. Existing subscriptions keep their price version until renewed.
- Grace periods and soft limits: exceeding a tier raises a notice, not a lockout.

### 6.18 Organisation-level access — P0 (statistics only) / P1 (access grants)
- By default organisation roles see **consolidated statistics only**: enrolment counts, attendance rates, fee collection totals and similar figures per school and campus.
- Statistics suppress small groups (for example any figure based on fewer than 5 students is hidden) so individuals can't be identified.
- **Individual student record access** requires an explicit **access grant**:
  - requested with a reason;
  - approved by the school's `tenant_owner` (or a delegated school admin);
  - scoped to a school, optionally a campus, and specific permissions (for example read-only);
  - time-limited, revocable, and visible in the school's audit log;
  - every individual student record viewed under the grant is audited.

### 6.19 Data residency — P0 (configuration + safeguards)
- Every organisation is assigned to a **deployment** (a hosting region with its own database). Release 1 runs one deployment; more can be added without application changes.
- Each deployment carries a **"real data approved"** flag. It stays **off** until Oman's applicable legal and regulatory requirements for that hosting location have been verified and documented.
- In a deployment that isn't approved for real data:
  - only fictional data is used;
  - tenants are marked as demo tenants and cannot be switched to production status;
  - every page shows a visible "Demo environment: do not enter real student information" banner.
- **No real student information is processed in a foreign hosting region until verification is complete.**

## 7. Non-functional requirements

| Area | Requirement |
|---|---|
| **Multi-tenancy** | Every tenant-owned row carries `tenant_id`. Isolation is enforced by Postgres RLS and verified by automated tests for every table. |
| **Security** | MFA for admin roles; least privilege; secret keys never in client apps; audit logging for sensitive actions. See SECURITY.md. |
| **Privacy** | Data minimisation; separate storage for sensitive fields; retention policies; tenant data export and deletion; no student data in analytics or logs; real data never used in development. |
| **Performance** | Web dashboard ≤ 2.5 s LCP on 4G; common reads p95 ≤ 300 ms at the API; attendance save ≤ 1 s. |
| **Scale (design target)** | 100 tenants · 50k students · 5k concurrent users without re-architecture. |
| **Availability** | 99.5% for MVP (managed-service SLA); 99.9% target after launch. |
| **Accessibility** | WCAG 2.2 AA: keyboard navigation, screen reader labels, contrast, reduced motion. |
| **Extensibility for international expansion** | Country-specific behaviour is data: currency (ISO 4217 with correct decimals), timezone, week days, calendar, grading, tax, phone country codes, address formats, authentication options, data residency deployment. New languages are added as message catalogues. |
| **Internationalisation** | **English and Arabic at launch**, with full RTL layouts on web, mobile and PDFs (report cards, receipts). Each user picks a language; the tenant sets the default. Bilingual names for people and entities. Locale-aware numbers and dates; Gregorian calendar by default (Hijri display is P2). OMR amounts use 3 decimal places. |
| **Responsiveness** | Usable from 360 px width up to large desktop. |
| **Observability** | Error tracking, structured logs with request IDs, no personal data in logs. |
| **Quality** | Typecheck, lint, unit and RLS tests in CI; end-to-end tests on critical flows; migrations reviewed. |
| **Backups** | Daily backups for MVP; point-in-time recovery before the first paying customer. |

## 8. Design direction

- **Tone**: calm, trustworthy, premium. Think Linear or Stripe Dashboard, applied to education.
- **Typography**: a matched Latin + Arabic pairing, for example **Inter + IBM Plex Sans Arabic** or **Noto Sans + Noto Sans Arabic**. Use a strict type scale tuned for both scripts (Arabic needs a slightly larger size and line height) and tabular numbers for data.
- **Bidirectional design**: every screen is designed and reviewed in both LTR and RTL. Icons that imply direction (arrows, chevrons) are mirrored; charts and numbers are not.
- **Layout**: a sidebar app shell, an 8 px spacing grid, generous whitespace, and dense but readable data tables.
- **Components**: one design system (tokens → primitives → patterns) shared conceptually between web and mobile.
- **Colour**: neutral base, a single brand accent (overridable per tenant), and semantic colours for status (present, absent, late) that never rely on colour alone.
- **Modes**: light and dark from day one, through tokens.
- **States**: every screen designs for empty, loading (skeletons), error and permission-denied states.

## 9. Success metrics (pilot)

| Metric | Target |
|---|---|
| Teachers marking attendance daily in the app | ≥ 90% of sections by week 4 |
| Median time to mark a class of 40 | ≤ 60 s |
| Parents activated (logged in at least once) | ≥ 60% in the first month |
| Support tickets for data errors | Trending down week over week |
| Cross-tenant data incidents | **Zero** (hard requirement) |

## 10. Releases

All platforms stay in the long-term architecture. Delivery is split into three releases, and **a secure, working Release 1 comes first**.

### Release 1: Core school web application (controlled demonstration and pilot evaluation)
Responsive, bilingual (English/Arabic) web application. Delivered in increments:

- **R1.0, pilot core (P0)**
  1. Platform admin creates an organisation and its school, assigns a deployment and subscription, and invites owners.
  2. School setup: campuses, academic year, terms, grades, sections, subjects, teaching assignments.
  3. Student, guardian and staff records, including CSV import and invitations.
  4. Daily attendance with reports.
  5. Basic homework posting.
  6. Announcements (in-app + email).
  7. Read-only parent and student web portals; student access modes per grade; email/password login.
  8. Organisation consolidated statistics.
  9. Audit log, RLS isolation tests, security baseline, demo-environment safeguards.
- **R1.1, academics (P1):** timetable, configurable grading, exams and marks, bilingual report cards, guardian-managed student accounts.
- **R1.2, finance and access (P1):** fees and finance in OMR (3 decimals), phone OTP login with SMS metering, organisation access grants, subscription usage reports.
- **R1.3, completion (P1):** library, notification preferences, break-glass support access, hardening for a paid pilot.

R1.0 is the **controlled demonstration** milestone. R1.0–R1.2 together form the **pilot evaluation** product.

### Release 2: Native mobile, desktop and expanded AI
- Expo mobile app (teacher, parent, student; push notifications; offline attendance).
- Tauri desktop application.
- AI academic assistant, AI drafting (report comments, announcements), AI reporting with permission-checked tools, automation packages.

### Release 3: Enterprise, integrations and analytics
- Staff SSO (Google, Microsoft), custom roles, white-labelling.
- Integrations: payment gateways, accounting systems, ministry or exam-board reporting, LMS (Google Classroom, Microsoft Teams), public API and webhooks.
- Advanced analytics and a data warehouse, scheduled reports, automatic timetable generation.
- Additional data residency deployments and dedicated (single-customer) deployments.

See [ROADMAP.md](./ROADMAP.md) for sequencing and effort.

## 11. Assumptions

- First market is Oman; Oman's Personal Data Protection Law (Royal Decree 6/2022) and its executive regulations apply. Legal review is still required.
- Development capacity is about **2 hours per day** (roughly 10–14 productive hours a week) from a single developer, with AI coding assistance.
- Managed services (Supabase, Vercel, Expo EAS) are acceptable for hosting.
- The pilot school accepts a web-first MVP, with mobile following.
- Only **fictional (synthetic) data** is used until a signed agreement and privacy review are in place with a pilot school, **and** the hosting deployment is approved for real data (§6.19).

## 12. Decisions and open questions

### 12.1 Decided (2026-12-02)

| Topic | Decision |
|---|---|
| First market | **Oman** (Oman PDPL; timezone `Asia/Muscat`; currency OMR; Sunday–Thursday school week) |
| Languages | **English + Arabic at launch**, full RTL |
| Tenant model | **Organisation → Tenant (school) → Branch.** Each school is an isolated tenant; organisations group schools for billing and aggregated reporting. |
| Code hosting | **GitHub** (GitHub Actions for CI) |
| Data residency | **Configurable per organisation** through deployments. Fictional data in development. No real student data in a foreign region until Oman's requirements are verified (§6.19). |
| Grading | **Configurable** percentage, letter, GPA, points, pass/fail and custom scales; no country system hardcoded (§6.10) |
| Parent login | **Email/password and phone OTP**, configurable per school; SMS metered and budgeted (§6.6.2) |
| Pricing | **Hybrid subscription**: base school subscription + active-student tiers + optional AI/automation packages; no hardcoded prices (§6.17) |
| Student login | **Configurable per school and grade**: none, guardian-managed or independent (§6.6.1) |
| Organisation owner access | **Consolidated statistics by default**; individual records only through explicit, audited grants (§6.18) |
| Delivery | **Three releases**: web core → mobile, desktop and AI → enterprise (§10) |

### 12.2 Still open (not blocking Release 1 development)

1. Legal verification of hosting location under Oman's requirements (blocks real data, not development).
2. Choice of SMS provider and Omani sender ID registration (blocks phone OTP in R1.2).
3. Actual price points and tier bands (business decision; stored as data).
4. The pilot school's specific grading scales (entered as configuration in R1.1).
