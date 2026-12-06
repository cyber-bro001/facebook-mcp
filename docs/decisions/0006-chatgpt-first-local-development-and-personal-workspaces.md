# ADR 0006: Initial MCP client, local development and personal workspaces

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

The product will expose its social media management capabilities through MCP. The team wants to validate the product locally before selecting and paying for a production hosting platform. ChatGPT is the first intended MCP client, but the product should remain compatible with other MCP clients over time.

The product is multi-customer from the beginning. Initial onboarding should be simple for an individual customer, while preserving a clean path to team collaboration later.

## Decision

### MCP client strategy

- ChatGPT is the first integration and end-to-end validation target.
- MCP tools, schemas, transport and authorization behavior must follow the relevant MCP specifications and avoid ChatGPT-only assumptions.
- Other MCP clients may be added after the first integration is stable. Each additional client must pass its own protocol and OAuth compatibility tests.
- Do not build client-specific branches into application services. Keep any client-specific configuration or compatibility handling at the protocol/authentication boundary and only where proven necessary.

### Development and hosting strategy

- Run the Python MCP server locally during initial development.
- Use Streamable HTTP locally so the development transport matches the intended production transport.
- When testing from ChatGPT, use an approved secure MCP tunnel or a temporary HTTPS tunnel that forwards to the local service. Do not expose an unauthenticated local development server directly to the public internet.
- Defer selection of the production hosting provider until the product's core flow works end to end.
- Production deployment remains a separately hosted Python service behind public HTTPS. Supabase remains the managed identity, database and object-storage platform; it is not the Python MCP host.

### Workspace onboarding

- Automatically create one personal workspace for each new customer during onboarding.
- The customer is initially the sole workspace member and receives the workspace owner role.
- Keep the user-to-workspace relationship represented through WorkspaceMembership from the beginning.
- Defer team invitations, additional membership roles and collaboration workflows until a later product milestone.
- All customer-owned data remains scoped to a workspace, not directly to an assumed single-user account.

## Consequences

### Positive
- The first integration has a clear target without locking the product to one MCP client.
- Local development avoids premature hosting decisions and infrastructure costs.
- A secure tunnel provides a path to test the local server from ChatGPT.
- A personal workspace gives each customer a consistent tenant boundary from day one.
- WorkspaceMembership preserves a future path to teams without redesigning ownership relationships.

### Trade-offs and constraints
- ChatGPT integration from a local server requires a tunnel or equivalent reachable HTTPS endpoint; localhost is not directly reachable by ChatGPT's hosted service.
- ChatGPT's custom MCP availability, supported authentication modes and write-action permissions depend on current plan and workspace controls. Confirm account eligibility before treating ChatGPT end-to-end testing as an implementation gate.
- Local development does not replace production deployment, TLS, secret management, monitoring or operational readiness.
- Team collaboration is intentionally not part of the initial onboarding experience.

## Validation and implementation notes

1. Run the MCP server locally using Streamable HTTP.
2. Verify local MCP behavior with a local MCP inspector/client independently of ChatGPT.
3. Establish a secure tunnel and test ChatGPT tool discovery and invocation where the account supports custom MCP connections.
4. Test the Supabase OAuth flow and refresh behavior through the selected client.
5. Verify automatic personal workspace creation and owner membership on signup.
6. Test workspace isolation with at least two independent test users.
7. Keep the MCP protocol implementation client-neutral and record compatibility findings for each tested client.

## References

- OpenAI: Connecting custom MCP servers in ChatGPT: https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt
- OpenAI: Connecting private services with tunnels: https://help.openai.com/en/articles/20001606-connecting-chatgpt-sites-to-private-services-with-tunnels
- MCP specification: https://modelcontextprotocol.io/specification/2025-11-25
