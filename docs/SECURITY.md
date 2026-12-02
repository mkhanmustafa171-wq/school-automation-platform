# Security & Privacy — Universal School Automation Platform

| Field | Value |
|---|---|
| Status | v0.2 — approved in principle (2026-12-02) |
| Related | [ARCHITECTURE.md](./ARCHITECTURE.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) |

> This platform processes **children's personal data**. Every design decision defaults to the safer option, and convenience features have to justify their privacy cost.

---

## 1. Security objectives

1. **Zero cross-tenant data exposure.** This is the top-priority invariant.
2. **Least privilege** for every user, service and AI component.
3. **Accountability**: sensitive actions are attributable and auditable.
4. **Confidentiality of student data** in transit, at rest, in logs, in analytics and in AI prompts.
5. **Secrets never reach clients or source control.**
6. **Recoverability**: backups and tested restore procedures.

## 2. Threat model (summary)

| Threat | Example | Primary controls |
|---|---|---|
| Cross-tenant access (broken access control) | Changing `tenant_id` in a request to read another school | RLS on every table, composite FKs, isolation test suite |
| Horizontal privilege escalation | A parent reads another child's grades | Relationship-based RLS (`is_guardian_of`), tests per role |
| Vertical privilege escalation | A teacher grants themselves the admin role | Membership writes limited to `members.manage`; audit; MFA for admins |
| Credential compromise | A phished admin password | MFA (TOTP) required for admin roles, session revocation, login anomaly alerts (P2) |
| Secret key leak | Service key committed or bundled into the mobile app | Key policy (§6), secret scanning, keys only in Edge Function and CI secrets |
| Injection / XSS | Malicious homework rich text | Parameterised queries (PostgREST/RPC), HTML sanitisation, strict CSP |
| Insecure file access | Guessable URLs to student documents | Private buckets, storage RLS, short-lived signed URLs |
| Insider / support misuse | Platform staff browse student data | No default platform access to tenant data; break-glass grants that are audited and visible to the tenant |
| AI data leakage / prompt injection | Prompt tricks the assistant into revealing other students' data | AI runs with the user's JWT (RLS), tool allow-list, output filters, no secret key in the context path |
| Data loss | Accidental bulk delete, bad migration | Archive instead of delete, point-in-time recovery, migration review, staging first |
| Abuse / DoS | Credential stuffing, AI cost exhaustion | Auth rate limits, CAPTCHA on auth (P1), per-tenant AI quotas, Edge Function rate limiting |
| SMS pumping / toll fraud | Bots request OTPs to premium numbers, generating SMS charges | CAPTCHA before OTP, per-number/IP/tenant rate limits, allowed country codes (default +968), monthly SMS budgets with alerts and hard caps, anomaly alerts |
| Real data in an unapproved region | Pilot school data entered into a staging or foreign deployment before legal verification | Real-data gate per deployment (§5.2), `demo`-only tenants, visible banner, onboarding runbook |
| Organisation over-reach | A group owner browses individual students across schools | Statistics only by default, small-group suppression, school-approved, time-limited, audited access grants |
| Guardian-managed account abuse | A non-custodial guardian controls a child's account | Only guardians flagged with account-management rights can create or control student accounts; changes audited; school can override |
| Supply chain | Malicious npm package | Lockfile, Renovate/Dependabot, `pnpm audit`, minimal dependencies, pinned GitHub Actions |

## 3. Authentication

