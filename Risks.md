# Risks

| Risk | Effect | Mitigation |
|------|--------|-----------|
| Gateway dependence | Andamio is pre-1.0 and billable; a breaking change blocks everything | Pin generated types, run `api-types-check.yml` as a gate, keep the proxy layer thin |
| Beta SDK chain | `@meshsdk/core` beta, `@meshsdk/react` 2.0 beta, Next 16 (`package.json:28-91`) | Freeze upgrades during a cohort, upgrade between cohorts |
| Wallet UX for non-crypto learners | Enrolment conversion collapses | Sponsorship plus social wallet, measured as a funnel metric |
| Assessment bottleneck | Learners wait, drop out | Cohort queue view, batch assess, published turnaround |
| Credential without demand | Badges nobody asks for | Recruit two employer or university validators before M2 |
| Sponsorship budget overrun | Enrolment fails mid-cohort | Per-learner cost model, spend alert, graceful fee fallback |
| Pitch exceeds evidence | Publicity for a pilot that has not run | No public claims about outcomes before M1 numbers exist |

---

---

[Back to PRD home](Home) | Source of truth: `docs/PRD.md` in the repo
