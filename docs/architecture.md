# Social Platform MCP — Architecture

**Status:** Initial architecture baseline  
**Branch:** `dev`  
**Last updated:** 2026-12-05

## 1. Product purpose

This project is a platform-agnostic social media management product. It provides a common application layer for connecting social networks, managing publishing workflows, scheduling content, handling engagement and later analyzing performance.

MCP is the first interface through which AI clients will use the product. It is not the product's domain model and must not dictate provider-specific behavior. A web application or other interfaces may be added later without rewriting the core application services.

Meta/Facebook is the first supported provider, not the product boundary. Odd Signal is an initial pilot Page only. Neither should appear as a special case in the domain model or application logic.

The product is intended for independent customers. Customer onboarding, authorization, data isolation, privacy, reliability and maintainability must be designed accordingly.

## 2. Product scope and platform strategy

### Initial provider
- Meta / Facebook Pages through the official Graph API.

### Initial cross-platform capabilities
The first release should establish provider-neutral application concepts for:
- Connecting and disconnecting social accounts.
- Discovering provider-managed publishing destinations (Pages, profiles, channels or accounts, according to provider support).
- Publishing supported text and media content.
- Draft management.
- Scheduling, listing, editing, rescheduling and cancelling posts where provider capabilities permit.
- Retrieving and responding to engagement where provider permissions and APIs permit.
- Tracking publication state and errors.

The actual set of operations exposed for a connected destination is determined by provider capabilities and permissions. Do not imply that every platform supports every feature or media format.

### Later product capabilities
- Additional providers such as Instagram, LinkedIn, X, TikTok and others, subject to their APIs, policies and access requirements.
- Analytics and insights.
- Recurring schedules and content calendars.
- Team collaboration and approval workflows.
- Advanced media workflows and content recommendations.
- Additional product interfaces beyond MCP.

Personal-profile or account publishing must only be implemented where a provider's official API explicitly supports it.

## 3. Product principles

1. **Independent customers:** Support multiple unrelated customers without shared credentials, data or operational assumptions.
2. **Provider neutrality:** Core workflows use normalized application concepts. Provider-specific behavior is isolated behind adapters.
3. **Capability-aware behavior:** The product checks provider, account and permission capabilities before offering an operation.
4. **Customer onboarding:** Connecting a social account and selecting authorized destinations must be a repeatable customer flow, not developer-only setup.
5. **Least privilege:** Request and retain only provider permissions required for enabled features.
6. **Customer data boundaries:** Customer content, media, connections, schedules and activity are isolated and governed by documented retention, export and deletion policies.
7. **Operational quality:** Plan for observability, support diagnostics, safe retries, migrations, backups and service health.
8. **Commercial readiness without premature billing:** Keep account, plan/entitlement and usage concepts separable from core publishing logic. Do not implement payments until product packaging is decided.

## 4. Architectural principles

1. **Domain before provider:** Application services must not use Meta-specific IDs, request parameters, response shapes or terminology as universal domain concepts.
2. **Separation of concerns:** Interfaces, tool schemas, application services, provider adapters, authentication, persistence and background processing remain distinct.
3. **Tenant isolation:** Every customer-owned resource is scoped to a workspace. A request must never access another workspace's connections, destinations, media, drafts or posts.
4. **Provider isolation:** Each provider integration implements a defined adapter contract and maps provider-specific behavior into normalized domain results.
5. **Capability-driven UX/API:** Tools and interfaces must communicate unsupported operations, constraints and required permissions accurately.
6. **Durable workflows:** Scheduling, publishing attempts and provider state survive process restarts.
7. **Explicit state transitions:** Publishing and scheduling use persisted states and auditable attempts.
8. **Secure credentials:** Provider credentials are encrypted at rest and never returned through MCP tools or logs.
9. **Testability:** Core services are testable without live provider API calls.
10. **Incremental delivery:** Implement and verify one milestone at a time. Avoid unnecessary infrastructure.

## 5. Logical components

