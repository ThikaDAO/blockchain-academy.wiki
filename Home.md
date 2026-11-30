# ThikaDAO Blockchain Academy PRD

**Status:** Draft v0.1 for review
**Date:** 2026-11-30
**Repo:** [ThikaDAO/blockchain-academy](https://github.com/ThikaDAO/blockchain-academy), fork of `andamio-app-template` v2.2.0
**Owner:** ThikaDAO
**Caution:** this wiki mirrors `docs/PRD.md`. Edit the file in the repo, then update the page. A wiki edit that is not in the file will be lost on the next sync.

This PRD was written after reading the repo, not from a brief. Two kinds of statements appear:

- **Verified** claims cite a file path in this repo. They are facts about the code as it stands today.
- **Assumed** claims are marked as such. They encode a guess about ThikaDAO's business model and must be confirmed or corrected by the team before build starts.

Section 14 lists everything that needs a decision. Section 5 is the part to argue about; sections 8 and 9 are the part to build.

---

ThikaDAO's academy needs one thing: a learner who has never touched a crypto wallet finishes a course, and walks away with a credential an employer can check in a browser without installing anything.

The repo currently delivers the middle of that sentence. It is a working on-chain course, assessment and credential system inherited from the Andamio template. It does not deliver the ends: a catalogue of scheduled cohorts that a stranger can find and join, and a credential that survives leaving the app.

Three gaps dominate:

1. **No cohort model.** Courses have no dates, seats, price, or intake. `CourseContent` is `title`, `description`, `image_url`, `is_public`, `category`, `video_url` (`src/types/generated/gateway.ts:467`). Nothing schedules anything.
2. **No sponsored transactions.** The gateway accepts `sponsor_data` on transaction requests (`src/types/generated/gateway.ts:140`) and the client never sends it. Every learner currently needs a funded preprod or mainnet wallet.
3. **No third-party verification.** `/credentials` (`src/app/(app)/credentials/page.tsx`) requires an authenticated wallet and lists only the holder's own completed courses. There is no public page an employer can open.

Everything else is either already built or is a configuration change.

---

## Contents

1. [Current State of the Repo](Current-State)
2. [Problem and Users](Problem-and-Users)
3. [Product Definition](Product-Definition)
4. [Scope](Scope)
5. [Functional Requirements](Functional-Requirements)
6. [What You Already Have](Do-Not-Rebuild)
7. [Gap Ranking and Build Sequence](Gaps-and-Sequence)
8. [Non-Functional Requirements](Non-Functional)
9. [Metrics and Milestones](Metrics-and-Milestones)
10. [Risks](Risks)
11. [Open Questions](Open-Questions)
12. [Appendix: Today's Cold-Start Journey](Cold-Start-Journey)

---

Source of truth: `docs/PRD.md` in the repo.
