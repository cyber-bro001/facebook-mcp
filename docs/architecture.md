# Social Platform MCP — Architecture

**Status:** Initial architecture baseline  
**Branch:** `dev`  
**Last updated:** 2026-12-05

## 1. Product purpose

This project is a social media management product. The first release supports one provider: Meta/Facebook Pages through the official Graph API. The architecture must leave a clear, low-friction path to additional providers later, without building speculative multi-platform infrastructure before there is a concrete second-provider requirement.

MCP is the first interface through which AI clients will use the product. It is not the product's domain model and must not dictate provider-specific behavior. A web application or other interfaces may be added later without rewriting the core application services.

Meta/Facebook is the first supported provider, not the product boundary. Odd Signal is an initial pilot Page only. Neither should appear as a special case in the domain model or application logic.

The product is intended for independent customers. Customer onboarding, authorization, data isolation, privacy, reliability and maintainability must be designed accordingly.

## 2. Product scope and platform strategy

### Initial provider
- Meta / Facebook Pages through the official Graph API.

### First release — Meta/Facebook only
- Connect Meta accounts through the official OAuth flow.
- Discover and authorize Facebook Pages.
- Publish supported text and image posts.
- Manage drafts.
- Schedule, list and manage scheduled posts where Meta's API permits.
- Retrieve and reply to Page comments where permissions and API support permit.
- Track publication state and errors.

### Future expansion — not part of the first release
Additional providers may be considered later, based on customer demand and API feasibility. Each new provider must be scoped and validated independently. Do not implement Instagram, LinkedIn, X, TikTok or other adapters in the first release. Do not build multi-platform publishing workflows until a second provider is approved.
- Analytics and insights.
- Recurring schedules and content calendars.
- Team collaboration and approval workflows.
- Advanced media workflows and content recommendations.
- Additional product interfaces beyond MCP.

Personal-profile or account publishing must only be implemented where a provider's official API explicitly supports it.

## 3. Product principles

1. **Independent customers:** Support multiple unrelated customers without shared credentials, data or operational assumptions.
2. **Future extensibility without premature abstraction:** Keep Meta-specific API details out of unrelated application services and isolate the integration boundary, but implement only the provider contract needed by Meta's first-release use cases.
3. **Capability-aware behavior:** Validate Meta account, Page and permission capabilities before offering an operation. Generalize this model only when a second provider is approved.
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

### Meta integration boundary
The first release has one Meta integration module responsible for Graph API communication, OAuth-specific details, endpoint construction, pagination, response parsing, rate-limit handling and mapping Meta errors into application-level errors. Keep this boundary explicit so a future provider can be added without spreading Meta API calls across the codebase.

Do not create a generalized plugin registry, dynamic adapter loader or elaborate provider capability framework now. When a second provider is approved, define the smallest shared adapter contract based on real requirements from both providers.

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

## 6. Extensibility boundary for the first release

The first release needs only the domain concepts required for Meta Pages: workspace, provider connection, Facebook Page destination, media asset, draft, scheduled post, publication, publication attempt and comment.

Use provider-neutral names for concepts that are genuinely shared (for example, `ProviderConnection`, `PublishingDestination`, `Draft` and `ScheduledPost`). Keep Meta-specific IDs, OAuth scopes, Graph API parameters and response models inside the Meta integration.

For the first release:
- Use an explicit provider identifier on provider connections and destinations, even though only Meta is enabled.
- Store provider object IDs in the context of their provider and connection.
- Model the Meta Page operations and constraints we actually support.
- Do not implement a generic adapter registry, plugin marketplace, universal content schema or generalized capability engine without a second-provider use case.

When a second provider is approved, compare its real authentication, destination, publishing, scheduling and engagement requirements with Meta. Then define or extend the shared adapter contract and capability model based on those concrete differences.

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
1. MCP client invokes a publishing tool for an authorized Facebook Page.
2. Application service verifies workspace membership, Page grant and Meta permissions.
3. Service validates the content against Facebook Page publishing requirements.
4. Service resolves the Meta connection and Page credentials.
5. Meta integration submits the Graph API request.
6. Service persists the result and returns a normalized response.

Cross-platform publishing is explicitly out of scope for the first release.

### Scheduled publishing
1. MCP client invokes the scheduling operation for a Facebook Page.
2. Scheduling service validates workspace ownership, Page grants, content, media and requested time.
3. Requested local time is resolved using an explicit IANA timezone and stored as a UTC instant, retaining the timezone for display and editing.
4. A durable local schedule record is created.
5. Meta integration creates the provider-native scheduled Page post and returns the provider ID and state.
6. Local record and provider result are persisted. Later reconciliation verifies provider state.
7. Update, reschedule and cancellation are exposed only after their Meta API semantics are verified.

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

These are recommended defaults for the first Meta-only release, subject to validation during the foundation milestone:

| Concern | Recommended direction |
|---|---|
| Language | Python |
| Initial interface | Official Python MCP SDK |
| MCP transport | Streamable HTTP for remote clients |
| Database | PostgreSQL |
| Database access | Migration-backed Python persistence layer |
| Scheduling | Provider-native where supported; database-backed worker otherwise |
| Provider API | Official Meta Graph API through one isolated integration |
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

Meta-specific behavior must be validated against current official documentation before implementation. Additional provider support is a future product decision, not a first-release deliverable. When that work is approved, revisit the integration boundary and introduce only the abstractions justified by the second provider. Product questions may be explicitly deferred, but they must not be silently assumed.
