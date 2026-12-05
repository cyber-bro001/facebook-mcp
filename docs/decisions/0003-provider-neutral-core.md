# ADR 0003: Provider-neutral core with independent platform adapters

- **Status:** Accepted
- **Date:** 2026-12-05

## Context

The product will initially integrate with Meta/Facebook, but the long-term product must support multiple social platforms. Building the domain around Facebook Pages, Meta tokens, Graph API request shapes or Facebook-specific post semantics would make every additional integration invasive and would leak provider-specific concepts into the product.

## Decision

Build a provider-neutral core with explicit provider adapters.

The core domain uses normalized concepts such as ProviderConnection, PublishingDestination, ContentDraft, ScheduledPost, Publication, EngagementItem and DestinationCapability. Each provider adapter owns its authentication details, API requests, response parsing, provider IDs, permission requirements, rate limits and capability mapping.

Meta is the first adapter only. The core application services and MCP tools must not depend on Meta-specific identifiers or payloads.

MCP is the first product interface, not the domain architecture. Future web/mobile interfaces should call the same application services.

## Capability-aware operations

Providers differ in supported content formats, publishing destinations, native scheduling, edit/cancel behavior, comments, analytics, permissions and API access. The product must discover or configure capabilities per provider connection and destination. It must reject unsupported operations clearly rather than pretending all platforms behave alike.

## Cross-platform publishing

A single content intent may target multiple destinations, but each destination is validated and executed independently. Results are reported per destination. Do not promise atomic cross-platform publishing because independent provider APIs do not participate in one transaction.

## Consequences

- A provider adapter contract and conformance tests are required before adding a second platform.
- The core data model stores provider identifiers with provider keys and connection/destination ownership.
- Provider-specific metadata may be retained as opaque extension data where needed, but must not become the core domain contract.
- MCP tools expose normalized operations and capability information.
- Adding a provider should primarily require a new adapter, provider-specific OAuth configuration, mappings and tests—not rewrites to scheduling, workspaces or MCP protocol handling.
- Provider-specific API limitations remain visible to customers and may cause different capabilities across destinations.
