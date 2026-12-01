# Chat

Planning repository for a responsive chat application using Next.js/React, a separate Node.js backend, and PostgreSQL.

The owner authorized Phase 1 T01 and approved the MVP boundaries and staging target. Read the [T01 product contract](docs/contracts/T01.md) for the acceptance scenarios.

## Planning documents

- [Project plan](docs/PLAN.md): scope, database review, architecture, technology stack, acceptance gates, estimates, and cross-machine continuation.
- [Task checklist](docs/TASKS.md): dependencies, deliverables, and acceptance criteria. All implementation tasks are unverified.
- [Decision log](docs/DECISIONS.md): proposed defaults and decisions to resolve before their dependent work starts.
- [Agent instructions](AGENTS.md): shared operating rules and completion ownership.
- Role instructions: [planner](docs/agents/PLANNER.md), [implementer](docs/agents/IMPLEMENTER.md), and [verifier](docs/agents/VERIFIER.md).

Estimated effort is **195–300 engineering hours including contingency**, approximately **6–9 weeks at 35 productive hours/week**. This is a planning estimate, not measured agent runtime or a delivery commitment.

The [T02 schema contract](docs/contracts/T02.md) defines message ordering, group history and account deletion. The [T03 workflow](docs/contracts/T03.md) explains how the three roles submit, verify and resume work. Its [handoff record](docs/handoffs/T03.md) shows what another machine needs.
