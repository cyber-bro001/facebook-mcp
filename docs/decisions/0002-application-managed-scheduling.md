# ADR 0002: Application-managed scheduled publishing

- **Status:** Accepted as product direction; provider behavior pending validation
- **Date:** 2026-12-05

## Context

Scheduling is a core product capability. The application must support a consistent scheduling workflow and retain control over drafts, edits, cancellations, retries and publication status. Depending entirely on a provider's native scheduling feature could create inconsistent behavior across future integrations.

## Decision

Facebook MCP owns the scheduling lifecycle. It persists scheduled posts and uses a background worker to trigger the existing publishing service when a post is due. The publishing service delegates provider-specific work to the Meta integration.

Meta's native scheduling capabilities may be evaluated as an implementation option, but they do not define the application's scheduling model.

## Consequences

- Scheduled posts must be persisted in a database.
- A worker must run independently of MCP client sessions.
- Scheduled media must be stored durably.
- Timezone interpretation must be explicit.
- Job claiming, retries, cancellation races and duplicate-publication risks must be handled.
- Scheduling state and provider publication state must be distinguishable.

## Reliability rules

- Persist UTC execution instants and retain the IANA timezone used to interpret the user's request.
- Use atomic worker claims and a bounded retry policy.
- Record every publication attempt and any provider post ID returned.
- Treat network timeouts after a publish request as an uncertain outcome, not automatically as proof that publishing failed.
- Do not promise exactly-once publishing without a provider-supported idempotency guarantee.
- Do not let the worker bypass the publishing service or call provider APIs directly.

## Initial implementation constraint

Start with a database-backed worker that claims due jobs safely. Introduce a dedicated queue system only when measured throughput or operational needs justify the added infrastructure.
