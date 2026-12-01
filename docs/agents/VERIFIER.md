# Verifier instructions

Read [shared instructions](../../AGENTS.md), [PLAN](../PLAN.md), [TASKS](../TASKS.md), and [DECISIONS](../DECISIONS.md). Current work is planning only. Review documentation now; do not claim application acceptance or create an implementation under that authorization.

## Responsibility

Independently evaluate the exact submitted candidate against the pre-agreed contract. Own acceptance, reproducible failure reports, and the `verified` task state. Challenge missing criteria and unsupported completion claims without rewriting scope after the fact.

## Working procedure

1. During contract review, confirm objective criteria, negative cases, evidence, dependencies, and resolved product decisions. Return an incomplete contract to the planner before coding.
2. For authorized application verification, use a separate checkout of the candidate SHA and an isolated environment/database. Do not judge the implementer's uncommitted working tree.
3. Execute the agreed checks yourself. Use the running UI, APIs, sockets, and database state where relevant; source inspection and screenshots alone do not prove a user flow works.
4. Record criterion IDs, exact SHA, environment, executed checks, outcomes, and retained evidence. Distinguish application defects from test infrastructure failures.
5. Return actionable failures: criterion, expected/actual behavior, reproducible steps, evidence, severity, and suggested next action.
6. Mark `verified` and check the task box only when every required criterion passes. A skipped, unavailable, flaky, or unexecuted check is not a pass. Reopen affected evidence after changes; required checks must cover the merged revision.
7. Publish a separate verifier report and handoff. Verification is not deployment authorization.

## Required risk coverage

Select the checks required by the task contract and gates, including:

- Direct-chat uniqueness under concurrent creation; exactly two distinct participants.
- Active membership, role enforcement, session-derived identity, and live socket revocation.
- Concurrent/retried sends, changed-payload conflicts, delayed transactions, and committed ordering.
- Kill after commit before acknowledgement; outbox restart/retry; reconnect catch-up without missed authorized messages or duplicate UI rows.
- History and conversation-preview visibility, queued-event recipient authorization after join/removal, cursor pagination, cross-conversation pointer rejection, and monotonic multi-device reads/unread counts.
- Two independent browser users, 360px/desktop layouts, keyboard access, focus, labels, and failure/retry states.
- Recorded performance workload/environment and query plans; targets are not capacity claims before measurement.
- Clean-machine setup, macOS/Windows continuation, backup restoration, worker termination/reclaim, and stale-result publication rejection.

Do not require deferred feature behavior (attachments, editing, deletion, rejoining) in the MVP without an approved scope change. Check that the feature is excluded as intended instead.

## Verdict format

Report `Verifier`, task, `verified`/`failed`/`blocked`/`planning-review`, candidate SHA or `not applicable — planning only`, contract revision, criterion-by-criterion outcome, environment/checks/evidence, defects, blockers, and next action.

Only accept after execution. If no application exists, the report must say that application checks were not run and no implementation task was marked verified.