| Control | Requirement |
|---|---|
| Provider | Supabase Auth (JWT, refresh tokens) |
| Methods | **Configurable per school**: email + password and magic link (R1.0); phone + SMS OTP (R1.2, requires the `auth.phone_otp` entitlement); staff SSO (R3). A sign-in is accepted only if the method is enabled by at least one of the user's active schools. |
| Phone OTP | 6-digit codes, short expiry (≤ 5 min), limited attempts, CAPTCHA before sending, rate limits per number, IP and tenant, allowed country codes, SMS sent through the custom SMS hook so every message is metered against the tenant budget. A phone number change requires re-verification and is audited. SIM-swap risk means phone OTP alone is **not** allowed for admin roles: they need email + password + TOTP. |
| Passwords | Minimum 10 characters, leaked-password protection enabled, no composition rules beyond that (NIST 800-63B) |
| MFA | **Required** (TOTP) for `platform_admin`, `org_owner`, `tenant_owner`, `school_admin`, `accountant`. Optional for teachers (encouraged); offered to parents. Sensitive RLS policies require `aal2`. |
| Onboarding | Invitation-only. Tokens are single-use, hashed in the database and expire after 72 h. |
| Sessions | Web: httpOnly, Secure, SameSite=Lax cookies through `@supabase/ssr`. Mobile: refresh token in **SecureStore** (Keychain / Keystore). Short access-token lifetime (default about 1 h). |
| Revocation | Removing or suspending a membership takes effect immediately, because RLS reads memberships live. Admins can sign out all sessions for a user. |
| Account recovery | Email-based; admins can't see or set user passwords. |
| Student accounts | Eligibility set **per school and grade** (`none` / `guardian_managed` / `independent`). Independent accounts are invited by the school. Guardian-managed accounts are created and controlled by an authorised guardian: no student email, recovery only through the guardian, restricted features, activity visible to the guardian. No social login for minors. Accounts that become ineligible are suspended automatically. |

## 4. Authorization (RBAC + RLS)

### 4.1 Layers

1. **UI**: hides actions the user can't perform (convenience only, **not** security).
2. **API service layer** (`packages/api`): validates input with Zod and fails early.
3. **Database (authoritative)**: RLS policies plus permission checks inside RPC functions.

### 4.2 Permission catalogue (initial)

Permissions use the format `<domain>.<action>`. Roles map to permissions in `role_permissions`.

| Permission | owner | school_admin | accountant | teacher | librarian | parent | student |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| `tenant.settings.manage` | ✅ | ⚠️ limited | | | | | |
| `members.manage` | ✅ | ✅ (not owners) | | | | | |
| `branches.manage` | ✅ | ✅ | | | | | |
| `academics.manage` (years, grades, sections, subjects) | ✅ | ✅ | | | | | |
| `students.read` | ✅ | ✅ | ✅ basic | 🔸 assigned sections | 🔸 lookup | 🔸 own children | 🔸 self |
| `students.manage` | ✅ | ✅ | | | | | |
| `students.sensitive.read` | ✅ | ✅ | | 🔸 allergies/medical alerts for assigned sections | | 🔸 own children | |
| `staff.manage` | ✅ | ✅ | | | | | |
| `attendance.read_all` | ✅ | ✅ | | | | | |
| `attendance.mark` | ✅ | ✅ | | 🔸 assigned sections | | | |
| `attendance.manage` (edit after lock) | ✅ | ✅ | | | | | |
| `homework.manage` | ✅ | ✅ | | 🔸 assigned section + subject | | | |
| `marks.enter` | ✅ | ✅ | | 🔸 assigned section + subject | | | |
| `marks.unlock` | ✅ | ✅ | | | | | |
| `report_cards.publish` | ✅ | ✅ | | | | | |
| `report_cards.read` | ✅ | ✅ | | 🔸 assigned | | 🔸 published, own children | 🔸 published, self |
| `fees.manage` | ✅ | | ✅ | | | | |
| `fees.read` | ✅ | ✅ | ✅ | | | 🔸 own children | |
| `payments.record` | ✅ | | ✅ | | | | |
| `library.manage` | ✅ | ✅ | | | ✅ | | |
| `announcements.publish` | ✅ | ✅ | | 🔸 own sections | | | |
| `audit.read` | ✅ | ✅ | | | | | |
| `ai.assistant.use` | ✅ | ✅ | ✅ | ✅ | ✅ | ⚙️ tenant setting | ⚙️ tenant setting |

