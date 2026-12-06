# ADR 0005: Supabase-backed identity, data and remote MCP hosting

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

The product is intended to be a remotely hosted, multi-customer service. MCP is its first client interface, but the product must retain the option to add a web application and other interfaces without replacing its identity or data foundation.

The product needs customer authentication, OAuth authorization for remote MCP clients, tenant-isolated relational data, and durable media storage. Meta authorization is a separate concern because it grants the product access to a customer's Facebook Pages.

Supabase Auth now documents an OAuth 2.1 authorization server intended for MCP and other third-party clients. Its documented support includes authorization code with PKCE, refresh tokens, discovery, dynamic client registration and JWKS. The OAuth server is currently documented as beta. Supabase's end-to-end MCP examples use JavaScript/Deno middleware; this project uses Python, so equivalent MCP protocol integration and token verification must be implemented and validated in the Python service.

## Decision

Use Supabase as the initial managed backend platform:

- **Supabase Auth** for product user identity and the OAuth 2.1 authorization server used by remote MCP clients.
- **Supabase PostgreSQL** for workspaces, memberships, provider connections, destinations, drafts, media metadata, schedules, publications and audit records.
- **Supabase Storage** for customer media, with tenant-scoped object paths and Storage RLS policies.

Run the product's MCP server as a Python service using MCP Streamable HTTP. During initial development it runs locally; production hosting will be selected after end-to-end validation, at which point the service will be deployed behind public HTTPS. Supabase does not host or replace this Python application service.

Keep two authorization flows separate:

1. **Product/MCP authorization:** Supabase Auth authenticates the customer and issues the token used by the MCP client to call this product.
2. **Provider authorization:** Meta OAuth grants this product access to the customer's Facebook Pages. Meta credentials remain server-side and are never passed to MCP clients.

The Python MCP service must implement MCP protected-resource metadata and authentication challenge behavior, verify Supabase JWTs using asymmetric signing keys and JWKS, and validate signature, issuer, expiry and relevant claims. The exact `aud` claim and MCP resource/audience binding are an explicit compatibility question: Supabase documents `aud: authenticated` for access-token validation, while MCP requires tokens to be audience-bound to the protected resource. Do not assume these semantics align; resolve this in a proof-of-concept before committing to production. It must derive the caller identity from the verified token, not from tool arguments.

All customer data access must preserve the authenticated user's authorization context so PostgreSQL RLS remains effective. Do not use the Supabase service-role key for ordinary user requests because it bypasses RLS. Reserve it for narrowly scoped trusted backend operations where bypass is intentional and separately authorized.

The product requires a customer-facing web frontend for sign-in and the OAuth consent/approval UI. MCP client grants must be revocable. Dynamic client registration is not enabled by default; enable it only after reviewing the selected clients' requirements and defining appropriate registration, redirect URI and consent safeguards.

## Consequences

### Positive
- One managed platform supplies product identity, relational persistence and media storage.
- The same customer identity can support MCP clients and a future web dashboard.
- PostgreSQL RLS and Storage RLS provide database- and object-level tenant isolation.
- Meta OAuth remains isolated from product login and MCP authorization.
- The Python MCP service and core application logic remain portable and independently deployable.

### Trade-offs and constraints
- Supabase's OAuth 2.1 server is currently documented as beta; behavior and availability must be rechecked before production launch.
- The Python service cannot assume Supabase's JavaScript/Deno MCP middleware is reusable. It needs a tested Python implementation of the relevant MCP authorization behavior.
- The OAuth audience/resource-binding strategy must be validated against both Supabase-issued claims and the MCP authorization specification.
- Direct database connections do not automatically inherit the caller's JWT/RLS context. The persistence strategy must explicitly preserve user authorization context or enforce equivalent workspace checks without silently bypassing RLS.
- The consent UI and grant-management experience are product responsibilities even though Supabase handles OAuth protocol endpoints.

## Required validation before implementation is considered complete

1. Test OAuth discovery and authorization-code-with-PKCE from each initial target MCP client.
2. Verify token signature, issuer, expiry and user identity in Python; resolve whether Supabase's documented `aud: authenticated` semantics satisfy MCP resource audience requirements, or whether a supported token customization is needed.
3. Verify unauthenticated requests receive the correct MCP authentication challenge and protected-resource metadata.
4. Verify refresh and grant revocation behavior.
5. Prove that RLS restricts each OAuth client using the `client_id` claim and workspace membership, and that a user cannot read or mutate another workspace's rows through MCP tools or direct API paths. Supabase currently documents no custom OAuth scopes, so do not rely on scopes for per-tool permissions.
6. Prove that Storage RLS prevents cross-workspace media access.
7. Verify that Meta access tokens are never exposed to MCP clients or logs.
8. Document operational handling for Supabase OAuth beta changes, backups, migrations, secrets and key rotation.

## References

- Supabase OAuth 2.1 Server: https://supabase.com/docs/guides/auth/oauth-server
- Supabase MCP Authentication: https://supabase.com/docs/guides/auth/oauth-server/mcp-authentication
- Supabase OAuth Flows and token validation: https://supabase.com/docs/guides/auth/oauth-server/oauth-flows
- Supabase MCP deployment guide: https://supabase.com/docs/guides/ai-tools/byo-mcp
- Supabase Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- Supabase OAuth token security and RLS: https://supabase.com/docs/guides/auth/oauth-server/token-security
