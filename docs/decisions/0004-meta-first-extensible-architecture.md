# ADR 0004: Build for one provider first without locking the product to one provider

- **Status:** Accepted
- **Date:** 2026-12-05

## Context

The product is intended to support more than one social platform over its lifetime. However, implementing multiple providers, generalized capability engines and cross-platform workflows before validating the first provider would create avoidable complexity and slow delivery.

## Decision

The first release supports Meta/Facebook Pages only.

We will keep the architecture extensible through clear separation of concerns:
- Core application services own product workflows and business rules.
- Meta-specific OAuth and Graph API communication live in a distinct integration boundary.
- Provider identifiers are stored with provider context rather than treated as universal IDs.
- Application domain concepts use sensible neutral names where they genuinely apply beyond Meta.
- MCP tool handlers delegate to application services rather than embedding Meta API calls.

We will not build a generalized multi-provider framework yet. Specifically, the first release will not include:
- Additional social platform adapters.
- A dynamic plugin/adapter registry.
- A universal social-content schema.
- A generalized capability engine beyond the checks required for Meta.
- Cross-platform publishing and scheduling workflows.

When a second provider is selected, we will inspect its actual API, authentication, destination, content, scheduling and engagement requirements alongside Meta. We will then introduce the smallest shared contract that supports both without forcing false uniformity.

## Consequences

### Positive
- The first release remains focused and testable.
- Meta-specific constraints are implemented accurately rather than hidden behind premature abstractions.
- A second provider can be added without redesigning unrelated application services if the integration boundary is respected.
- Architecture complexity grows in response to real requirements.

### Trade-offs
- Some Meta-specific behavior will remain in the first integration until a second provider demonstrates what can genuinely be shared.
- Adding a second provider will require an explicit architecture review and likely a small refactoring milestone.
- The first release cannot claim cross-platform support.

## Acceptance criteria for the first release

- Meta Graph API calls are isolated in the Meta integration.
- MCP tools do not call Graph API endpoints directly.
- Core publishing and scheduling rules are tested without live Meta calls.
- Provider object IDs are stored with provider context.
- Workspace ownership and Page authorization are enforced.
- No second-provider infrastructure is implemented speculatively.
