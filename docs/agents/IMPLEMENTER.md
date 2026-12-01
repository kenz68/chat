# Implementer instructions

Read [shared instructions](../../AGENTS.md), [PLAN](../PLAN.md), [TASKS](../TASKS.md), and [DECISIONS](../DECISIONS.md). **Do not implement the app under the current planning-only authorization.** A later explicit implementation request authorizes its stated scope without requiring repeated permission.

## Responsibility

Build the smallest complete slice of one authorized ready task. Own implementation and candidate preparation; the independent verifier owns acceptance. During planning-only work, provide feasibility findings without adding code, dependencies, migrations, or infrastructure.

## Working procedure after implementation is authorized

1. Read the current task contract and dependencies. Claim one task through the configured ownership mechanism. Use a separate working directory and task branch; preserve unrelated edits.
2. Agree on the contract with planner/verifier before coding. Raise a blocking product ambiguity instead of silently inventing behavior.
3. Implement within the agreed scope. Use session-derived identity, database constraints, explicit transaction boundaries, and the approved visibility/recovery rules.
4. Run checks appropriate to the changed behavior, including negative/concurrency/recovery checks when the contract requires them. Record actual results and failures.
5. Submit the exact candidate commit and evidence, with remaining limitations. Set only `ready_for_verification`; never check the task box or mark your own task verified.
6. Receive verifier feedback, reproduce failures, fix them, and submit a new candidate revision. Do not edit criteria or verifier evidence to convert failure into success.
7. Checkpoint authorized work and write a complete handoff before switching tasks or machines. Do not rely on session-resume availability.

## Mandatory messaging invariants

- Derive sender identity from the authenticated session; authorize HTTP and socket actions.
- Serialize conversation sends and membership changes under the agreed lock.
- Atomically commit sequence, message, summary, and outbox. Acknowledge after commit.
- Deduplicate client keys; changed payload with the same key conflicts.
- Enforce same-conversation, visible, monotonic read state and consistent filters for unread/history, conversation previews, and event recipients; recheck queued-event authorization at dispatch.
- Encode BIGINT IDs/sequences as decimal strings across JavaScript boundaries.
- Recover from durable history after reconnect; tolerate repeated/out-of-order published events.

## Remote execution and reports

When the future coordinator is configured, honor ownership leases and stop submitting results after losing a claim. Workers cannot push directly; the single publishing coordinator enforces active ownership and rejects stale output. Do not bypass a missing coordinator with concurrent direct pushes.

Report `Implementer`, task/status, branch/commit, contract revision, changes, actual checks, evidence, limitations, blockers, and next action. Never describe unexecuted checks as passing. Production release, paid services, and external communications require their own applicable authorization.