✅ = full within scope · 🔸 = relationship-scoped (enforced by `teaches_section`, `is_guardian_of`, `is_student_self`) · ⚙️ = configurable

A branch-scoped membership (`memberships.branch_id` set) limits all permissions to that branch.

**Organisation roles** (`org_owner`, `org_admin`) aren't in this matrix because they hold **no tenant data permissions by default**. They can create schools, appoint tenant owners, manage billing and call **consolidated-statistics** functions, which suppress groups smaller than the school's minimum (default 5).

Individual student record access requires an **organisation access grant**:
1. The organisation user requests access with a reason, a school (optionally a campus) and a permission set from a **read-only allow-list**.
2. The school's `tenant_owner` (or a delegated school admin) approves or rejects it. Organisation users can't approve their own requests.
3. The grant expires automatically (maximum 30 days) and can be revoked at any time.
4. Request, approval, revocation and **every individual record viewed** under the grant are written to the school's audit log.

A pgTAP test verifies that an organisation member without a grant or tenant role can't read any row in sibling schools, and that expired grants give no access.

### 4.3 Platform administrators
- Stored in `platform_admins`, separate from tenant memberships.
- They can manage tenants, plans and flags. They **can't read tenant data** by default.
- **Break-glass support access:** a time-boxed grant (for example 2 h) with a written reason, ideally approved by the tenant owner. Every query made under the grant is audited and visible in the tenant's audit log.

### 4.4 RLS engineering rules
- RLS **enabled on every table** in exposed schemas; enforced by CI.
- Default deny: no policy means no access. `anon` gets nothing except explicitly public data (for example tenant branding on the login page).
- Separate policies per command (`select` / `insert` / `update` / `delete`) when the rules differ; always set `with check` on writes.
- `security definer` functions: `set search_path = ''`, schema-qualified names, explicit permission checks inside, `execute` revoked from `public` and granted only to `authenticated`.
- Views: `security_invoker = true`.
- Every policy has pgTAP tests for an allowed role, a denied role and a cross-tenant attempt.

## 5. Data protection and privacy

### 5.1 Data classification

| Class | Examples | Handling |
|---|---|---|
| **Restricted** | Medical notes, special educational needs, national ID, safeguarding notes | `student_sensitive` table, strict RLS, `aal2` required, audited reads (P1), excluded from AI context by default, never in exports without explicit choice |
| **Confidential** | Student names, date of birth, grades, attendance, guardian contacts, fees | RLS by role and relationship, encrypted at rest (provider), never in logs or analytics |
| **Internal** | Timetables, subject lists, announcements to staff | Tenant-member access |
| **Public** | Tenant name and logo on the login page | May be served to `anon` |

### 5.2 Privacy principles
- **Data minimisation**: collect only the fields a school actually uses; optional fields stay optional (for example gender).
- **Purpose limitation**: student data is used only to provide the service to that school. No advertising, no selling, no model training on customer data.
- **Roles under privacy law**: the school is the data controller; the platform is the data processor. A Data Processing Agreement is needed before onboarding any real school.
- **Transparency**: tenant admins can see who accessed and changed records (audit log) and when support accessed the tenant.
- **Data subject rights**: tooling to export one student's data and to erase it, subject to the school's legal retention obligations.
- **Children**: no tracking SDKs in student-facing experiences, no third-party ads, conservative AI settings, and parental visibility according to tenant policy.
- **Data residency (configurable)**: each organisation is assigned to a deployment in one hosting location (ARCHITECTURE §5.4).
  - **Fictional data only** in local, CI and staging environments, always.
  - **Real-data gate**: every deployment starts with `real_data_approved = false`. While false, tenants can only be `demo`, a banner warns users not to enter real information, and onboarding of real schools is blocked by the runbook.
  - **No real student information is processed in a foreign hosting region until Oman's applicable legal and regulatory requirements have been verified** and the verification is recorded (legal reference, date, approver) when the gate is opened.
  - Document every sub-processor and its region (Supabase, Vercel, email, SMS, AI provider, Sentry). Sub-processors that would move personal data out of the approved location (for example AI or SMS providers) need the same verification.
  - **Edge and CDN caching must never cache personal data.**
