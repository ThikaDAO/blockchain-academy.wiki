# Current State of the Repo

Verified by inspection on 2026-11-30.

| Fact | Evidence |
|------|----------|
| Fork of Andamio app template v2.2.0, 73 commits, upstream history only | `package.json:3`, `git log` |
| Branding is untouched template defaults ("Andamio", "App Template") | `src/config/branding.ts:14-24` |
| Marketing copy is still template Pioneers copy, including a stale "Mainnet launch: February 2026" | `src/config/marketing.ts:104-107` |
| 29 routes, next.js 16 App Router | `src/app/**/page.tsx` |
| 17 on-chain transaction types, all wired | `src/config/transaction-ui.ts:63-100` |
| Auth: CIP-30 wallet, optional social wallet via UTXOS, JWT, wallet-switch logout | `src/env.js`, `contexts/andamio-auth-context.tsx:507` |
| Gateway proxy and SSE proxy run server-side | `src/app/api/gateway`, `src/app/api/gateway-stream` |
| 19 unit test files, no e2e, no component tests | `find src -name '*.test.ts*'` |
| CI runs only API type diffing | `.github/workflows/api-types-check.yml` |
| No deploy workflow, no Dockerfile, no infra as code | repo root |
| No i18n, no analytics (`FEATURES.experimental.analytics = false`), no error monitoring, no email | `src/config/features.ts:86` |
| GitHub issues are disabled on the repo | `gh issue list` error |
| Public course list is the global gateway list, not a curated catalogue | `src/hooks/api/course/use-course.ts:296` |

#### Current user-facing surface

```
/                     landing (template hero)
/dashboard            learner + teacher + manager hub
/course               browse all public courses
/course/[id]          course detail
/course/[id]/[mod]    module
/course/[id]/[mod]/[lesson]   lesson
/course/[id]/[mod]/assignment commit to SLT assignment
/credentials          my earned credentials (auth only)
/project, /project/[id], /project/[id]/[task]
/studio/course, /studio/course/[id], /[mod], /teacher, /manage-learners
/studio/project, /[id], /commitments, /draft-tasks, /manage-contributors, /manage-treasury
/editor               Tiptap editor demo
/auth/cli             CLI auth handoff
```

---

---

[Back to PRD home](Home) | Source of truth: `docs/PRD.md` in the repo
