# Scope

#### In (P0, pilot cohort)

| ID | Requirement |
|----|-------------|
| FR-1 | Curated public catalogue with cohort dates and seats |
| FR-2 | Intake without a wallet (name, phone, email) |
| FR-3 | Sponsored enrolment: learner pays no ADA |
| FR-4 | WhatsApp/email confirmation and reminders |
| FR-5 | Cohort workspace for instructor and admin |
| FR-6 | Public credential verification page |
| FR-7 | Branding pass: ThikaDAO identity, no template residue |
| FR-8 | Analytics and error monitoring |
| FR-9 | Deployment pipeline, preprod then mainnet |

#### Next (P1, first paid or public cohort)

| ID | Requirement |
|----|-------------|
| FR-10 | Fees: M-Pesa and card collection, entitlement, refunds |
| FR-11 | Roster and outcome export for funders |
| FR-12 | Batch assessment with deadline enforcement |
| FR-13 | Credential share card (image) and LinkedIn-shaped metadata |
| FR-14 | Cohort-scoped notifications (start, assessment result, credential issued) |

#### Later (P2)

| ID | Requirement |
|----|-------------|
| FR-15 | Swahili localisation |
| FR-16 | Employer-facing talent view (graduates opt in) |
| FR-17 | Offline lesson cache for low-connectivity campuses |
| FR-18 | Multi-tenant: other DAOs run cohorts on the same deployment |

#### Out of scope

- Native mobile app. Web on phone is the surface.
- Learner-facing fiat on-ramp or custodial wallet.
- KYC/AML flows (revisit if FR-10 collects fiat; see open question OQ-4).
- Governance token, DAO voting, on-chain course governance.
- Rebuilding the assessment engine, TX state machine, or editor. Reuse them.

---

---

[Back to PRD home](Home) | Source of truth: `docs/PRD.md` in the repo
