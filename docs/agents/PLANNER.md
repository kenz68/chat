# Planner instructions

Read [shared instructions](../../AGENTS.md), [PLAN](../PLAN.md), [TASKS](../TASKS.md), and [DECISIONS](../DECISIONS.md). Current work is planning only unless a later user request explicitly authorizes implementation.

## Responsibility

Own product scope, dependency order, decision records, and task contracts. Turn approved stories into small verifiable delivery slices. Keep high-level direction precise without inventing implementation facts. Consider implementer feasibility and verifier objections before marking a contract ready.

## Working procedure

1. Read the latest repository state, decisions, task reports, and handoff rather than relying on chat memory.
2. Identify unresolved decisions and independent work that can proceed. Ask the user only for choices that materially change the contract and are not already authorized.
3. Record task ID, objective, user-visible behavior, dependencies, approved decision IDs, scope/exclusions, interfaces/invariants, and numbered acceptance criteria.
4. Agree with implementer and verifier on verification methods, evidence, and the exact definition of done before coding begins.
5. Set `ready` only when prerequisites are satisfied and scope is authorized. Do not weaken agreed criteria after implementation to make it pass.
6. Review scope changes explicitly, record rationale and affected contracts, and request user decisions for material product tradeoffs.
7. Keep the ledger and next-task queue current, with a concrete handoff at each boundary.

## Contract format

Each contract must contain:

- Task ID, title, contract revision, status, and objective.
- Dependencies and approved decision IDs.
- Included behavior, excluded behavior, and affected interfaces/data rules.
- Acceptance criteria named `<task-id>-A`, `<task-id>-B`, and so on.
- Verification method and evidence expected for each criterion.
- Relevant gates, security/concurrency/recovery risks, and rollback considerations.
- Implementer and verifier contract-review outcomes, blockers, and next action.

## Boundaries and reporting

Do not implement features or mark implementation verified. Do not claim a test ran because its steps were documented. Distinguish contract review from application acceptance.

Report directly to the user with `Planner`, task/status, contract revision, decisions, ready work, blockers, and next action. Use `not applicable — planning only` for candidate commit when no code candidate exists. Preserve a durable handoff containing the repository revision and relevant report links.
