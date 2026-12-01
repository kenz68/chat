# Chat application delivery plan

Planning baseline: **2026-12-01**. Repository: [kenz68/chat](https://github.com/kenz68/chat).

Build a responsive web chat application using Next.js/React, a separate Node.js backend, and PostgreSQL. **Implementation is not authorized by this document.** The [T01 product contract](contracts/T01.md) records the approved MVP and performance criteria. Application acceptance checks await implementation.

Estimated effort: **195–300 engineering hours including contingency**, approximately **6–9 weeks at 35 productive hours/week**.

Related documents: [task checklist](TASKS.md), [decision log](DECISIONS.md), and [agent instructions](../AGENTS.md).

## Repository check

Read-only inspection on the planning date returned no remote branches or tags. The subsequent checkout for publishing these documents confirmed an empty repository. There was no existing application code to review.

The initial shell commands supplied in the planning conversation were not executed during the review. The later request explicitly authorized saving, committing, and pushing planning Markdown only. The local checkout and initial documentation commit serve that request.

After application implementation is authorized, use task branches and pull requests with required checks. Use separate working directories for concurrent agents. If the project later adopts `dev`, start new development branches from the latest `origin/dev`; do not assume `dev` already exists.

## Database design review

The supplied database article is a conceptual design, not an implementation-ready schema. Its users, conversations, memberships, messages, attachments, read progress, composite indexes, and cursor pagination provide useful foundations.

| Finding | Planned decision |
| --- | --- |
| Concurrent creation can produce duplicate direct chats | Store a canonical pair of distinct user IDs with a database uniqueness constraint. Concurrent requests return the same conversation; direct chats have exactly two participants. |
| `BIGSERIAL` does not establish commit order | Retain IDs as identifiers; add a conversation-local message sequence for history, reconnect, and read progress. |
| Membership key `(conversation_id, user_id)` retains only one join/leave interval | Exclude rejoining from MVP; introduce membership periods before allowing repeated joins. |
| A valid `sender_id` does not prove permission | Derive sender from session. Validate active membership; membership changes and sends acquire the same conversation lock. |
| Read state can reference another conversation or regress | Enforce membership and same-conversation references; validate visible boundaries and update monotonically. |
| Retry protection is described but absent from the example SQL | Enforce unique `(conversation_id, sender_id, client_message_id)`. Same key and payload returns the original row; different payload returns a conflict. |
| Unread counts lack complete semantics | Count visible messages after the watermark, excluding the user's own messages. Begin with query-derived counts. |
| Last-message summaries can diverge | Commit message, sequence, summary, and event-outbox row atomically. |
| Authentication and validation are incomplete | Add authentication tables, role/type constraints, text limits, and account lifecycle rules. |
| PostgreSQL integers can exceed JavaScript's safe range | Represent IDs and sequence values as decimal strings in HTTP and socket payloads. |

PostgreSQL sequence allocation is visible independently of transaction commit and is not rolled back. A sequence-generated ID therefore should not be treated as a committed conversation ordering guarantee. [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

### Proposed schema and transaction boundaries

MVP tables cover authentication, user profiles, conversations, canonical direct-chat identity, conversation members, messages, conversation read states, and an event outbox. Reuse the authentication library's schema conventions rather than inventing conflicting credential tables.

For a new message, lock the conversation row, validate session-derived sender membership, resolve the idempotency key, allocate the next conversation sequence, insert the message, update the latest-message summary, and insert an outbox event in one transaction. A duplicate key must not create an extra visible message. Acknowledgement follows commit.

Use a unique `(conversation_id, seq)` key and matching cursor index. Validate read-state references against the same conversation and membership; never accept a cursor beyond the caller's visible committed boundary. Initialize a new member's read watermark just before their first visible sequence. Apply the same visibility rule to history, catch-up, unread calculation, conversation previews, and event delivery. A global latest-message summary must not expose a pre-join message to a new member; return an empty preview when no message is visible.

Approved history policy: `joined_seq` is the first visible sequence, assigned as the next conversation sequence while holding the conversation lock. New members cannot read earlier history. Former members lose access. Owners transfer ownership before leaving; rejoining is deferred.

Define role/type checks, nonempty text validation, username normalization, foreign-key lifecycle behavior, and indexes before migrations. Account deletion removes access and profile data and preserves messages labeled “Deleted user”. The [T02 schema contract](contracts/T02.md) defines the keys, ownership checks and deletion transaction.

Defer attachment tables, per-message read receipts, unread counters, partitioning, and per-user denormalized conversation summaries until a feature or measured workload justifies them. The conversation-list query still needs measurement: a membership index alone does not guarantee efficient ordering by last activity across a user's conversations.

## Anthropic article review

The article supports separate planning, generation, and evaluation roles; testable sprint contracts before implementation; interaction with the running application; and structured context handoffs. It also recommends adapting harness complexity to observed model limitations. Its experimental run times and costs are not estimates for this project. [Anthropic harness-design article](https://www.anthropic.com/research/harness-design-long-running-apps)

Apply those ideas through small tasks, independent verification, recorded evidence, and durable checkpoints. Prefer objective acceptance checks over subjective scores. No agent runtime or orchestration service exists yet.

## MVP scope

- Registration, email verification, sign-in, sign-out, and password recovery.
- Profiles and bounded username search.
- Direct chats and private groups with owner/member permissions.
- Persisted text messages, cursor history, and reconnect catch-up.
- Last-read progress and unread badges.
- Pending, failed, retry, loading, empty, and connection states.
- Responsive layouts, keyboard access, operational logs, and backup recovery.

Approved limits are **50 active members per group**, including its owner, and **4,000 extended grapheme clusters per message**. The [T01 contract](contracts/T01.md) gives boundary examples.

Follow-up scope: attachments, editing/deletion, rejoining, typing indicators, presence, and notifications. Audio/video, public communities, end-to-end encryption, and multi-region operation require separate scope and estimates. HTTPS and authorized database access are still MVP requirements.

Product defaults remain proposals until recorded as approved in [DECISIONS](DECISIONS.md).

## Technology stack

| Area | Proposed technology |
| --- | --- |
| Language and repository | TypeScript; pnpm workspaces |
| Frontend | Next.js App Router, React, Tailwind CSS |
| Client data | TanStack Query; local React state for UI |
| Backend | Node.js LTS, Fastify |
| Realtime | Socket.IO |
| Contracts | Shared Zod schemas; documented HTTP and event contracts |
| Database | PostgreSQL 18 baseline; Drizzle ORM/migrations and `pg` |
| Authentication | Better Auth, database-backed sessions, secure cookies |
| Account email | Resend; local/test email capture |
| Testing | Vitest, real-PostgreSQL integration tests, Playwright, axe |
| Performance testing | k6 |
| Logs | Pino structured logs and request IDs |
| Environment | Docker and Docker Compose |
| Delivery | GitHub pull requests and GitHub Actions |
| Hosting baseline | Linux host, containers, Caddy HTTPS proxy |
| Agent execution | Codex SDK or noninteractive CLI, small Node.js coordinator, systemd supervision |

Pin compatible package versions, images, and lockfiles during foundation work; PostgreSQL 18 is a proposed baseline, not a claim that it is the newest release. Use a supported Node.js LTS version. Redis is deferred until multiple backend instances or measured needs justify it. Private object storage belongs to the attachment phase.

Next.js supports Node.js and Docker deployment. Better Auth documents Fastify integration and email/password authentication. Resend requires an API key and verified sending domain. These are documentation checks, not project integration tests. [Next.js deployment](https://nextjs.org/docs/app/getting-started/deploying), [Better Auth Fastify](https://better-auth.com/docs/integrations/fastify), [authentication](https://better-auth.com/docs/authentication/email-password), [Resend prerequisites](https://resend.com/docs/send-with-nodejs), [Node.js releases](https://nodejs.org/en/about/previous-releases)

### Proposed repository structure

- `apps/web`: Next.js interface.
- `apps/api`: authentication, authorization, HTTP APIs, realtime, and supervised outbox processing.
- `packages/contracts`: shared request, response, and event definitions.
- `packages/db`: schema, migrations, and database access.
- `docs`: decisions, task contracts, setup, and continuation instructions.

Only documentation exists now; these application directories are planned.

### Application architecture

Expose web and backend through one public HTTPS origin. The API owns authentication and business rules. Authorize both the socket handshake and each protected action; existing sockets must lose access after session revocation or membership removal. Validate payloads, origins, size limits, and rate limits; do not trust client-provided sender identity.

A successful send acknowledgement means the database transaction committed. A supervised outbox processor publishes committed events and retries failures. Check recipient authorization and event visibility at dispatch so queued pre-join events cannot reach new members and queued events cannot be delivered after access is revoked. Clients deduplicate repeated events and fetch missed messages after reconnecting. Buffer or reconcile out-of-order events through committed history.

Socket.IO defaults to at-most-once delivery, so the application must supply durable catch-up. [Socket.IO delivery guarantees](https://socket.io/docs/v4/delivery-guarantees/)

## Three independent agents

| Agent | Owns | Report |
| --- | --- | --- |
| Planner | Scope, dependencies, decisions, acceptance contracts | Ready tasks, changed decisions, blockers |
| Implementer | One claimed task, implementation, candidate submission | Commit, changes, checks, limitations |
| Verifier | Independent checks against the agreed contract | Evidence, defects, pass/fail verdict |

Each role uses its own context and working directory. They may work concurrently where dependencies permit. Implementation requires a ready contract; verification requires a candidate revision. The implementer and verifier agree on observable criteria before coding; the planner resolves scope disputes.

Task flow: `planned → ready → implementing → ready_for_verification → verified`. Failed verification returns to implementation with reproducible feedback. Missing prerequisites become `blocked`. Only the verifier marks work verified and checks the task box.

Reports record task/criteria IDs, contract revision, exact commit, environment, actual checks, outcomes, evidence, defects, and next action. Changes invalidate affected evidence; checks must cover the resulting merged revision. No agent may weaken criteria to pass a candidate.

Each agent reports separately through labeled task records and review summaries. No external messaging or automatic release is assumed. See [shared instructions](../AGENTS.md) and the [planner](agents/PLANNER.md), [implementer](agents/IMPLEMENTER.md), and [verifier](agents/VERIFIER.md) instructions.

## Acceptance gates

All gates are **planned and untested**.

| Gate | Required evidence |
| --- | --- |
| G0 — Product and schema | Resolve history/membership, authentication, limits, lifecycle, and scope. Review invariants and dependencies. |
| G1 — Reproducible foundation | Clean-machine startup, empty-database migrations, synthetic seed, build, and CI. |
| G2 — Accounts and access | Registration, verification, recovery, login/logout; deny unauthorized reads, sends, room joins, and read updates; revoke existing sockets. |
| G3 — Database concurrency | Concurrent direct-chat creation produces one chat; 100 concurrent sends/retries preserve one row per client key and stable order; invalid references/roles fail. |
| G4 — Messaging recovery | Kill API after commit before acknowledgement; retry returns original message. Outbox retries and reconnect recover authorized messages without duplicate UI rows. |
| G5 — History and reads | Paginate 50-message pages during concurrent and delayed transactions without skipping existing history. Read progress never regresses; unread counts match a reference calculation. |
| G6 — User experience | Two independent browser sessions complete direct/group flows; 360px and desktop layouts; keyboard, focus, labels, error/retry states; no serious/critical automated accessibility findings. |
| G7 — Performance | Record dataset, environment and indexed cursor queries. Run the [approved T01 staging workload](contracts/T01.md#staging-performance-gate-for-t13-g7) and meet its latency, failure and durability thresholds. |
| G8 — Continuation and release readiness | Machine-B resume, worker interruption/reclaim, backup restoration, staging health checks, and rollback evidence. |

Security, functionality, or data-integrity failures block acceptance. Unavailable or broken test infrastructure blocks verification and never constitutes a pass. Gate details are decomposed in [TASKS](TASKS.md).

## Durable cross-machine continuation

### Resume saved work elsewhere

After implementation is authorized, version task contracts, decisions, setup instructions, migrations, lockfiles, and handoffs. Each checkpoint records task, branch, remote commit, contract revision, completed/remaining work, migration version, checks/evidence, blockers, and exact next action.

Retain large reports in CI artifacts. Supply secrets separately. Recreate development databases from migrations and synthetic seeds. Uncommitted edits, unpushed commits, and local database volumes do not travel through Git. Verify reproducible setup on both macOS and Windows using portable scripts and containers.

### Continue while the current PC sleeps or shuts down

Use an independent always-on Linux host running a supervised coordinator and separate role processes. Plan persistent workspaces, a durable task store separate from application data, heartbeat leases, expiry/reclaim, bounded retries, budgets, logs, and checkpoints.

Workers cannot push directly. A single publishing coordinator rejects stale results at the shared publication boundary using task ownership/fencing information. A worker's local lease check before pushing is insufficient. Demonstrate interruption/recovery without duplicate ownership.

Codex supplies noninteractive execution and SDK integration options; the coordinator and recovery/reporting policy still need to be built and validated. [Codex integration options](https://developers.openai.com/blog/codex-as-a-platform)

Locking may leave local work running if the computer remains awake. Sleeping/shutting down stops local workers. An independent host permits continued execution; checkpoints permit later recovery. A single host does not provide high availability or guarantee recovery of uncommitted work.

Use GitHub Actions for bounded checks, not an indefinite worker session. [GitHub Actions limits](https://docs.github.com/en/actions/reference/limits)

No host, scheduler, automation, credentials, or services have been configured by this planning work.

## Relevant skills

| Skill | Purpose |
| --- | --- |
| Available in the planning environment: `technical-writing` | Requirements, architecture decisions, contracts, setup, and handoffs |
| Available: `dev-task-workflow` | Branch/task discipline if the project adopts `dev` |
| Available: `skill-creator` | Reusable project workflows after validation |
| Candidate: Vercel `react-best-practices` | Next.js/React implementation and performance review |
| Candidate: Vercel `web-design-guidelines` | UI, accessibility, and usability review |

The Vercel candidates are published in [Vercel agent skills](https://github.com/vercel-labs/agent-skills) and have not been installed. Availability on the original planning machine does not imply installation on another host. Review and pin chosen skill sources during authorized setup.

Start with the role instructions in this repository. Add skills when recurring work demonstrates a need. Browser automation and integration tests require actual tools and evidence; skills do not replace them.

## Delivery sequence and estimates

Estimates include implementation, review, and correction cycles.

| Phase | Depends on | Hours |
| --- | --- | ---: |
| Product contracts, architecture, schema, agent rules | Product decisions | 12–20 |
| Repository, environment, CI, accounts/authentication | Approved contracts | 24–36 |
| Conversations and membership | Foundation | 20–30 |
| Messaging, ordering, outbox, recovery | Membership rules | 32–48 |
| Chat UI, history, read progress | Stable contracts/APIs | 28–42 |
| Hardening, staging, backup, continuation drills | Integrated MVP | 24–40 |
| Unattended runner and recovery orchestration | Execution-host decision | 16–24 |
| **Subtotal** | | **156–240** |
| **Including 25% contingency** | | **195–300** |

Plan **6–9 weeks at 35 productive hours/week**, or **13–20 weeks at 15 hours/week**. Three agents do not imply a threefold speedup because decisions, integration, and verification create dependencies.

Attachments, editing, and deletion add approximately **24–48 hours**, depending on behavior and security requirements. AI usage, hosting, email, and storage need a separate budget after providers and execution limits are selected. Re-estimate after foundation and the first verified messaging slice.

## Remaining decisions

T01 settles MVP scope, group and message limits, and the staging performance target. T02 settles membership history and account retention. Remaining decisions include account email and the remote host and budget. See the [decision log](DECISIONS.md) for the affected tasks.
