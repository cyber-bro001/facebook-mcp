# ADR 0001: Multi-user foundation from the beginning

- **Status:** Accepted as product direction; implementation details pending
- **Date:** 2026-12-05

## Context

The first connected Page will be Odd Signal, but the application may later be used by other people with their own Meta accounts and Pages. Designing around one global Facebook token or one hard-coded Page would make later multi-user support invasive and risky.

## Decision

Design the domain and persistence model for multiple independent application users from the beginning.

Each application user has their own provider connection(s), credentials, Page grants, drafts and scheduled posts. Provider identities remain separate from application user identities.

Odd Signal is simply the first Page connected by the first application user; it is not a special case in the codebase.

## Consequences

### Positive
- Tenant boundaries are established before data and credentials accumulate.
- Multiple provider accounts can be connected by one application user.
- Later onboarding does not require replacing a single-user data model.
- Page access can be checked explicitly for every operation.

### Costs and safeguards
- Authentication and authorization require more careful design.
- Every user-owned query and mutation must be tenant-scoped.
- Token storage and lifecycle management become first-class concerns.
- Tests must cover cross-tenant access denial.

## Identity rules

- Application user IDs are internal identifiers.
- Meta account IDs and Page IDs are provider identifiers, not application user IDs.
- A provider connection belongs to an application user.
- Page access is represented explicitly and must be revalidated against the provider as appropriate.
- Never accept a Page ID from an MCP request as proof of authorization.
