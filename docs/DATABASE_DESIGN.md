# Database Design — Universal School Automation Platform

| Field | Value |
|---|---|
| Status | v0.2 — approved in principle (2026-12-02) |
| Engine | PostgreSQL (Supabase-managed) |
| Related | [ARCHITECTURE.md](./ARCHITECTURE.md) · [SECURITY.md](./SECURITY.md) |

---

## 1. Conventions

| Topic | Convention |
|---|---|
| Naming | `snake_case`, plural table names (`students`), singular column names; foreign keys named `<entity>_id` |
| Primary keys | `id uuid primary key default gen_random_uuid()`. Switch to UUIDv7 when the platform's Postgres supports it natively, for better index locality. Clients may generate UUIDs for idempotent offline writes. |
| Tenant columns | `tenant_id uuid not null` on every tenant-owned table; `branch_id uuid` where data belongs to a campus |
| Timestamps | `created_at timestamptz not null default now()`, `updated_at timestamptz not null default now()` (trigger-maintained); store **UTC**, render in the tenant timezone |
| Actors | `created_by uuid references auth.users` on business records where it matters |
| Deletion | **Archive, don't delete** for people and academic records (`archived_at timestamptz`). Hard delete only for erasure requests and retention jobs, which are audited. |
| Money | `bigint` minor units plus `currency char(3)`. **Minor-unit exponent comes from ISO 4217, not an assumed 100**: OMR has **3** decimals (1 OMR = 1000 baisa). Conversion and formatting live in one `core/money` helper. **Never** `float`. Example: OMR 12.500 is stored as `12500`; it displays as "12.500 OMR" in English and "١٢٫٥٠٠ ر.ع." in Arabic (or with Latin digits, depending on the user's preference). Tests cover 0-, 2- and 3-decimal currencies. |
| Bilingual text | People and entity names have `*_en` and `*_ar` columns (for example `first_name_en`, `first_name_ar`), with a CHECK that at least one is present. Free-text content (announcements, homework) is stored in the language it was written in, with a `lang` column. |
| Enumerations | Postgres `enum` for stable sets (attendance status); lookup tables for tenant-configurable sets (fee heads, grading bands) |
| Dates | `date` for calendar facts (attendance date, date of birth); `timestamptz` for instants |
| Text search | `pg_trgm` GIN indexes for name search on students, guardians and staff |
| JSON | `jsonb` only for genuinely flexible data (settings, report card templates), never for core relational facts |

### Schemas

| Schema | Exposed through the API? | Contents |
|---|---|---|
| `public` | Yes (RLS on **every** table) | Application tables |
| `private` | No | Security-definer helper functions, internal tables (outbox, job state) |
| `audit` | No (read through a restricted RPC/view) | Append-only audit log |
| `auth`, `storage` | Supabase-managed | Users, files (storage RLS policies are ours) |

## 2. Entity overview

```mermaid
erDiagram
  ORGANIZATIONS ||--o{ TENANTS : owns
  ORGANIZATIONS ||--o{ ORGANIZATION_MEMBERSHIPS : grants
  TENANTS ||--o{ BRANCHES : has
  TENANTS ||--o{ MEMBERSHIPS : grants
  USERS ||--o{ MEMBERSHIPS : holds
  TENANTS ||--o{ ACADEMIC_YEARS : defines
  ACADEMIC_YEARS ||--o{ TERMS : contains
  TENANTS ||--o{ GRADE_LEVELS : defines
  GRADE_LEVELS ||--o{ SECTIONS : "split into"
  BRANCHES ||--o{ SECTIONS : hosts
  ACADEMIC_YEARS ||--o{ SECTIONS : "valid for"
  TENANTS ||--o{ SUBJECTS : offers
  STUDENTS ||--o{ ENROLLMENTS : has
  SECTIONS ||--o{ ENROLLMENTS : contains
  STUDENTS ||--o{ STUDENT_GUARDIANS : "linked to"
  GUARDIANS ||--o{ STUDENT_GUARDIANS : "linked to"
  STAFF ||--o{ TEACHING_ASSIGNMENTS : teaches
  SECTIONS ||--o{ TEACHING_ASSIGNMENTS : "taught in"
  SUBJECTS ||--o{ TEACHING_ASSIGNMENTS : "for"
  SECTIONS ||--o{ ATTENDANCE_SESSIONS : records
  ATTENDANCE_SESSIONS ||--o{ ATTENDANCE_RECORDS : contains
  STUDENTS ||--o{ ATTENDANCE_RECORDS : "marked in"
  SECTIONS ||--o{ HOMEWORK : receives
  EXAMS ||--o{ EXAM_SUBJECTS : includes
  EXAM_SUBJECTS ||--o{ MARKS : records
  STUDENTS ||--o{ MARKS : earns
  STUDENTS ||--o{ INVOICES : billed
  INVOICES ||--o{ PAYMENTS : settled_by
```

## 3. Tenant integrity: composite foreign keys

RLS controls **who can see** rows. Composite foreign keys make sure rows **can't point across tenants**, even if a buggy function writes them.

```sql
-- Every tenant table exposes (tenant_id, id) as a unique key …
create table public.sections (
  id           uuid primary key default gen_random_uuid(),
  tenant_id    uuid not null references public.tenants(id),
  branch_id    uuid not null,
  grade_level_id uuid not null,
  academic_year_id uuid not null,
  name         text not null,
  unique (tenant_id, id),
  foreign key (tenant_id, branch_id)        references public.branches(tenant_id, id),
  foreign key (tenant_id, grade_level_id)   references public.grade_levels(tenant_id, id),
  foreign key (tenant_id, academic_year_id) references public.academic_years(tenant_id, id)
);

-- … so a child row can only reference a parent in the SAME tenant.
create table public.enrollments (
  id         uuid primary key default gen_random_uuid(),
  tenant_id  uuid not null,
  student_id uuid not null,
  section_id uuid not null,
  foreign key (tenant_id, student_id) references public.students(tenant_id, id),
  foreign key (tenant_id, section_id) references public.sections(tenant_id, id)
);
```

Trade-off: slightly wider indexes and more verbose DDL, in exchange for a database-guaranteed isolation invariant. **Worth it.**

## 4. Table catalogue

Columns are abbreviated; every tenant table also has `id`, `tenant_id`, `created_at` and `updated_at` unless noted. **Bold** tables are in the MVP.

### 4.1 Platform and tenancy

| Table | Key columns | Notes |
|---|---|---|
| **`organizations`** | `slug` (unique), `name_en`, `name_ar`, `status`, `billing_email`, `country_code` (default `OM`), `deployment_code` | Customer and billing account. **Not** an isolation key on school-data tables. `deployment_code` must equal the current deployment's code (see §4.1.2). |
| **`organization_memberships`** | `organization_id`, `user_id`, `role` (`org_owner`/`org_admin`), `status` | Grants aggregate reporting and school management only |
| **`tenants`** | `organization_id` (not null), `slug` (unique), `name_en`, `name_ar`, `status` (`active`/`suspended`/`archived`), `timezone` (default `Asia/Muscat`), `default_language` (`ar`/`en`), `currency` (default `OMR`), `week_days smallint[]` (default Sun–Thu), `environment` (`demo`/`production`, default `demo`) | Root of isolation. No `tenant_id` column (it *is* the tenant). A trigger rejects `environment = 'production'` unless the deployment is approved for real data. |
| **`tenant_settings`** | `tenant_id` (PK), `branding jsonb`, `attendance_settings jsonb`, `auth jsonb` (enabled methods, allowed phone country codes, monthly SMS budget), `org_stats_min_group_size` (default 5) | Validated by Zod and a CHECK on known keys |
| `tax_rates` | `name_en`, `name_ar`, `rate_bps` (basis points), `applies_to`, `valid_from`, `valid_to` | P1; never hardcoded |
| **`platform_admins`** | `user_id` (PK), `granted_by`, `mfa_required` | Separate from tenant memberships |
| `support_access_grants` | `tenant_id`, `platform_user_id`, `reason`, `expires_at`, `approved_by` | Break-glass; every use audited |
| **`org_access_grants`** | `organization_id`, `tenant_id`, `branch_id` (nullable), `grantee_user_id`, `permissions text[]` (read-only set), `reason`, `status` (`requested`/`approved`/`rejected`/`revoked`/`expired`), `requested_at`, `approved_by`, `approved_at`, `expires_at` | Lets an organisation user see individual records in one school. Approval only by that school's owner or delegate. CHECK: `expires_at` at most 30 days after approval. **Audited.** |

#### 4.1.1 Subscriptions, entitlements and usage

No prices are stored in code. In Release 1 these tables live in the single deployment, restricted to platform admins (`org_owner` can read their own subscriptions). They move to the control plane when there are several deployments.

| Table | Key columns | Notes |
|---|---|---|
| **`products`** | `code`, `kind` (`base`/`student_tier`/`addon`/`usage`), `name_en`, `name_ar`, `active` | For example `base.school`, `tier.students`, `addon.ai`, `addon.automation`, `usage.sms` |
| **`price_book_versions`** | `version`, `currency`, `effective_from`, `published_at` | Prices are immutable once published; changes create a new version |
| **`prices`** | `price_book_version_id`, `product_id`, `billing_period` (`month`/`term`/`year`), `amount_minor bigint`, `tier_min_students`, `tier_max_students`, `unit` | Tier rows hold the student bands; usage rows hold a unit price |
| **`entitlement_definitions`** | `key` (e.g. `module.fees`, `ai.assistant`, `auth.phone_otp`, `limits.campuses`), `value_type` (`boolean`/`integer`) | |
| **`product_entitlements`** | `product_id`, `entitlement_key`, `value` | What each product unlocks |
| **`subscriptions`** | `organization_id`, `tenant_id`, `price_book_version_id`, `status` (`trial`/`active`/`past_due`/`cancelled`), `current_period_start`, `current_period_end`, `student_count_basis` (`peak`/`average`) | One per school; the organisation is the billing account |
| **`subscription_items`** | `subscription_id`, `product_id`, `quantity` | Base, tier and add-ons |
| **`tenant_entitlements`** | `tenant_id`, `entitlement_key`, `value`, `source` (`subscription`/`override`), `expires_at` | Resolved view used by `private.has_entitlement()`; overrides are audited |
| **`usage_snapshots`** | `tenant_id`, `snapshot_date`, `active_students`, `active_campuses` | Daily `pg_cron` job; feeds tier calculation |
| **`usage_events`** | `tenant_id`, `kind` (`sms`/`ai_tokens`/`storage`), `quantity`, `unit_cost_minor`, `provider`, `occurred_at`, `ref` | SMS OTP and notifications are recorded here; budgets are enforced from it |

#### 4.1.2 Deployment settings

| Table | Key columns | Notes |
|---|---|---|
| **`private.deployment_settings`** | `code` (single row), `region_label`, `real_data_approved boolean default false`, `approved_at`, `approved_by`, `legal_reference` | One row per deployment database. Changing `real_data_approved` is a platform-admin RPC that requires a legal reference and writes an audit event. |

### 4.2 Identity and access

| Table | Key columns | Notes |
|---|---|---|
| **`profiles`** | `user_id` (PK → auth.users), `display_name`, `avatar_path`, `language` (`ar`/`en`), `digit_style` (`latin`/`arabic_indic`) | Global per person; minimal personal data |
| **`memberships`** | `tenant_id`, `user_id`, `role` (enum), `branch_id` (null = all branches), `status`, `invited_by` | Unique `(tenant_id, user_id, role, branch_id)`. Index `(user_id, tenant_id) where status='active'`. |
| **`invitations`** | `tenant_id`, `email` or `phone_e164` (CHECK: exactly one), `role`, `branch_id`, `token_hash`, `expires_at`, `accepted_at`, `linked_entity` (staff, guardian or student id) | Store only the token **hash** |
| **`role_permissions`** | `role`, `permission` (text, e.g. `attendance.manage`) | Global, seeded by migration; the source of truth for `has_permission()` |

Custom tenant-defined roles are **P2**: they'd add `tenant_roles` and `tenant_role_permissions` without changing helper signatures.

### 4.3 Organisation and academic structure

| Table | Key columns | Notes |
|---|---|---|
| **`branches`** | `name`, `code`, `address jsonb`, `phone`, `timezone` (override) | |
| **`academic_years`** | `name` ("2026–27"), `starts_on`, `ends_on`, `is_current` | Partial unique index: one current year per tenant |
| **`terms`** | `academic_year_id`, `name`, `starts_on`, `ends_on`, `sequence` | Exclusion constraint: no overlapping terms within a year |
| **`grade_levels`** | `name_en`, `name_ar`, `sequence` | Tenant-wide ("Grade 1" … "Grade 12") |
| **`student_access_policies`** | `grade_level_id` (null = school default), `mode` (`none`/`guardian_managed`/`independent`), `features jsonb` (AI, submissions, messaging) | Unique per `(tenant_id, grade_level_id)`. **Audited.** |
| **`sections`** | `branch_id`, `grade_level_id`, `academic_year_id`, `name`, `class_teacher_staff_id`, `capacity`, `room_id` | Unique `(tenant_id, branch_id, academic_year_id, grade_level_id, name)` |
| **`subjects`** | `name`, `code`, `is_elective` | |
| **`grade_level_subjects`** | `grade_level_id`, `subject_id`, `academic_year_id` | Curriculum mapping |
| `rooms` | `branch_id`, `name`, `capacity` | P1 (timetable) |
| `holidays` | `branch_id` (nullable = all), `date`, `name` | P1 |

### 4.4 People

| Table | Key columns | Notes |
|---|---|---|
| **`students`** | `admission_no` (unique per tenant), `first_name`, `last_name`, `preferred_name`, `date_of_birth`, `gender` (nullable), `photo_path`, `status`, `user_id` (nullable: student login), `archived_at` | **Basic** information only |
| **`student_sensitive`** | `student_id` (PK), `medical_notes`, `allergies`, `national_id`, `sen_notes`, `custom jsonb` | **Restricted** RLS (admins, and class teacher for allergies only via a view). Requires MFA level `aal2` for staff reads. Column encryption for `national_id` is under evaluation. |
| **`student_accounts`** | `student_id`, `user_id`, `mode` (`guardian_managed`/`independent`), `managed_by_guardian_id` (required when guardian-managed), `status` (`active`/`suspended`), `suspended_reason` | One per student. Guardian-managed accounts use an internal, non-deliverable login identifier. **Audited.** |
| **`guardians`** | `first_name`, `last_name`, `email`, `phone_e164`, `user_id` (nullable), `preferred_channel` | A guardian may be linked to several students |
| **`student_guardians`** | `student_id`, `guardian_id`, `relationship`, `is_primary`, `can_pickup`, `receives_notifications` | Drives what parents can see |
| **`staff`** | `employee_no`, `first_name`, `last_name`, `email`, `phone`, `designation`, `department`, `branch_id` (home), `user_id`, `status` | |
| **`enrollments`** | `student_id`, `section_id`, `academic_year_id`, `roll_no`, `status` (`active`/`transferred`/`withdrawn`/`promoted`), `enrolled_on`, `left_on` | Partial unique: one active enrolment per student per year. **History is preserved across years.** |
| **`teaching_assignments`** | `staff_id`, `section_id`, `subject_id` (nullable = homeroom), `academic_year_id` | Drives teacher RLS scope |

### 4.5 Attendance (MVP)

| Table | Key columns | Notes |
|---|---|---|
| **`attendance_sessions`** | `branch_id`, `section_id`, `date`, `period_id` (nullable = daily), `taken_by`, `taken_at`, `locked_at` | Unique `(tenant_id, section_id, date, coalesce(period_id, …))` |
| **`attendance_records`** | `session_id`, `branch_id`, `section_id` (both denormalised for RLS, see §5.2), `student_id`, `status` (`present`/`absent`/`late`/`excused`), `remark`, `updated_by` | Unique `(session_id, student_id)`. Index `(tenant_id, student_id, …)` for student history |

Write path: `rpc mark_attendance(p_section_id, p_date, p_records jsonb, p_client_request_id uuid)`. It is idempotent, transactional, checks permissions and writes to the outbox.

Reporting: a view `attendance_daily_summary` for the MVP; a **materialised** summary refreshed by `pg_cron` if needed at scale.

### 4.6 Timetable (P1)

| Table | Key columns | Notes |
|---|---|---|
| `periods` | `branch_id`, `name`, `starts_at time`, `ends_at time`, `sequence`, `is_break` | Bell schedule |
| `timetable_entries` | `academic_year_id`, `section_id`, `day_of_week`, `period_id`, `subject_id`, `staff_id`, `room_id`, `effective_from`, `effective_to` | **Unique constraints** prevent double-booking: `(tenant_id, academic_year_id, staff_id, day_of_week, period_id)` and the same for `room_id` and `section_id`. Effective-dated changes use exclusion constraints with `daterange`. |

### 4.7 Homework (MVP basic)

| Table | Key columns | Notes |
|---|---|---|
| **`homework`** | `section_id`, `subject_id`, `title`, `body` (sanitised rich text), `assigned_on`, `due_on`, `created_by`, `published_at` | |
| **`homework_attachments`** | `homework_id`, `file_id` | |
| `homework_submissions` | `homework_id`, `student_id`, `submitted_at`, `body`, `status`, `feedback`, `score` | P1 |

### 4.8 Exams, grading and report cards (P1)

| Table | Key columns | Notes |
|---|---|---|
| `grading_scales` | `name_en`, `name_ar`, `type` (`percentage`/`letter`/`gpa`/`points`/`pass_fail`/`custom`), `version`, `previous_version_id`, `status` (`draft`/`active`/`locked`), `rounding_precision`, `rounding_mode` (`half_up`/`half_even`/`floor`/`ceil`), `pass_threshold numeric`, `gpa_max numeric`, `gpa_method` (`simple`/`credit_weighted`) | **No country system hardcoded.** Starter templates are importable data. Locked once used in a published report card; edits create a new version. |
| `grading_scale_bands` | `scale_id`, `label_en`, `label_ar`, `min_value numeric`, `max_value numeric`, `grade_point numeric`, `is_passing`, `sort_order`, `description` | Exclusion constraint with `numrange`: no overlapping bands within a scale. Custom/descriptive scales use labels without points. |
| `grading_scale_assignments` | `academic_year_id`, `grade_level_id`, `subject_id` (nullable = all subjects), `scale_id` | Most specific assignment wins |
| `assessment_components` | `term_id`, `grade_level_id`, `subject_id`, `name`, `weight_bps` | Weights per subject must add up to 10,000 bps (checked when the exam is published) |
| `exams` | `term_id`, `name`, `component_id`, `status` | |
| `exam_subjects` | `exam_id`, `grade_level_id`, `subject_id`, `max_marks numeric(7,3)`, `pass_marks`, `exam_date`, `credits` | |
| `marks` | `exam_subject_id`, `student_id`, `score numeric(7,3)`, `is_absent`, `grade_label`, `status` (`draft`/`submitted`/`locked`), `entered_by` | Unique `(exam_subject_id, student_id)`. **Audited.** |
| `report_card_templates` | `name`, `layout jsonb`, `grading_scale_id` | |
| `report_cards` | `student_id`, `term_id`, `status` (`draft`/`reviewed`/`published`), `data jsonb` (snapshot), `pdf_file_id`, `published_at`, `published_by` | The **snapshot** keeps published cards stable even if marks change later |

### 4.9 Fees and finance (P1/P2)

| Table | Key columns | Notes |
|---|---|---|
| `fee_heads` | `name`, `code`, `is_refundable` | |
| `fee_structures` | `academic_year_id`, `branch_id`, `grade_level_id`, `name` | |
| `fee_structure_items` | `structure_id`, `fee_head_id`, `amount_minor`, `due_on`, `instalment_no` | |
| `discounts` | `student_id`, `fee_head_id`, `type` (`percent`/`fixed`), `value`, `reason`, `approved_by` | Audited |
| `invoices` | `invoice_no` (per-tenant sequence), `student_id`, `issued_on`, `due_on`, `currency`, `total_minor`, `status` (`draft`/`issued`/`partially_paid`/`paid`/`void`) | **Immutable after `issued`**, enforced by trigger |
| `invoice_lines` | `invoice_id`, `fee_head_id`, `description`, `amount_minor` | |
| `payments` | `invoice_id`, `amount_minor`, `method`, `reference`, `received_on`, `received_by`, `gateway_payload_id` | |
| `credit_notes` | `invoice_id`, `amount_minor`, `reason`, `approved_by` | Corrections without mutating history |
| `receipts` | `payment_id`, `receipt_no`, `pdf_file_id` | |

The ledger principle is append-only: balances are **derived** (view), never stored as a single mutable number.

### 4.10 Communication

| Table | Key columns | Notes |
|---|---|---|
| **`announcements`** | `title`, `body`, `author_id`, `publish_at`, `expires_at`, `requires_ack`, `status` | |
| **`announcement_audiences`** | `announcement_id`, `scope` (`tenant`/`branch`/`grade`/`section`/`role`), `scope_ref` | Visibility computed by `private.can_see_announcement()` |
| `announcement_acks` | `announcement_id`, `user_id`, `acked_at` | P1 |
| **`notifications`** | `user_id`, `type`, `title`, `body`, `link`, `read_at` | In-app inbox; Realtime enabled |
| `notification_preferences` | `user_id`, `type`, `channel`, `enabled` | P1 |
| `push_tokens` | `user_id`, `expo_token`, `platform`, `last_seen_at` | P1 |
| **`private.outbox`** | `tenant_id`, `kind`, `payload jsonb`, `status`, `attempts`, `next_attempt_at`, `last_error` | Not exposed; processed by a worker |

### 4.11 Library (P2)

| Table | Key columns |
|---|---|
| `library_books` | `isbn`, `title`, `authors text[]`, `publisher`, `subjects text[]` |
| `library_copies` | `book_id`, `branch_id`, `barcode` (unique per tenant), `status` |
| `library_loans` | `copy_id`, `borrower_type` (`student`/`staff`), `borrower_id`, `issued_on`, `due_on`, `returned_on`, `fine_minor` |

### 4.12 AI (P2)

| Table | Key columns | Notes |
|---|---|---|
| `ai_conversations` | `user_id`, `kind` (`study`/`teacher`/`admin`), `title` | Visible to the owner only (plus tenant policy for minors) |
| `ai_messages` | `conversation_id`, `role`, `content`, `tokens` | Stored only if the tenant opts in; retention job |
| `ai_jobs` | `kind`, `status`, `requested_by`, `input_ref jsonb`, `output jsonb`, `model`, `tokens_in`, `tokens_out`, `cost_micros`, `latency_ms` | |
| `ai_usage_monthly` | `tenant_id`, `month`, `tokens`, `cost_micros` | Quota enforcement |

### 4.13 Files

| Table | Key columns | Notes |
|---|---|---|
| **`files`** | `bucket`, `path` (`{tenant_id}/{domain}/{uuid}`), `mime_type`, `size_bytes`, `uploaded_by`, `classification` (`public`/`internal`/`confidential`) | Metadata row is the access anchor; storage RLS checks it |

### 4.14 Audit

```sql
create table audit.audit_log (
  id           bigint generated always as identity,
  occurred_at  timestamptz not null default now(),
  tenant_id    uuid,                 -- null for platform-level events
  actor_user_id uuid,
  actor_role   text,
  action       text not null,        -- 'insert' | 'update' | 'delete' | domain verbs e.g. 'marks.unlock'
  table_name   text,
  record_id    uuid,
  changed_fields text[],
  old_values   jsonb,                -- sensitive columns redacted
  new_values   jsonb,
  request_id   uuid,
  ip           inet,
  user_agent   text,
  primary key (id, occurred_at)
) partition by range (occurred_at);   -- monthly partitions created by pg_cron
```

- Written by a generic `audit.log_change()` trigger attached to sensitive tables, plus explicit `audit.log_event()` calls for domain events (logins to support access, exports, report publication).
- **No UPDATE or DELETE grants** for any application role. Only retention jobs drop whole old partitions.
- Tenant admins read their tenant's entries through `rpc get_audit_log(filters)`, which checks permissions.

**Audited tables (minimum):** `organization_memberships`, `org_access_grants`, `subscriptions`, `subscription_items`, `tenant_entitlements`, `student_access_policies`, `student_accounts`, `grading_scales`, `grading_scale_bands`, `memberships`, `invitations`, `students`, `student_sensitive`, `student_guardians`, `enrollments`, `attendance_records` (updates and deletes only), `marks`, `report_cards`, `invoices`, `payments`, `credit_notes`, `discounts`, `tenant_settings`, `support_access_grants`, `platform_admins`.

## 5. Row Level Security design

### 5.1 Helper functions (`private` schema)

```sql
-- Membership check (security definer so it can read memberships without RLS recursion)
create or replace function private.is_member(p_tenant uuid)
returns boolean language sql stable security definer set search_path = '' as $$
  select exists (
    select 1 from public.memberships m
    where m.user_id = (select auth.uid())
      and m.tenant_id = p_tenant
      and m.status = 'active'
  );
$$;

-- Permission check, optionally branch-aware
create or replace function private.has_permission(p_tenant uuid, p_branch uuid, p_perm text)
returns boolean language sql stable security definer set search_path = '' as $$
  select exists (
    select 1
    from public.memberships m
    join public.role_permissions rp on rp.role = m.role
    where m.user_id = (select auth.uid())
      and m.tenant_id = p_tenant
      and m.status = 'active'
      and (m.branch_id is null or p_branch is null or m.branch_id = p_branch)
      and rp.permission = p_perm
  );
$$;

-- Organisation access grants: approved, unexpired grants give read-only permissions in one school.
-- has_permission() also returns true when an active grant covers p_perm for this tenant/branch;
-- grants can only carry permissions from the read-only allow-list (e.g. students.read, attendance.read_all).
create or replace function private.has_active_org_grant(p_tenant uuid, p_branch uuid, p_perm text)
returns boolean language sql stable security definer set search_path = '' as $$
  select exists (
    select 1 from public.org_access_grants g
    where g.grantee_user_id = (select auth.uid())
      and g.tenant_id = p_tenant
      and g.status = 'approved'
      and g.expires_at > now()
      and (g.branch_id is null or p_branch is null or g.branch_id = p_branch)
      and p_perm = any(g.permissions)
  );
$$;

-- Entitlement check used by RPCs and Edge Functions (never by plan name or price)
create or replace function private.has_entitlement(p_tenant uuid, p_key text) returns boolean ...;

-- Organisation scope: used ONLY by aggregate reporting functions and org-level management,
-- never inside policies on student-level tables
create or replace function private.is_org_member(p_org uuid, p_roles text[] default null)
returns boolean language sql stable security definer set search_path = '' as $$
  select exists (
    select 1 from public.organization_memberships om
    where om.user_id = (select auth.uid())
      and om.organization_id = p_org
      and om.status = 'active'
      and (p_roles is null or om.role = any(p_roles))
  );
$$;

-- Relationship scopes
create or replace function private.teaches_section(p_section uuid) returns boolean ...;   -- via teaching_assignments + staff.user_id
create or replace function private.is_guardian_of(p_student uuid) returns boolean ...;   -- via student_guardians + guardians.user_id
create or replace function private.is_student_self(p_student uuid) returns boolean ...;  -- students.user_id = auth.uid()
```

All helpers: `security definer`, `set search_path = ''`, fully qualified names, `stable`, owned by a role without login, and `execute` revoked from `public`/`anon`.

### 5.2 Policy pattern (example: attendance records)

```sql
alter table public.attendance_records enable row level security;

create policy attendance_records_select on public.attendance_records
for select to authenticated using (
       private.has_permission(tenant_id, branch_id, 'attendance.read_all')
    or private.teaches_section(section_id)
    or private.is_guardian_of(student_id)
    or private.is_student_self(student_id)
);

-- Writes go through rpc mark_attendance(); direct writes are limited to staff with the permission
create policy attendance_records_write on public.attendance_records
for all to authenticated
using      (private.has_permission(tenant_id, branch_id, 'attendance.manage'))
with check (private.has_permission(tenant_id, branch_id, 'attendance.manage'));
```

(`branch_id` and `section_id` are denormalised onto `attendance_records` on purpose, so policies avoid joins. This is a deliberate trade-off for RLS performance.)

### 5.3 RLS performance rules
1. Wrap `auth.uid()` and helper calls in `(select …)` where possible so Postgres evaluates them once per statement (initPlan), not once per row.
2. Index every column used in policies (`tenant_id`, `branch_id`, `section_id`, `student_id`, `user_id`).
3. Denormalise `tenant_id`/`branch_id`/`section_id` onto high-volume child tables (attendance records, marks).
4. Clients **always** add an explicit `.eq('tenant_id', activeTenant)` filter as well. It helps the planner and limits scope; RLS is still the guarantee.
5. Check hot queries with `explain analyze` under a realistic synthetic dataset (for example 20 tenants, 30k students, one year of attendance).

### 5.4 Guardrails
- A CI script queries `pg_tables` and fails if any table in `public` has `rowsecurity = false`.
- A pgTAP test template is generated for every new table: tenant A user can't select, insert, update or delete tenant B rows; anonymous users get nothing.
- Views use `security_invoker = true` so the caller's RLS applies.

## 6. Key constraints and invariants (enforced in the database)

| Invariant | Mechanism |
|---|---|
| A row never references another tenant's row | Composite FKs `(tenant_id, x_id)` |
| Production tenants only exist in deployments approved for real data | Trigger on `tenants` checks `private.deployment_settings.real_data_approved` |
| Organisation statistics never expose small groups | Aggregate functions return `null` for any cell under `org_stats_min_group_size`; pgTAP test |
| Grading scales in use are immutable | Trigger rejects updates to `locked` scales and their bands |
| Instalment and discount splits add up exactly | Allocation done in integer minor units with a largest-remainder method; CHECK that line totals equal the invoice total |
| Organisation access grants are read-only and expire | CHECK on permission allow-list and maximum duration; expired grants ignored by `has_active_org_grant` |
| Organisation users can't read student rows through organisation membership alone | Student-level policies never call `is_org_member`; org reporting goes only through aggregate `security definer` functions; pgTAP test asserts this |
| One current academic year per tenant | Partial unique index |
| One active enrolment per student per year | Partial unique index |
| A teacher or room is never double-booked | Unique / exclusion constraints on timetable |
| Grading bands don't overlap | Exclusion constraint with `numrange` |
| Issued invoices are immutable | `BEFORE UPDATE` trigger rejecting changes when `status <> 'draft'`, except status transitions |
| Locked marks can't change without an unlock event | Trigger plus a permission check in the RPC |
| Attendance can't be recorded for future dates | CHECK constraint / RPC validation (tenant-timezone aware) |
| Admission number unique per tenant | `unique (tenant_id, admission_no)` |

## 7. Migrations

- Tool: **Supabase CLI** (`supabase migration new <name>`), plain SQL files, committed, **never edited after merge**.
- Naming: `YYYYMMDDHHMMSS_<verb>_<object>.sql` (e.g. `…_create_attendance.sql`).
- Each migration that adds a table must include: RLS enabled, policies, indexes, audit trigger (if sensitive), `updated_at` trigger and comments.
- Backwards-compatible **expand → migrate → contract** for anything that touches live data, because mobile clients lag behind.
- `supabase db diff` is used only as a helper; reviewed SQL is the source of truth.
- After each migration: regenerate types into `packages/db` (`supabase gen types typescript`); CI fails on drift.

## 8. Seed and test data

- **Synthetic only.** A generator in `tooling/seed-generator` uses a faker library with a **fixed random seed**, so data is reproducible.
- Fixture organisations and tenants: organisation "Northwind Education Group" with two schools, "Northwind Academy" (2 branches) and "Northwind International" (1 branch), plus a separate organisation "Riverside School" (1 school, 1 branch). Isolation tests cover **sibling tenants in the same organisation** as well as unrelated tenants.
- The local and staging deployments have `real_data_approved = false`, so all fixture tenants are `demo`.
- Fixture data includes a percentage scale, a letter scale, a 4.0 GPA scale and a custom descriptive scale, all invented for testing, plus OMR fee amounts with non-zero third decimals (for example 33.335 OMR) to catch rounding bugs.
- Synthetic names are generated in **English and Arabic** (fake names only, from a faker locale) to exercise RTL and bidirectional rendering.
- Named fixture users per role (`owner@northwind.test`, `teacher1@northwind.test` …) with **dev-only** passwords in local config. They are never created in staging or production.
- Volume profile for performance testing: `--profile=large` (about 30k students, 180 school days of attendance).

## 9. Data lifecycle and retention (initial proposal, needs legal review)

| Data | Default retention | Mechanism |
|---|---|---|
| Active student records | While enrolled + configurable years (e.g. 7) | Tenant setting, archive → purge job |
| Attendance, marks, report cards | Same as student records | Cascade with student purge |
| Audit log | 2 years online, then dropped by partition | Partition drop |
| AI message content | 30 days (if opt-in), metadata 1 year | Scheduled purge |
| Outbox / notifications | 90 days | Scheduled purge |
| Tenant offboarding | Export bundle provided → hard delete after grace period | Platform runbook + audited job |

## 10. Scale considerations

- Design target: about 50k students and about 9M attendance records a year (50k × 180), which is comfortable for one Postgres instance with proper indexes.
- When needed: partition `attendance_records` and `audit_log` by time; add read replicas for reporting; use materialised summaries for dashboards.
- Hot-path indexes are defined in each migration and documented next to the table.
