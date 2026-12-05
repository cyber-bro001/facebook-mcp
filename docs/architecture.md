# Facebook MCP — Architecture

**Status:** Initial architecture baseline  
**Branch:** `dev`  
**Last updated:** 2026-12-05

## 1. Purpose

Facebook MCP exposes Facebook Page management capabilities to MCP-compatible AI clients. The first integration is Meta's official Graph API, with Odd Signal as the first connected Page. The system is designed for multiple independent users and multiple connected Pages from the beginning.

The MCP server is an interface to the application. It is not the business-logic layer and does not itself publish or schedule content.

## 2. Initial product scope

### Initial capabilities
- Connect a user's Meta account through OAuth.
- Discover Pages the connected account is authorized to manage.
- Publish text posts immediately.
- Publish image posts.
- Create, list, edit, reschedule and cancel scheduled posts.
- Save and manage drafts.
- Retrieve Page comments and reply to comments.
- Report post and scheduled-job status.

### Later capabilities
- Page analytics and insights.
- Multiple social networks and provider integrations.
- Recurring schedules and content calendars.
- Advanced media workflows and content recommendations.

Personal-profile publishing is not part of the initial scope. The initial target is Facebook Pages through supported Meta APIs and permissions.

## 3. Architectural principles

1. **Separation of concerns:** MCP protocol handling, tool schemas, business services, provider API access, authentication, persistence and background processing remain distinct.
2. **Tenant isolation:** Every user-owned resource is scoped to an application user. A request must never access another user's Pages, tokens, drafts or scheduled posts.
3. **Provider isolation:** Meta-specific API details stay behind a provider integration boundary.
4. **Durable scheduling:** A scheduled job must survive process restarts and deployments.
5. **Explicit state transitions:** Publishing and scheduling use persisted states and auditable attempts.
6. **Secure credentials:** OAuth tokens are treated as secrets, encrypted at rest and never returned through MCP tools or logs.
7. **Testability:** Business logic should be testable without live Meta API calls.
8. **Incremental delivery:** Implement and verify one milestone at a time. Do not add infrastructure without a demonstrated requirement.

## 4. Logical components

### MCP server
Owns MCP initialization, transport, tool registration, request context and protocol-level error mapping. It delegates work to application services.

### MCP tools
Define the AI-facing operations and their input/output contracts. Tool handlers perform input validation and call services; they do not contain Graph API request logic.

### Application services
Coordinate use cases such as publishing, scheduling, comments, Page discovery and draft management. Services enforce application rules and authorization.

### Meta integration
Owns HTTP communication with the Graph API, endpoint construction, provider response parsing, pagination and provider-specific error mapping. It must not contain MCP protocol code.

### Authentication
Owns OAuth initiation and callback handling, state/CSRF validation, token exchange, token refresh or reauthorization handling where supported, token encryption and revocation/disconnection.

### Persistence
Stores application users, provider connections, Page grants, media metadata, drafts, scheduled posts, publication records and audit information.

### Scheduling orchestration
Owns the provider-neutral scheduling record and lifecycle. It delegates schedule creation, update and cancellation to the selected provider adapter when that provider offers native scheduling. For providers without native scheduling, a database-backed worker may invoke the publishing service at the due time.

### Background worker
Not required to publish Facebook-native scheduled posts. It may be used for reconciliation, status synchronization, cleanup and for providers that lack native scheduling. It must not call provider APIs directly; it delegates through application services.

### Configuration
Loads and validates environment-specific configuration. Secrets are never committed to the repository.

## 5. Conceptual request flows

### Immediate publishing
1. MCP client invokes a publishing tool.
2. Tool validates the request and delegates to the publishing service.
3. Service verifies the application user can publish to the selected Page.
4. Service resolves the user's Meta connection and Page authorization.
5. Meta integration submits the publishing request.
6. Service persists the result and returns a safe, structured response.

### Scheduled publishing
1. MCP client invokes `schedule_post`.
2. Scheduling service validates the Page, content, media and requested time.
3. The requested local time is resolved using an explicit IANA timezone and stored as a UTC instant, with the timezone retained for display and editing.
4. A durable scheduled-post record is created.
5. Worker claims due records using a concurrency-safe database operation.
6. Worker invokes the publishing service.
7. Publishing service calls the Meta integration.
8. Result and attempt history are persisted. Temporary failures may be retried according to policy; permanent failures are surfaced.

