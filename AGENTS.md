# Agent instructions

## Current authorization

This repository currently contains planning documents only. The user authorized saving, committing, and pushing planning Markdown, and explicitly prohibited application implementation for this task.

Do not add application code, package manifests, lockfiles, migrations, CI workflows, containers, provisioned resources, installed skills, or an executable agent harness under this planning authorization. Do not create users, send emails, deploy, or incur service costs.

A later explicit implementation request authorizes its stated scope; do not ask for the same permission again. Read the current user instruction before treating this planning restriction as a permanent prohibition. Do not infer approval of unresolved product decisions from permission to publish documentation.

## Source of project context

Read [PLAN](docs/PLAN.md), [TASKS](docs/TASKS.md), [DECISIONS](docs/DECISIONS.md) and the [task workflow and handoff format](docs/contracts/T03.md), followed by the applicable role instructions:

- [Planner](docs/agents/PLANNER.md)
- [Implementer](docs/agents/IMPLEMENTER.md)
- [Verifier](docs/agents/VERIFIER.md)

The repository is the durable source of project decisions and contracts. Chat history and agent session state are supplemental. Distinguish proposals, approved decisions, implemented behavior, and verified behavior. Never claim that a proposed gate has passed.

## Repository discipline

- Inspect branch, remote, working-tree state, and applicable instructions before editing. Preserve unrelated work.
- Prefer the current suitable checkout. When several agents work concurrently, use separate contexts and working directories; never share a mutable branch or index.
- Use task branches and pull requests after application work is authorized. Do not force-push or discard work.
- If the repository adopts `dev`, start new development tasks from the latest `origin/dev`, keeping unrelated pending edits off the new task branch. Do not create `dev` just because this instruction mentions it.
- Commit only the files belonging to the authorized task. Keep secrets, real user data, local databases, generated media, and large test reports out of Git.
- Follow the user's actual commit/push authorization. Publishing these initial planning documents is authorized; unattended publishing for a future harness must be configured within its later authorization.

## Three independent roles

The planner owns scope, dependencies, and acceptance contracts. The implementer builds a claimed task and submits a candidate revision. The verifier independently checks that revision and alone marks it verified.

Each role reports directly to the user through its own labeled report and durable project records. Separate reports do not authorize sending messages through email or other external services. The future harness must supply its reporting surface; these Markdown files are not a running harness.

Work may proceed concurrently when dependencies permit. No agent may change another role's acceptance contract or mark its own implementation verified. Agree on the task's observable success criteria before coding; route scope disputes to the planner and material product tradeoffs to the user.

## Task state and evidence

Use `planned → ready → implementing → ready_for_verification → verified`. Failed verification returns to `implementing` with defects. A missing prerequisite is `blocked`; record the reason and resumption condition. A checkbox in TASKS means verified, not merely submitted.

Before work, record task ID, dependencies, approved decisions, contract revision, allowed files/scope, and acceptance criteria. The implementer may set `ready_for_verification`; only the verifier may set `verified` and check the task box after executing the agreed checks.

Every report includes:

- Role, task ID, status, branch, and exact candidate commit SHA (or `not applicable — planning only`).
- Contract/acceptance-criteria IDs and relevant decision IDs.
- Changes or findings, environment, checks actually performed, outcomes, and evidence locations.
- Defects, blockers, and the next concrete action.

Evidence must cover the actual candidate revision. After code changes, re-run affected checks; required checks must cover the resulting merged revision. Test infrastructure failures block verification. Never turn a skipped, flaky, unavailable, or unexecuted check into a pass.

## Continuation and task ownership

After implementation is authorized, checkpoint committed work and handoff records at task boundaries and before switching machines. A handoff identifies remote commit, branch, task and contract revision, completed/remaining work, migration version, checks/evidence, blockers, and the exact next action. Do not depend on an old chat session being available.

Recreate local databases from migrations and synthetic seeds. Supply secrets separately. Uncommitted files, unpushed commits, and local database volumes do not automatically move between computers.

For unattended execution, the planned remote coordinator owns durable task claims, leases, heartbeat expiry, bounded retries, budgets, and publication. Workers cannot push directly; a single publishing coordinator must reject stale results at the shared publishing boundary. A local pre-push lease check alone is insufficient. Prevent duplicate active ownership and record recovery events.

Local sleep/shutdown stops local execution. An independent always-on host is required to continue running. One host is not high availability. Implement and test this infrastructure only after it is authorized.

## Review and release boundaries

Use the gates in PLAN and criteria in TASKS. Do not weaken them to make a candidate pass. Ask only for a missing decision or authorization that is actually required; continue independent authorized work when possible.

Verifier acceptance establishes evidence, not permission to deploy. Production deployment, paid services, and external communications must stay within the user's explicit authorization. No such actions are part of the current planning publication.
