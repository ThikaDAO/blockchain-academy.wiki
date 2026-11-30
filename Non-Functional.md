# Non-Functional Requirements

**10.1 Network and cost.** Mainnet transactions cost real ADA. Every learner action is a transaction. Budget sponsorship per learner: access token mint, one commit per module, one credential claim. Publish the per-learner cost internally before the first paid cohort.

**10.2 Data store.** Cohorts, reservations, notifications and analytics events do not fit the gateway's domain model. This needs a database the academy owns (Postgres or similar) plus a server-side layer. The repo has no database today; tRPC exists with a single example router (`src/server/api/routers/example.ts`). Decide this before FR-1 and FR-2, because it determines the shape of everything downstream.

**10.3 Latency and confirmation.** The gateway updates its database roughly 30 seconds after on-chain confirmation. `confirmed` is not terminal; only `updated` is. Any cohort roster that shows completion must respect that, or instructors will chase ghosts.

**10.4 Reliability.** Cardano transactions expire after two hours. Recovery from pending registrations already exists and must stay wired into the cohort flow.

**10.5 Security.** The gateway API key is billable and server-side. The feedback route uses an in-process rate limiter that resets on restart and does not coordinate across instances (`src/app/api/feedback/route.ts:14-16`); anything learner-facing must not repeat that pattern. Learner PII (phone, email) is collected under FR-2 and needs a retention policy and a deletion path.

**10.6 Accessibility and bandwidth.** WCAG 2.1 AA. Target LCP under 2.5s on throttled 3G on a mid-range Android. No autoplaying video on course pages. Images sized and lazy-loaded.

**10.7 Language.** English for P0, Swahili in P2. Avoid idioms that assume a Nairobi technical audience.

**10.8 Compliance.** If fees are collected, Kenyan payment and virtual asset rules apply. Confirm scope with counsel. Free education with donated sponsorship is a materially simpler posture.

---

---

[Back to PRD home](Home) | Source of truth: `docs/PRD.md` in the repo