## 6. Multi-user data model

The initial logical entities are:

- **ApplicationUser:** A person using the MCP application.
- **ProviderConnection:** A user's connection to a provider account, including encrypted credential references and connection status.
- **Page:** A provider Page discovered through a connection.
- **UserPageGrant:** The relationship and granted capabilities between an application user and a Page.
- **MediaAsset:** Durable metadata and storage reference for uploaded media.
- **Draft:** Unpublished content owned by a user and associated with a target Page.
- **ScheduledPost:** A planned publication with owner, Page, content/media references, scheduled UTC instant, display timezone and lifecycle state.
- **Publication:** The result of an attempt to publish content.
- **PublicationAttempt:** An auditable record of each attempt, including timestamps and normalized failure details.

Provider IDs must be stored alongside an explicit provider identifier. Do not assume that a Meta user ID, Page ID, Telegram ID or future provider ID is a global application user ID.

A user may connect more than one provider account. A Page may be visible to more than one application user only where the product's sharing/authorization model explicitly permits it. Access must be checked on every operation.

## 7. Scheduling reliability requirements

- Scheduled jobs are stored in the database, not only in process memory.
- All stored execution times are UTC instants; IANA timezone identifiers are retained for user intent and display.
- Provider-native scheduled posts are persisted locally with their provider post IDs and provider scheduling status.
- Local schedule creation, update and cancellation must be reconciled with provider responses.
- A job has a stable internal ID and an idempotency strategy for all non-native worker execution.
- The system records attempt history and provider publication IDs.
- Temporary failures can be retried with bounded backoff; permanent validation, permission and unsupported-operation failures are not blindly retried.
- For worker-managed providers, claims must be atomic and concurrency-safe, and interrupted work must recover safely.
- The system must explicitly handle uncertain outcomes where the provider may have accepted a request but the response was lost. Do not claim exactly-once delivery unless the provider offers a suitable idempotency mechanism.
- Media required for a future post must be stored durably and remain accessible to the worker; temporary local upload paths are insufficient.

## 8. Security and privacy requirements

- OAuth uses a validated state value and secure callback handling.
- Access tokens and refresh credentials, where applicable, are encrypted at rest.
- Tokens, authorization headers, client secrets and callback codes are redacted from logs.
- User and Page authorization is checked at the service boundary, not trusted from tool input alone.
- Database queries and mutations are tenant-scoped.
- Webhook and OAuth endpoints are validated against forgery and replay where applicable.
- Disconnecting a provider invalidates local access and removes or securely retires stored credentials.
- Production secrets are supplied through the deployment environment or a secret manager, never source control.

## 9. Initial technology direction

These are the current recommended defaults, subject to validation during the foundation milestone:

| Concern | Recommended direction |
|---|---|
| Language | Python |
| MCP implementation | Official Python MCP SDK |
| MCP transport | Streamable HTTP for remote clients |
| Database | PostgreSQL |
| Database access | A migration-backed Python persistence layer |
| Scheduling | Application-managed, database-backed worker |
| Provider API | Official Meta Graph API over HTTPS |
| Authentication | Meta OAuth |
| Tests | Unit tests, mocked provider tests and selected integration tests |

Start with a single application process. Use Meta's native Page scheduling for Facebook posts, with local persistence and reconciliation. Add a separately runnable worker only for reconciliation or providers that require application-managed execution. Avoid Redis, Celery or other queue infrastructure until workload or operational requirements justify it.

## 10. Open questions to resolve before implementation

1. Exact MCP client deployment and connection requirements.
2. Hosting target and whether the MCP server will be publicly reachable.
3. Meta app mode, review requirements, exact permissions and supported Graph API version.
4. Durable media storage provider and upload lifecycle.
5. Database hosting and migration tool.
6. Token encryption key management and production secret storage.
7. Retry limits, backoff policy and handling of uncertain publication outcomes.
8. Whether multiple application users can share management access to the same Page in the first release.

These questions must be resolved or explicitly deferred before the relevant milestone. Provider-specific behavior must be checked against current Meta documentation before implementation.