### Product interfaces
MCP is the initial interface. Future interfaces may include a web dashboard, mobile client or other API clients. Interfaces invoke application services and do not contain business rules.

### MCP server and tools
Own MCP initialization, transport, tool registration, request context, schemas and protocol-level error mapping. Tool handlers validate input and delegate to application services. They do not contain provider API logic.

### Core domain and application services
Own provider-neutral concepts and workflows: workspace management, connected accounts, publishing destinations, content, media, drafts, scheduling, publication history and engagement. Services enforce business rules and authorization.

### Provider adapter contract
Defines the provider-neutral operations and normalized result/error types used by application services. It also exposes provider capabilities and constraints for a connected account or destination. The contract must not assume all providers implement all operations.

### Provider integrations
Each provider adapter owns its API communication, OAuth-specific details, endpoint construction, pagination, provider response parsing, rate-limit handling and mapping of provider errors. The first adapter is Meta. Future adapters must not require rewriting the core domain or MCP tools.

### Authentication and connection management
Own provider authorization flows, OAuth state validation, token exchange, credential encryption, token lifecycle, scopes/permissions and connection revocation. Provider credentials are associated with a workspace connection.

### Persistence
Stores application users, workspaces, memberships, provider connections, destinations, capability snapshots, media metadata, drafts, scheduled posts, publication records and audit information.

### Scheduling orchestration
Owns the provider-neutral schedule record and lifecycle. It delegates schedule creation, update and cancellation to a provider adapter when native scheduling is supported. For providers without native scheduling, a database-backed worker may invoke the publishing service at the due time.

### Background worker
Supports provider reconciliation, status synchronization, cleanup and worker-managed scheduling for providers without native scheduling. It delegates through application services and never calls provider APIs directly.

### Configuration and operations
Loads validated environment configuration and provides logging, metrics, health checks, migrations and operational controls. Secrets are never committed to source control.

## 6. Provider adapter and capability model

The core should define normalized concepts such as:
- `Provider`: a supported social network.
- `ProviderConnection`: a workspace's authorized connection to a provider identity.
- `PublishingDestination`: a provider-managed destination where content may be published.
- `DestinationCapability`: an operation or content capability currently available for a destination.
- `ContentDraft`: normalized content and media references before publication.
- `ScheduledPost`: a planned publication with provider-neutral state and provider-specific execution metadata.
- `Publication`: a normalized record of a provider publication.
- `EngagementItem`: a normalized comment or other supported interaction.

Provider IDs are stored together with the provider key and owning connection/destination. Do not treat a Meta Page ID, Instagram account ID, LinkedIn organization ID or future provider ID as a universal application ID.

A capability model should answer questions such as:
- Can this destination publish text?
- Which media types and combinations are supported?
- Does the provider support native scheduling?
- What scheduling window and timezone constraints apply?
- Can scheduled posts be edited or cancelled?
- Can comments be read or replied to?
- Which permissions and account roles are required?

Capabilities may vary by provider, API version, account type, destination and granted permissions. They must not be hard-coded as global truths.

## 7. Multi-customer data model

The initial logical entities are:

- **ApplicationUser:** A person with a product login.
- **Workspace:** A customer's isolated account space.
- **WorkspaceMembership:** Associates users with workspaces and roles.
- **ProviderConnection:** A workspace's authorized connection to a provider account, including encrypted credential references and connection status.
- **PublishingDestination:** A Page, channel, profile or organization supported by a provider, represented through a normalized type plus provider-specific metadata.
- **DestinationGrant:** The workspace's authorization to operate on a destination and its granted capabilities.
- **MediaAsset:** Durable metadata and storage reference for uploaded media.
- **ContentDraft:** Unpublished content owned by a workspace and associated with one or more target destinations.
- **ScheduledPost:** A planned publication owned by a workspace, with target destination, content/media references, scheduled UTC instant, display timezone and lifecycle state.
- **Publication:** The result of a provider publication.
- **PublicationAttempt:** An auditable record of each attempt, timestamps and normalized failure details.
- **EngagementItem:** A normalized comment or other supported interaction.