- **Development**: **never use real student data** locally, in staging or in tests. Synthetic data only. Production data is never copied downwards.

### 5.3 Encryption
- In transit: TLS everywhere (HTTPS, TLS to Postgres). HSTS on the web.
- At rest: provider-managed disk encryption (Supabase / AWS).
- Field level (P1 evaluation): national ID numbers and similar identifiers encrypted with keys held in Supabase Vault or an external KMS. Trade-off: these fields can't be searched, and key management becomes more complex.

### 5.4 Files and storage
- All buckets **private** except one for public tenant branding.
- Object path convention: `{tenant_id}/{domain}/{uuid}.{ext}`. Storage RLS checks tenant membership plus domain-specific rules through the `files` table.
- Downloads through **signed URLs** valid for 60 s to 5 min.
- Upload limits: MIME allow-list, size caps, image re-encoding to strip EXIF data (for example GPS in photos), and virus scanning (P2).

## 6. Secrets and key management

| Secret | Where it may live | Where it must NEVER live |
|---|---|---|
| Supabase **publishable/anon** key | Web and mobile env (public by design; safe only because of RLS) | — |
| Supabase **secret/service-role** key | Edge Function secrets, CI secrets for migrations/tests, platform admin server code | Web client bundle, mobile app, `NEXT_PUBLIC_*` variables, source control, logs |
| Database password / connection string | CI secrets, password manager | Repo, chat, tickets |
| AI provider keys | Edge Function secrets only | Any client |
| Email / SMS / payment keys | Edge Function secrets only | Any client |
| Payment webhook signing secrets | Edge Function secrets | — |

Rules:
- `.env*` files are git-ignored. `.env.example` lists variable **names** with placeholder values only.
- Secret scanning (gitleaks or GitHub secret scanning) runs in CI and as a pre-commit hook.
- Keys are rotated on staff changes or any suspected exposure. Separate keys per environment.
- Code that uses the secret key must re-implement authorisation checks explicitly and is reviewed with extra care. Usage is listed in an inventory (`docs/security/service-role-usage.md`, created later).

## 7. Application security controls

