# ADR 0001: Multi-user foundation from the beginning

- **Status:** Accepted as product direction; implementation details pending
- **Date:** 2026-12-05

## Context

This is intended to become a product used by independent customers, not a private tool for its founder. Odd Signal is an initial pilot/test Page only. It must not define product defaults, ownership assumptions or architecture. Designing around one global Facebook token, one hard-coded Page or one founder-controlled account would make customer onboarding and isolation invasive and risky.

## Decision

Design the domain and persistence model for multiple independent customers from the beginning.

Adopt a workspace/account tenant boundary as the proposed domain model. Application users authenticate to the product and are members of workspaces. Provider connections, credentials, Page grants, drafts, media, scheduled posts and activity records belong to a workspace. Initially, a workspace can represent one individual creator; a membership model leaves room for teams without making team collaboration a launch requirement.

Provider identities remain separate from application identities. Odd Signal is an initial pilot Page only and receives no special treatment in the codebase.

## Consequences

### Positive
- Customer data and credentials are isolated by workspace from the beginning.
- A workspace can connect multiple provider accounts and Pages.
- Individual creators can be supported first, with a path to team workspaces.
- Product onboarding does not depend on developer intervention or a founder-owned account.
- Page access can be checked explicitly for every operation.

### Costs and safeguards
- Authentication and authorization require more careful design.
- Every customer-owned query and mutation must be workspace-scoped.
- Membership and role checks become first-class authorization concerns.
- Token storage and lifecycle management become first-class concerns.
- Tests must cover cross-workspace access denial.
- Workspace membership, invitations and team roles may be deferred from the first release, but the ownership model should not need to be replaced.

## Identity rules

- Application user IDs are internal identifiers.
- Meta account IDs and Page IDs are provider identifiers, not application user IDs.
- A provider connection belongs to a workspace.
- Application users access workspace resources through membership and role checks.
- Page access is represented explicitly and must be revalidated against the provider as appropriate.
- Never accept a Page ID from an MCP request as proof of authorization.
