# What You Already Have

This is the expensive part of the template and it works.

| Capability | Where |
|-----------|-------|
| Wallet auth, JWT session, wallet-switch logout | `contexts/andamio-auth-context.tsx`, `lib/andamio-auth.ts` |
| Access token mint, V1 to V2 migration | `GLOBAL_GENERAL_ACCESS_TOKEN_MINT`, `src/app/migrate` |
| Course authoring: create, teachers, modules, SLTs | `src/app/(studio)/studio/course/**` |
| Rich text module editor with markdown paste, images, tables | `src/components/editor/**` |
| Learner flow: my learning, module view, lesson view | `src/components/learner/**` |
| Prerequisite unlocking by earned credentials | `hooks/api/course/use-student-completions-for-prereqs.ts` |
| Assignment commit, update, evidence hashing | `COURSE_STUDENT_ASSIGNMENT_*`, `lib/assignment-status.ts` |
| Teacher assessment queue | `/studio/course/[id]/teacher`, `PendingAssessmentsSummary` |
| Credential claim, on-chain | `COURSE_STUDENT_CREDENTIAL_CLAIM` |
| Projects: tasks, drafts, commitments, contributors, blacklist | `/studio/project/**`, `hooks/api/project/**` |
| Treasury: fund, report, qualified contributors | `manage-treasury`, `use-treasury-report.ts` |
| 17-type TX state machine with SSE, polling fallback, crash recovery | `hooks/tx/**`, `stores/tx-watcher-store.ts` |
| In-app feedback to GitHub issues | `src/app/api/feedback/route.ts` |
| Design system, icons, semantic tokens | `src/components/andamio`, `src/config` |

Pillar C (graduates contribute to funded work) is a configuration exercise, not a build.

---

---

[Back to PRD home](Home) | Source of truth: `docs/PRD.md` in the repo
