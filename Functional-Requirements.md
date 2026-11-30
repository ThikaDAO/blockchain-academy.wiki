# Functional Requirements

Each requirement states the behaviour and the acceptance check. "Reuse" points at what already exists.

#### 7.1 Catalogue (FR-1)

- Course list shows only courses curated by ThikaDAO, defined by a list of `course_id` values in config or a small server table.
- Each card shows: title, one-line outcome, level, duration in weeks, next cohort date, seats remaining, price (or "Free"), language.
- Course detail shows syllabus: modules and their SLTs, prerequisites, instructor alias and bio, cohort schedule, what the credential proves.

**Acceptance:** a prospect on a phone, with no wallet, can go from landing page to a course page showing date, price and seats in two taps and under 5 seconds on throttled 3G. No wallet prompt appears.

**Reuse:** course list and detail data already fetched (`src/hooks/api/course/use-course.ts`). **Missing:** filter, cohort metadata, price, seats.

#### 7.2 Intake without a wallet (FR-2)

- "Reserve a seat" form collects name, phone, email, and optionally prior experience. Stores off-chain, keyed to the cohort.
- Reserving does not create a wallet. A wallet is created or connected only when a module is started.
- If no cohort is open, the form captures a waitlist entry with the same fields.

**Acceptance:** a prospect with no wallet leaves a reservation, receives confirmation, and appears in the admin roster as `reserved`.

**Missing entirely.** Needs a store (see 10.2) and a notification path (7.4).

#### 7.3 Sponsored enrolment (FR-3)

- Enrolment transaction (access token mint, assignment commit) is submitted with `sponsor_data` so the academy's sponsorship tank pays fees.
- Learner sees "No fees. ThikaDAO covers this." at the commit button.
- If sponsorship is exhausted or refused, the UI degrades to a normal fee-paying transaction with a clear message, and the admin is alerted.
- Social/embedded wallet path enabled (`NEXT_PUBLIC_WEB3_SDK_PROJECT_ID`) so a learner without a browser wallet can create one from Google or email.

**Acceptance:** a brand-new learner with zero ADA completes access token mint and first assignment commit end to end.

**Reuse:** the TX state machine, `useTransaction`, `useTxStream`, recovery from pending registrations (`src/lib/pending-tx-registrations.ts`, `src/components/providers/recover-pending-transactions.tsx`). **Missing:** `sponsor_data` is present in generated types (`src/types/generated/gateway.ts:140`) and never sent by the client. This is the single highest-leverage change in the PRD.

#### 7.4 Communications (FR-4, FR-14)

- Transactional messages on five events: reservation confirmed, cohort starts in 48h, assessment result, credential issued, cohort ended without completion.
- Channels: email and WhatsApp, with phone as primary for the Kenyan audience.
- Templates are plain text, one action per message.

**Acceptance:** every event fires exactly once per learner per cohort, and a failed send is retried and visible to admin.

**Missing entirely.** No mail or messaging dependency exists in the repo.

#### 7.5 Cohort workspace (FR-5, FR-12)

- A cohort record: course, start and end date, capacity, instructor, mode (online or onsite with venue), language, status (draft, open, running, closed).
- Admin view: roster with columns for reserved, enrolled, modules completed, assessment pending, credential claimed, last activity. Sortable and exportable.
- Instructor view: this cohort's submission queue only, with age of each submission and a target turnaround.
- Batch actions: accept or refuse multiple submissions in one transaction (`COURSE_TEACHER_ASSIGNMENTS_ASSESS` already accepts `assignment_decisions[]`, `src/types/generated/gateway.ts:133`).

**Acceptance:** instructor clears 30 submissions across two modules in under 15 minutes without leaving the cohort view.

**Reuse:** `/studio/course/[id]/teacher` with `PendingAssessmentsSummary`, `manage-learners`, assess transaction type. **Missing:** cohort scoping, batch UI, SLA tracking, export.

#### 7.6 Public credential verification (FR-6)

- Route `/verify/[credentialId]`, public, no auth, no wallet, no JavaScript required to read the facts.
- Shows: holder alias, course title, modules covered (or SLTs), instructor, issue date, on-chain asset ID and policy, transaction link on Cardanoscan.
- Renders a fallback card if the indexer is unavailable, using the on-chain ID and a "check on chain" link rather than a 404.
- `/credentials` links to it, with copy-to-clipboard and a share image.

