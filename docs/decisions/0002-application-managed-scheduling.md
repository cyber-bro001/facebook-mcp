# ADR 0002: Provider-native scheduling with a normalized application lifecycle

- **Status:** Accepted
- **Date:** 2026-12-05

## Context

Scheduling is a core product capability. The application needs a consistent lifecycle for drafts, scheduled posts, edits, cancellations and publication status across providers.

The initial integration is Facebook Pages. Current Meta Graph API documentation describes native Page post scheduling through the Page Feed publishing endpoint. A scheduled post can be created by supplying `published=false` and `scheduled_publish_time`; the documented scheduling window is 10 minutes to 75 days from the API request. Meta also exposes a Page `scheduled_posts` edge for reading scheduled posts. The Page scheduled-posts edge is read-only; scheduling is created through the Page publishing endpoint.

## Decision

Facebook MCP owns the provider-neutral scheduling record and user-facing lifecycle, but it will use Meta's native scheduling capability for Facebook Page posts.

The scheduling service will:
1. Validate content, Page authorization, media and requested time.
2. Persist a local scheduled-post record.
3. Ask the Meta integration to create the native scheduled Page post.
4. Store the returned provider post ID and provider state.
5. Return a normalized scheduled-post response.

Edits and cancellations will be implemented only after verifying the corresponding Meta Page Post update/delete semantics and permissions for scheduled posts. The application must not imply that an operation succeeded until Meta confirms it.

For future providers without native scheduling, the same application-level interface may use a durable database-backed worker to publish at the due time. Provider capability is selected behind the provider adapter; MCP tools and the scheduling service remain provider-neutral.

## Consequences

- PostgreSQL remains the source of truth for the application's ownership, local schedule metadata, drafts and audit history.
- Meta is the execution authority for Facebook-native scheduled publication.
- Local records must store the provider post ID and provider scheduling state.
- The application needs reconciliation to detect posts published, cancelled or otherwise changed outside the application.
- The scheduling service must enforce Meta's documented scheduling window and provider-specific constraints.
- A local worker is not required to wake up and publish Facebook posts at their scheduled time.
- Durable media and timezone handling remain application responsibilities.
- Other providers may use a worker when native scheduling is unavailable.

## Time handling

Interpret user-entered local time using an explicit IANA timezone. Persist the resulting UTC instant and retain the IANA timezone for display and later edits. Reject ambiguous or nonexistent local times unless the user resolves the ambiguity.

## Reliability rules

- Persist the local scheduled-post record and provider result.
- Record provider post IDs and each create/update/cancel attempt.
- Treat timeouts after a provider request as uncertain outcomes; reconcile before retrying to avoid duplicate posts.
- Do not claim exactly-once execution unless the provider offers a suitable idempotency guarantee.
- Retry only transient failures and only after checking whether the provider accepted the original request.
- Do not let workers call provider APIs directly; they must delegate through application services.

## Initial Facebook constraints

The current Meta documentation lists the Page Feed edge as supporting Page publishing with a Page access token and permissions including `pages_manage_posts`, `pages_read_engagement` and `pages_show_list`, subject to the user's Page task (such as `CREATE_CONTENT`). Scheduled Page posts can be read from `/{page-id}/scheduled_posts` using a Page access token. The precise permission set and update/cancel behavior must be confirmed against the app's selected Graph API version and Meta app review state before production release.
