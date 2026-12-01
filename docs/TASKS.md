# Task checklist

T01 delivers the [product contract and acceptance baseline](contracts/T01.md). A checked box records the independent verifier’s acceptance of that task’s deliverable.

Read [PLAN](PLAN.md), [DECISIONS](DECISIONS.md), and [agent instructions](../AGENTS.md). Application implementation requires explicit user authorization. Resolve each task's relevant proposed decisions before setting it `ready`.

## Workflow and evidence

State flow: `planned → ready → implementing → ready_for_verification → verified`; failed checks return to implementation, missing prerequisites become `blocked`. The planner owns scope/contracts; implementer owns the candidate; verifier owns acceptance and checked boxes.

Before starting, create a task contract with ID, dependencies, decision references, scope, acceptance-criteria IDs, and verification method. Refine these checklist items into a small vertical slice when needed. Do not add implementation during the current documentation task.

Use the following report fields for every handoff/verdict: role; task/status; contract revision; decision IDs; branch/commit; environment; changes/findings; executed checks/results; evidence links; defects/blockers; next action. Evidence must cover the submitted commit and required checks must cover the merged revision.

## Phase 1 — Product and contracts (12–20 hours; G0)

- [x] **T01 — Product contract and acceptance baseline** — Owner: planner; acceptance: verifier contract review. The owner authorized T01 and settled D01/D06/D10. Status: verified. [Contract r1](contracts/T01.md).
  - T01-A: Record approved MVP, explicit exclusions, limits, Unicode length semantics, and account path.
  - T01-B: Define observable stories, acceptance IDs, dependency order, reporting, and performance test environment/duration/error budget.
  - T01-C: Resolve material product tradeoffs with user; leave genuinely unresolved decisions blocked rather than inventing approval.
  - Verifier verdict — 2026-12-01: **verified (documentation only)** against candidate `c1c97b759436a3c8706094c1e8421064c8391098`, contract r1. T01-A passed: owner approvals recorded in D01/D06/D10, account path, exclusions, 50-member race and 4,000-grapheme boundary examples are explicit. T01-B passed: S01–S07 trace to task/gate IDs, dependencies and role reports; staging conditions and scoring define 6,000 attempts, at least 5,700 timely acknowledgements and at most six failures, with durable reconciliation. T01-C passed: D11 authorizes T01 only; D02/D09 and later tooling/host decisions remain unresolved prerequisites. Independently inspected the committed contract, ledger and checklist; all 48 local documentation links/fragments resolve and threshold/estimate arithmetic is consistent. No material defects. No application checks ran, no other task was verified, and G0 still requires T02. Next: hand off the remaining decisions for separately authorized work.
- [x] **T02 — Schema and concurrency contract** — Owner: planner with implementer feasibility review; acceptance: verifier. Dependencies: verified T01, D02/D09 approved and D05 adopted. Status: verified. [Contract r1](contracts/T02.md).
  - T02-A: Review table/key/index plan, auth schema compatibility, direct-pair uniqueness, exactly-two direct participants, and foreign-key lifecycle rules.
  - T02-B: Specify shared conversation lock for sends/membership changes; committed sequence ordering; unique idempotency key and changed-payload conflict.
  - T02-C: Specify membership visibility, initial read watermark, same-conversation references, monotonic reads, and unread reference calculation.
  - T02-D: Specify atomic message/sequence/summary/outbox writes, ID string serialization, validation, and account retention policy.
  - Verifier verdict — 2026-12-01: **verified (documentation only)** against candidate `ac4b2bb1c94d0adb8a8a76578025cc36fcd4e11d`, contract r1. T02-A passed: provider-key mapping, retained person identity, direct-pair/set constraints, FKs and access indexes are specified. T02-B passed: person/conversation lock order, commit/rollback ordering, retry conflicts and membership races have consistent contracts. T02-C passed: join-at-20 example, null initial watermark, same-conversation checks and monotonic unread rules cover history, previews and dispatch. T02-D passed: atomic send/outbox, crash recovery, decimal-string boundaries, owner-transfer precondition, account cleanup, tombstones and fresh re-registration identity follow D02/D09. Independently reviewed the committed contract, owner decision record, T01 baseline and feasibility handoff; all 56 local documentation links/fragments resolve and the candidate contains only Markdown. No material defects. No executable schema, database, auth or socket check ran; no application task or G1–G8 gate was verified. Next: separately authorize the remaining contracts and implementation prerequisites.
