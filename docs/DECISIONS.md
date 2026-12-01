# Decision log

Baseline: 2026-12-01. Publishing the plan does not approve its proposed product defaults or authorize application implementation.

Product decisions use `proposed`, `approved`, `deferred` or `superseded`. An `adopted` technical decision records the project team’s implementation baseline. Record approver, date, rationale, and affected task contracts when a proposal is approved or changed. Keep unresolved decisions out of downstream implementation assumptions.

| ID | Decision | Proposed default | Status | Resolve before |
| --- | --- | --- | --- | --- |
| D01 | MVP and limits | Direct/private group text chat; ≤50 active members including the owner and ≤4,000 extended grapheme clusters per message | approved | T01 |
| D02 | History and membership | New members see from `joined_seq`; former members lose access; no rejoining in MVP; owner transfers before leaving a group with others | approved | T02, T06 |
| D03 | Accounts | Better Auth email/password with verification, recovery, secure database sessions | proposed | T05 |
| D04 | Email delivery | Resend, verified sending domain, test delivery in development; no real email during tests | proposed | T05 |
| D05 | Initial architecture | Next.js/React + separate Fastify/Socket.IO API; same origin; PostgreSQL 18; Drizzle; TypeScript/pnpm | adopted | T02, T04 |
| D06 | Performance contract | 100 connected users, 10 sends/s total for 10 minutes, ≥95% acknowledged within 500 ms, ≤0.1% failed attempts, zero lost acknowledged messages | approved | T01; refine before T13 |
| D07 | Always-on execution | Independent Linux host with supervised coordinator, persistent workspaces, durable task claims, single publishing coordinator | proposed | T14 |
| D08 | Budget and publishing policy | Choose provider, service budget, AI runtime/spend limits, retry ceiling, credential scope, and later checkpoint/push authorization | proposed | T14; paid setup |
| D09 | Account deletion and retention | Remove sign-in data and profile, revoke sessions and retain sent text under “Deleted user” | approved | T02, T05 |
| D10 | Follow-up features | Attachments, editing/deletion, rejoining, typing, presence, notifications follow MVP; broader features separately estimated | deferred | Any scope expansion |
| D11 | Implementation authorization | Owner requested T01 and T02, their merges into main, and Phase 1 T03 | approved | Any application work |
| D12 | Branch policy | Initial documentation on `main`; task branches/PRs for app work; use latest `origin/dev` only if `dev` is adopted | proposed | T04 |

No remote host, paid provider, domain, credentials, CI, or agent runtime has been provisioned. Host/provider pricing and runtime availability must be checked when a provider is selected. Do not treat estimates as a service quote.

## Change record

- 2026-12-01: Saved the planning baseline, checklist, and agent instructions under the user's documentation-only publication request. No proposed product decision was marked approved; no application acceptance check ran.

- 2026-12-01 · Project owner authorized Phase 1 T01 and selected “Approve this MVP and its limits” and “Approve this staging target.” D01 and D06 are approved. D10 records the agreed deferrals. The account journey is in scope while D03/D04 provider choices remain proposed. The limits and workload give T06, T07, T11 and T13 reproducible boundaries. See the [T01 contract](contracts/T01.md).

- 2026-12-01 · For T02 the owner selected “Only messages sent from joining onward” (D02) and “Keep sent messages labeled ‘Deleted user’” (D09), including loss of access on leaving and removal of sign-in data and profile on deletion. The planner adopted the previously proposed D05 stack for the schema design. T04 pins versions and T05 confirms the auth provider. T02 documents the concurrency and lifecycle implications in the [schema contract](contracts/T02.md).

- 2026-12-01 · The owner requested the T02 merge and the T03 workflow contract. D11 covers these steps. D07 and D08 remain proposed for T14. [T03 contract](contracts/T03.md)