A workspace may connect multiple provider accounts and destinations. A workspace may have multiple members. Sharing a destination across workspaces is allowed only through an explicit authorization model. Every operation checks both workspace membership and provider destination authorization. Workspace is the tenant boundary.

## 8. Request flows

### Immediate publishing
1. Interface invokes a normalized publishing operation for one or more destinations.
2. Application service verifies workspace membership, destination grants and provider capabilities.
3. Service validates the content against each destination's supported formats and constraints.
4. Service resolves the appropriate provider adapter and connection credentials.
5. Adapter submits the provider-specific request.
6. Service persists normalized publication results and returns destination-specific outcomes.

A multi-destination request must report per-destination success or failure. Do not imply atomic cross-platform publishing; providers cannot generally participate in one distributed transaction.

### Scheduled publishing
1. Interface invokes the scheduling operation.
2. Scheduling service validates workspace ownership, destination grants, content, media and requested time.
3. Requested local time is resolved using an explicit IANA timezone and stored as a UTC instant, retaining the timezone for display and editing.
4. A durable normalized schedule record is created.
5. For a provider with native scheduling, its adapter creates the provider-side scheduled post and returns the provider ID and state.
6. For a provider without native scheduling, a worker claims the due record safely and invokes the publishing service.
7. Provider result and attempt history are persisted. Temporary failures may be retried according to provider-specific policy; permanent failures are surfaced.

## 9. Scheduling and publishing reliability

- Scheduled records are persisted in the database, not process memory.
- Store UTC execution instants and retain IANA timezone identifiers.
- Store provider post IDs and provider scheduling state where native scheduling is used.
- Reconcile local state with provider state when needed.
- Worker-managed jobs require atomic claims and concurrency safety.
- Record attempts and normalized provider errors.
- Retry only transient failures with bounded backoff.
- Handle uncertain outcomes where a provider may have accepted a request but the response was lost.
- Do not claim exactly-once publishing unless the provider provides a suitable idempotency guarantee.
- Media required for future publication must be stored durably.
- Cross-platform publishing is best-effort per destination, not an atomic transaction.

## 10. Security and privacy requirements

- OAuth uses validated state and secure callback handling.
- Provider credentials are encrypted at rest and redacted from logs.
- Workspace membership and destination authorization are checked at service boundaries.
- Database queries and mutations are workspace-scoped.
- Provider webhooks and OAuth endpoints are validated against forgery and replay where applicable.
- Disconnecting a provider revokes or securely retires local credentials.
- Customer data retention, export and deletion behavior must be documented.
- Production secrets are supplied through deployment configuration or a secret manager, never source control.

## 11. Initial technology direction

These are recommended defaults, subject to validation during the foundation milestone:

| Concern | Recommended direction |
|---|---|
| Language | Python |
| Initial interface | Official Python MCP SDK |
| MCP transport | Streamable HTTP for remote clients |
| Database | PostgreSQL |
| Database access | Migration-backed Python persistence layer |
| Scheduling | Provider-native where supported; database-backed worker otherwise |
| Provider APIs | Official provider APIs through adapters |
| Authentication | Product authentication plus provider-specific OAuth connections |
| Tests | Unit tests, adapter contract tests, mocked provider tests and selected integration tests |

Start with one application process. Add a separately runnable worker for reconciliation or worker-managed providers. Avoid Redis/Celery until workload justifies it.

## 12. Product and technical questions to resolve

1. Initial customer segment and first release use cases.
2. Product authentication and workspace onboarding approach.
3. First MCP clients and remote connectivity requirements.
4. Hosting target and public HTTPS requirements.
5. Meta app mode, review requirements, permissions and Graph API version.
6. Durable media storage provider and lifecycle.
7. Database hosting, migrations and backup policy.
8. Credential encryption key management and production secret storage.
9. Cross-workspace sharing, team roles and support access model.
10. Usage limits, data retention/deletion, support and future billing.

Provider-specific behavior must be validated against current official documentation before implementation. Product questions may be explicitly deferred, but they must not be silently assumed.