- [x] **T03 — Agent contracts and handoff workflow** — Owner: planner; acceptance: verifier. Dependencies: verified T01. Status: verified. [Contract r1](contracts/T03.md) · [Handoff and role reports](handoffs/T03.md).
  - T03-A: Confirm role ownership, task states, separate contexts/workspaces, candidate SHA evidence, and change/reverification rules.
  - T03-B: Define checkpoint/handoff report and separate per-role reporting; prevent implementer self-acceptance.
  - T03-C: Separate future runtime orchestration from these Markdown instructions; define retry/escalation policy before unattended work.
  - Verifier verdict — 2026-12-01: **verified (documentation only)** against `74189c7b4517e08edec041d937b6ca03d5dd35a4`, contract r1. T03-A/B/C passed independent state-change, T02 checkpoint and retry/escalation walkthroughs. Confirmed T02's verdict-only diff and integration ancestry, frozen-contract/reverification rules, distinct role reports, finite infrastructure retries and T14/T15 authority boundaries. All 69 local documentation links/fragments resolve. [Attributed evidence and next action](handoffs/T03.md#verifier--2026-12-01--independent-documentation-review). No material defects; no application, unattended-runner or machine-switch runtime check ran. Next owner: project owner reviews T03 for merge.

## Phase 2 — Foundation and accounts (24–36 hours; G1/G2)

- [ ] **T04 — Reproducible repository and CI** — Owner: implementer; acceptance: verifier. Dependencies: T02/T03, D05/D12. Status: planned.
  - T04-A: Establish planned workspace boundaries with pinned compatible dependencies/images and documented prerequisites.
  - T04-B: Fresh database migrations and synthetic seed work; clean checkout builds with CI using an isolated real PostgreSQL service.
  - T04-C: Verify macOS and Windows setup through portable scripts/containers; supply secrets separately and document configuration.
- [ ] **T05 — Accounts, sessions, and account lifecycle** — Owner: implementer; acceptance: verifier. Dependencies: T04, D03/D04/D09. Status: planned.
  - T05-A: Register, verify email, log in/out, and recover password; test expiry, single use, invalid tokens, and session revocation using captured/test emails.
  - T05-B: Secure cookies, origin/CSRF protections, payload validation, rate limits, and private response handling meet the agreed auth contract.
  - T05-C: API derives identity from session; account lifecycle follows approved retention policy; never trust client sender IDs.
  - T05-D: Profile and bounded username discovery work with normalized unique usernames and agreed disclosure limits.

## Phase 3 — Conversations and membership (20–30 hours; G2/G3)

- [ ] **T06 — Direct/group conversations and permission rules** — Owner: implementer; acceptance: verifier. Dependencies: T05, approved D02. Status: planned.
  - T06-A: Concurrent direct-chat requests return one canonical conversation with exactly two distinct participants.
  - T06-B: Group create/add/remove/leave and owner transfer obey roles and limits; rejoining is unavailable in MVP.
  - T06-C: Membership visibility boundary and watermark initialization use the approved sequence semantics.
  - T06-D: Nonmembers/former members cannot read, send, alter read state, or join rooms; membership mutations serialize against sends.

## Phase 4 — Messaging and recovery (32–48 hours; G3/G4)

- [ ] **T07 — Durable text send and ordering** — Owner: implementer; acceptance: verifier. Dependencies: T06. Status: planned.
  - T07-A: Commit message, sequence, conversation summary, and outbox atomically; acknowledge only after commit.
  - T07-B: Reject invalid types, empty/oversized content, invalid references, and unauthorized sender identity; encode IDs/sequences as strings.
  - T07-C: Execute 100 concurrent sends plus repeated client-key races; exactly one row per key and a stable committed conversation order result.
  - T07-D: Same key/payload returns original message; changed payload conflicts. Include delayed transactions and rollback behavior.
- [ ] **T08 — Realtime delivery, supervised outbox, and reconnect** — Owner: implementer; acceptance: verifier. Dependencies: T07. Status: planned.
  - T08-A: Authenticate handshake and protected events; revoke existing socket access after logout/session expiry/removal.
  - T08-B: Supervised outbox retries committed events after failure; validate current recipient authorization and event visibility at dispatch. Clients deduplicate and reconcile out-of-order events.
  - T08-C: Kill API after commit before acknowledgement; retry returns original message, and recovery yields no duplicate UI rows.
  - T08-D: Disconnect/reconnect clients and restart backend/outbox; recover all authorized missed messages from durable history.
  - T08-E: Queue an event before a join/removal and delay dispatch; new members receive no pre-join events and revoked members receive no queued events after revocation.

## Phase 5 — Interface, history, and reads (28–42 hours; G5/G6)

- [ ] **T09 — Message history and conversation list** — Owner: implementer; acceptance: verifier. Dependencies: T07. Status: planned.
  - T09-A: Fetch 50-message cursor pages while new and delayed transactions occur; no duplicate/skipped existing history.
  - T09-B: Enforce visibility and validate cursors consistently for history, catch-up, and conversation-list/latest-message previews; new members see no pre-join content, including when a conversation has no visible messages. Previews/order reflect authorized committed messages.
  - T09-C: Empty conversations, stable tie ordering, invalid cursors, and bounded page sizes are handled.