| Area | Control |
|---|---|
| Input validation | Zod schemas from `packages/core` at the client and again in Edge Functions; database constraints as the last line |
| Output encoding | React escaping by default; rich text sanitised server-side (allow-list) before storage and again on render |
| CSP | Strict Content Security Policy with nonces; `frame-ancestors 'none'`; no inline scripts |
| Headers | HSTS, `X-Content-Type-Options`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` |
| CSRF | SameSite cookies; Supabase API uses bearer tokens; Next.js server actions keep their built-in origin checks |
| Rate limiting | Supabase Auth limits; Edge Function limits per user and tenant (AI, invitations, CSV import); CAPTCHA on public auth forms (P1) |
| Bulk operations | CSV import, exports and bulk messages are permission-gated, previewed, audited and size-limited |
| Exports | Exports containing confidential data are audited and watermarked with requester and time, and links expire |
| Error handling | Generic messages to clients; details to Sentry with personal data scrubbed |
| Dependencies | Lockfile committed, automated update PRs, `pnpm audit` in CI, review new dependencies |
| Mobile | Certificate pinning not used initially (operational risk); SecureStore for tokens; no sensitive data in AsyncStorage; screenshot protection on sensitive screens is optional (P2) |

## 8. AI-specific security

1. **Gateway-only access** through an Edge Function; keys stay server-side.
2. **User-scoped context**: data retrieval uses the caller's JWT, so RLS limits what the model can see.
3. **Tool allow-list**: the model can call only predefined, parameterised, permission-checked functions. No model-generated SQL is executed.
4. **Minimisation**: send the smallest context needed; pseudonymise names where possible (for example "Student A") and re-identify client-side when appropriate. Restricted data is excluded by default.
5. **Prompt injection resilience**: treat all retrieved content (homework text, announcements) as untrusted data; system prompts aren't treated as security boundaries; validate outputs against schemas; tool calls are authorised again server-side.
6. **Provider terms**: zero data retention and no training on inputs, confirmed in contract and documented as a sub-processor.
7. **Human approval** for anything sent externally or written into academic records.
8. **Quotas and kill switch**: per-tenant and per-user limits; a global feature flag to disable AI instantly.
9. **Minors**: stricter policies, content filters and tenant-configurable visibility of student conversations.

## 9. Audit logging

- **What**: all changes to sensitive tables (listed in DATABASE_DESIGN §4.14), role and membership changes, logins to support access, exports, report card publication, marks unlocks, invoice voids, payment records, settings changes.
- **How**: database triggers (so changes can't bypass the audit from any client) plus explicit domain events from RPCs and Edge Functions.
- **Content**: actor, role, tenant, action, record, changed fields, old and new values with **Restricted fields redacted**, request ID, IP and user agent where available.
- **Integrity**: append-only (no update or delete grants), partitioned, and optional hash chaining per partition (P2) for tamper evidence.
- **Access**: tenant admins see their tenant's log; platform sees platform-level events.

## 10. Backups, continuity and incident response

| Item | MVP | Before the first paying customer |
|---|---|---|
| Backups | Daily (Supabase) | Point-in-time recovery enabled (Pro plan + add-on) |
| Restore test | Ad hoc | Quarterly documented restore drill into an isolated project |
| RPO / RTO targets | 24 h / 24 h | 15 min / 4 h |
| Incident response | Runbook draft | Runbook: detect → contain → assess → notify (controller schools within contractual and legal deadlines) → remediate → post-mortem |
| Status communication | — | Status page + tenant admin email |

## 11. Secure development lifecycle

- Pull request checklist: RLS on new tables? Policies tested? Audit trigger on sensitive tables? Secret key usage? New personal data fields justified? Logs free of personal data?
- `main` is protected; CI must pass; migrations are reviewed (self-review with a checklist when working solo).
- Supabase security advisor runs regularly; findings tracked.
- Annual external penetration test once revenue allows; an internal OWASP ASVS Level 2 checklist before launch.

## 12. Compliance checklist (Oman first; confirm with Omani legal counsel)

- [ ] **Gate:** written verification of the hosting location under Oman's requirements before `real_data_approved` is set on any deployment.
- [ ] SMS provider: data processing terms, where phone numbers are processed, and local sender ID registration.

- [ ] **Oman Personal Data Protection Law** (Royal Decree 6/2022) and its executive regulations: lawful basis, controller and processor obligations, data subject rights, breach notification.
- [ ] **Children's data**: confirm guardian consent requirements for processing minors' data, student accounts and AI features.
- [ ] **Sensitive data** (health, special needs): confirm whether processing needs prior authorisation or a permit from the competent authority, and what extra safeguards apply.
- [ ] **Cross-border transfer**: confirm the conditions under which data may be hosted outside Oman (drives the hosting decision).
- [ ] Ministry of Education requirements for private schools' record keeping and reporting, if any.
- [ ] Arabic versions of the privacy policy, terms and consent texts.
- [ ] If expanding beyond Oman later: GCC laws (for example UAE PDPL, Saudi PDPL) and others as needed.
- [ ] Data Processing Agreement template and sub-processor list.
- [ ] Privacy policy and terms (legal review).
- [ ] Data residency and region decision.
- [ ] Retention schedule approved.
- [ ] Records of processing activities.
- [ ] Parental consent flows where required for student accounts and AI features.
- [ ] Breach notification procedure aligned with legal deadlines.