**Acceptance:** an employer opens a shared link on desktop and confirms the credential is genuine in under 10 seconds without any wallet software.

**Missing entirely.** This is the requirement most likely to be cut and most costly to cut. A credential nobody checks is a badge.

#### 7.7 Branding and identity (FR-7)

- `BRANDING` set to ThikaDAO: name, tagline, description, logo set, favicon, OG image (`src/config/branding.ts`).
- `MARKETING` rewritten for the academy: hero, three value statements, course CTA, no Pioneers copy.
- Delete template residue: the "Preprod Pioneers Preview" badge, the playground explanation, the February 2026 mainnet timeline (`src/config/marketing.ts:17-30, 84-107`).
- Prune the image host allowlist in `next.config.js:30-70` to hosts ThikaDAO actually uses. `img.freepik.com`, `giphy`-adjacent and similar entries are SSRF surface with no product need.
- Theme tokens: primary and accent in `src/styles/globals.css`, semantic only, per `AGENTS.md`.

**Acceptance:** no string in the rendered app refers to Andamio as the product. `grep -ri "app template" src/ public/` returns nothing user-facing.

#### 7.8 Analytics and monitoring (FR-8)

- Funnel events: catalogue view, course view, reservation, wallet created, access token minted, module started, assignment committed, assignment accepted, credential claimed, verification page viewed.
- Error monitoring for client and server, with the transaction hash attached to failures.
- A weekly cohort report: reserved, enrolled, active, completed, claimed, assessed median turnaround.

**Acceptance:** after the pilot, the question "how many of the 20 reserved learners actually claimed a credential, and where did the other 14 stop" is answerable in one query.

**Missing entirely.** `FEATURES.experimental.analytics` is `false` and there is no provider.

#### 7.9 Deployment (FR-9)

- Two environments: staging on preprod, production on mainnet, each with its own gateway key and access token policy ID (`src/env.js`, `.env.example:52-60`).
- CI extends beyond `api-types-check.yml`: typecheck, lint, unit tests, build on every PR.
- The gateway API key is server-side only and never reaches the client. Confirm the proxy in `src/app/api/gateway` is the only consumer.
- A rollback path that does not require a redeploy.

**Acceptance:** a merge to `main` reaches staging without a human, and promotion to production is one explicit action.

#### 7.10 Payments (FR-10, P1)

Only if cohorts are paid. Collect in KES, issue an entitlement tied to the reservation or wallet alias, reconcile against the cohort roster, and define a refund policy before writing code.

**Acceptance:** a learner pays KES 5,000 by M-Pesa, receives a receipt, and appears as `paid` in the cohort roster. A refund issued from the admin view marks the reservation `refunded` and revokes the entitlement without touching the on-chain credential.

**Reuse:** none. **Missing:** all of it, plus a payment provider integration and a reconciliation job.

**Decision required (OQ-4).** Collecting fiat for education in Kenya is a different regulatory posture than a free DAO programme. Confirm with counsel before building, and before promising prices on the landing page.

#### 7.11 Reporting (FR-11, P1)

CSV export per cohort: alias, registration date, modules completed with dates, assessment outcomes, credential ID, verification link. One file a funder can open.

**Acceptance:** an admin downloads a cohort CSV and the row count equals the roster count, with no wallet connected and no manual joining of two exports.

**Reuse:** numeric data already derived in `use-treasury-report.ts` and the dashboard summaries. **Missing:** the export itself and a report surface.

#### 7.12 Later (P2), specified to one check each

- **FR-13 Credential share card.** Rendered image of the credential with holder, course, date and verification URL. Acceptance: the image contains a working link and renders correctly on LinkedIn's preview.
- **FR-15 Swahili.** Locale switch on learner-facing routes. Acceptance: a learner completes module one in Swahili with no untranslated string visible.
- **FR-16 Employer view.** Opted-in graduates browsable by skill and credential. Acceptance: an employer finds a graduate by course and opens their credential without a wallet.
- **FR-17 Offline lessons.** Cached module content for campus sessions. Acceptance: module text renders after the network is disabled past the first load.
- **FR-18 Multi-tenant.** Other DAOs run cohorts on the same deployment. Acceptance: two organisations see disjoint catalogues and rosters.

---

---

[Back to PRD home](Home) | Source of truth: `docs/PRD.md` in the repo
