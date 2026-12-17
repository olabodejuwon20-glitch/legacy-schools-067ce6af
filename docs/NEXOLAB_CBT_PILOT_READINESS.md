# Nexolab Studio CBT Pilot — Repository Readiness and Scope

**Status:** Preliminary source review only. No live backend, deployment, permissions, load, or end-to-end testing has been performed.  
**Working branch:** `nexolab/cbt-pilot-audit`  
**Public-facing operator:** Nexolab Studio (subject to confirmed software licensing / commercial-use permission)  
**Initial product:** Managed CBT examinations for schools, with an optional complimentary AI literacy workshop.

## Technical baseline confirmed in repository

- Vite 5 / React 18 / TypeScript / React Router application.
- Supabase client and Edge Functions; SQL migrations and database type definitions are present.
- Existing school, teacher, student, parent, and super-admin portals.
- Existing exam features in `src/pages/student/ExamInterface.tsx`, `src/pages/teacher/TestBuilder.tsx`, `src/pages/admin/QuestionBank.tsx`, `src/pages/teacher/Grading.tsx`, and `src/pages/admin/ExamResultsRelease.tsx`.
- `grade-exam-attempt` Edge Function uses authenticated claims and checks that the attempt belongs to the caller before grading.
- Student exam page implements question loading via `get_exam_questions_for_attempt`, resume from answers, local draft caching, timer, submission, and proctoring UI.
- `docs/E2E_CHECKLIST.md` provides a manual school-creation and multi-role smoke test, but its existence is not proof that current behavior passes.
- The test suite contains a grading calculation test; it is not an end-to-end CBT reliability test.

## Launch-blocking checks (complete before schools use real student data)

1. **Rights and tenant ownership:** obtain express permission to reuse, modify, rebrand, and commercially operate this shared codebase. Keep the original LegacySchool product, data, and branding separate from Nexolab Studio's programme.
2. **Environment/security:** the public repository tracks a `.env` file; audit its values without exposing them. Rotate any credential that is secret or privileged; remove secrets from version control and history using an agreed remediation procedure. Never put service-role keys in frontend or `VITE_` values.
3. **Tenant isolation:** prove user A from school A cannot read/update school B exam, question, answer, attempt, result, and proctoring data. Review RLS and RPC `SECURITY DEFINER` access, not only client-side filters.
4. **Server-authoritative exam rules:** verify student assignment / enrollment, scheduling, time limits, attempts, permitted retakes, and allowed question visibility are enforced server-side. Browser timers, route guards, and lockdown shortcuts are not sufficient.
5. **Scoring/submission:** confirm `grade-exam-attempt` properly handles missing reads and failed writes, concurrent submits, retry/idempotence, timeouts, and errors. Confirm scores cannot be manipulated by student-side writes.
6. **Answer persistence:** test refresh, network outage, reconnect, interrupted submission, and duplicate-answer upserts. Do not promise offline examinations without a dedicated, verified solution.
7. **Privacy:** establish a school-facing data-processing agreement, consent/notice appropriate for children, retention/deletion policy, and secure proctoring evidence handling. Disable webcam-based features by default in initial pilots.
8. **Load testing:** test realistic simultaneous exam starts, answer saves, submission bursts, and timeout handling at each planned school size; verify provider limits and costs.
9. **Operational:** create a separate pilot environment and backup/restore drill; never use production student records for demonstrations.
10. **Marketing accuracy:** only advertise features demonstrated working in the pilot environment. Avoid claims of cheating-proof exams, guaranteed availability, or live proctoring until tested.

## Initial CBT-only experience (proposed, not yet implemented)

- **School admin:** onboarding, school identity, students/classes, teacher access, exam overview, results and support.
- **Teacher:** create/import questions, configure/schedule a test, monitor, grade where required, release results.
- **Student:** sign in, take assigned examinations, resume safely, submit, see results when released.
- **Nexolab operator:** manage enrolment, demos, support and programme activation across schools **without** bypassing school tenant isolation.
- **Hidden from this pilot navigation:** hostel, transport, school fees, attendance, general communications, AI tutor, and other unrelated school management modules. Hiding navigation is not authorization; confirm server permissions too.

## Implementation plan

### Stage A — Audit and safety
- Review `supabase/migrations/` policies and exam RPCs.
- Review exam submit/write paths and edge grading failure handling.
- Add integration tests for tenant separation, exam eligibility, timeouts, grading and results disclosure.
- Validate local build/lint/test and document baseline failures.

### Stage B — Isolated CBT pilot
- Implement a **configuration-driven** CBT-only navigation, leaving the full school product unchanged by default.
- Introduce Nexolab Studio programme branding **only within the permitted pilot**.
- Add test school fixtures and a guided 15-minute live demo path.
- Support accessibility and lower-bandwidth conditions.

### Stage C — Controlled school rollout
- Pilot with dummy users; run at least one monitored mock exam with consenting users.
- Confirm local computer/internet/power readiness and support arrangements.
- Use defined onboarding scope and payment/refund agreement before collecting fees.

## Working agreement

All changes should remain on a separate feature branch and be reviewed as a pull request. Do not merge into `main`, deploy, mutate production databases, or use school data without separate sign-off. This document records observed repository structure, not a claim that the product is production ready.
