# Decision log

Baseline: 2026-12-01. Publishing the plan does not approve its proposed product defaults or authorize application implementation.

Status values: `proposed`, `approved`, `deferred`, `superseded`. Record approver, date, rationale, and affected task contracts when a proposal is approved or changed. Keep unresolved decisions out of downstream implementation assumptions.

| ID | Decision | Proposed default | Status | Resolve before |
| --- | --- | --- | --- | --- |
| D01 | MVP and limits | Direct/private group text chat; ≤50 members/group; ≤4,000 characters/message; define Unicode counting semantics | proposed | T01 |
| D02 | History and membership | New members see from `joined_seq`; former members lose access; no rejoining in MVP; owner transfers before leaving | proposed | T02, T06 |
| D03 | Accounts | Better Auth email/password with verification, recovery, secure database sessions | proposed | T05 |
| D04 | Email delivery | Resend, verified sending domain, test delivery in development; no real email during tests | proposed | T05 |
| D05 | Initial architecture | Next.js/React + separate Fastify/Socket.IO API; same origin; PostgreSQL 18; Drizzle; TypeScript/pnpm | proposed | T04 |
| D06 | Performance contract | Staging p95 committed-send ack ≤500ms at 100 sockets/10 messages per second; record hardware, duration, dataset, and errors | proposed | T01; refine before T13 |
| D07 | Always-on execution | Independent Linux host with supervised coordinator, persistent workspaces, durable task claims, single publishing coordinator | proposed | T14 |
| D08 | Budget and publishing policy | Choose provider, service budget, AI runtime/spend limits, retry ceiling, credential scope, and later checkpoint/push authorization | proposed | T14; paid setup |
| D09 | Account deletion and retention | Decide anonymization/deletion, retained message history, session revocation, and foreign-key behavior | proposed | T02, T05 |
| D10 | Follow-up features | Attachments, editing/deletion, rejoining, typing, presence, notifications follow MVP; broader features separately estimated | deferred | Any scope expansion |
| D11 | Implementation authorization | User must explicitly request app implementation; current authorization covers planning Markdown and its commit/push only | deferred | Any application work |
| D12 | Branch policy | Initial documentation on `main`; task branches/PRs for app work; use latest `origin/dev` only if `dev` is adopted | proposed | T04 |

No remote host, paid provider, domain, credentials, CI, or agent runtime has been provisioned. Host/provider pricing and runtime availability must be checked when a provider is selected. Do not treat estimates as a service quote.

## Change record

- 2026-12-01: Saved the planning baseline, checklist, and agent instructions under the user's documentation-only publication request. No proposed product decision was marked approved; no application acceptance check ran.