- [ ] **T10 — Read progress and unread counts** — Owner: implementer; acceptance: verifier. Dependencies: T09. Status: planned.
  - T10-A: Concurrent devices never regress read progress; reject forged cross-conversation or invisible/out-of-range pointers.
  - T10-B: Counts match the reference calculation through sends, retries, joins/removals, and concurrent read updates; exclude own messages.
  - T10-C: Use query-derived counts initially; do not introduce cached counters without measurement and an agreed consistency contract.
- [ ] **T11 — Responsive chat flows and accessible states** — Owner: implementer; acceptance: verifier. Dependencies: T05/T06/T08/T09/T10; UI work may begin earlier against approved contracts. Status: planned.
  - T11-A: Two independent browser sessions complete signup/login, discovery, direct/group chat, history, and read updates.
  - T11-B: Pending/failed/retry/reconnect/loading/empty states reflect persisted reality without duplicate messages.
  - T11-C: Verify 360px and desktop layouts, no horizontal overflow, keyboard navigation/send, focus, labels, and no serious/critical automated accessibility findings.

## Phase 6 — Hardening and recovery (24–40 hours; G7/G8)

- [ ] **T12 — Integrated functional/security regression** — Owner: implementer fixes; verifier executes acceptance. Dependencies: T11. Status: planned.
  - T12-A: Required build, type, integration, authorization, concurrency, and browser checks cover the candidate and merged revision.
  - T12-B: No unresolved data-integrity, security, or core functional failures; logs omit credentials and private message content.
  - T12-C: Record reproducible defects and evidence; infrastructure failures remain blocked, never passed.
- [ ] **T13 — Performance and operations** — Owner: implementer; acceptance: verifier. Dependencies: T12, approved D06. Status: planned.
  - T13-A: Record machine/database configuration, dataset, workload, test duration, errors, and indexed query plans for history and conversation lists.
  - T13-B: Demonstrate the approved [staging workload, acknowledgement thresholds and durability checks](contracts/T01.md#staging-performance-gate-for-t13-g7). Record failures and their causes.
  - T13-C: Demonstrate staging health checks, backup restoration into a clean database, and migration/release rollback or recovery procedure.
  - T13-D: Confirm production account-email/domain and operational prerequisites; deployment remains separately authorized.
- [ ] **T15 — Cross-machine and forced-worker recovery drill** — Owner: implementer supports; verifier executes. Dependencies: T13/T14. Status: planned.
  - T15-A: Machine B resumes from recorded remote commit, task/contract state, migration version, and handoff without Machine A's files or chat memory.
  - T15-B: Terminate worker mid-task; expiry/reclaim works, stale results are rejected, and no duplicate active ownership/publication occurs.
  - T15-C: Confirm committed checkpoints/artifacts remain accessible; document limits for uncommitted/unpushed work and a single host.
  - T15-D: Release-readiness evidence is recorded without implying permission to deploy.

## Unattended execution (16–24 hours; can overlap application work)

- [ ] **T14 — Remote agent runner and durable coordination** — Owner: implementer; acceptance: verifier. Dependencies: T03/T04, approved D07/D08, explicit infrastructure authorization. Status: planned.
  - T14-A: Supervised Linux coordinator and three independent role processes run without the user's local PC; record supported CLI/SDK and authentication setup.
  - T14-B: Persistent workspaces, separate durable task store, leases/heartbeats, restart/reclaim, bounded retries, and cost/runtime ceilings work.
  - T14-C: Only the publishing coordinator can push; shared publication boundary enforces ownership/fencing and rejects stale results.
  - T14-D: Each role emits distinct reports and checkpoints with commit/evidence/next action; no unsolicited external messages.
  - T14-E: Restart supervisor/host and demonstrate recovery; keep CI jobs bounded and secrets outside repository-controlled outputs.

## Optional follow-up backlog (not MVP)

- [ ] **F01 — Attachments**: private object storage, authorized short-lived access, upload limits/type validation, scanning policy, metadata, and lifecycle.
- [ ] **F02 — Editing/deletion**: define visibility, permissions, tombstones/history, latest-message and unread effects before changing schema.
- [ ] **F03 — Rejoining**: membership periods and explicit old-history/read-progress semantics.
- [ ] **F04 — Presence/typing/notifications**: define ephemeral state, privacy, delivery, and operational requirements.

F01/F02 together were provisionally estimated at 24–48 additional hours; re-estimate after their exact contracts. No follow-up item is implicitly authorized by MVP approval.

## Estimate totals

Application phases: **140–216 hours**. Unattended execution: **16–24 hours**. Subtotal: **156–240 hours**; with 25% contingency: **195–300 hours**. Re-estimate after foundation and the first independently verified messaging slice.
