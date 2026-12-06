# Social Media Management MCP

A social media management product exposed initially through the Model Context Protocol (MCP). ChatGPT is the first client target, while the implementation remains client-neutral. The Python MCP server runs locally during initial development; production hosting will be selected after end-to-end validation. Supabase provides Auth, PostgreSQL and Storage.

## First release

The first release supports Meta/Facebook Pages through the official Graph API:
- Meta OAuth and Page discovery
- Immediate text and image publishing
- Draft management
- Scheduled publishing and schedule management, subject to Meta API support
- Page comments and replies, subject to permissions and API support
- Publication status and activity history

## Product direction

The product may support additional social platforms later. The first release is deliberately Meta-only, while keeping the Meta integration isolated from core application services. We will introduce shared provider abstractions when a second provider is selected and its real requirements are understood.

MCP is the first interface. The application services should remain independent of MCP so other product interfaces can be added later.

Odd Signal is an initial pilot Page only; it is not a product-specific assumption.

## Initial infrastructure direction

- Supabase Auth for product identity and MCP OAuth 2.1 authorization.
- Supabase PostgreSQL for application data, with workspace-level Row Level Security.
- Supabase Storage for customer media, protected by Storage RLS.
- A Python MCP server using Streamable HTTP (local during development; production hosting deferred).
- Meta OAuth remains separate from product authentication; provider tokens stay server-side.

New customers receive a personal workspace automatically. Team collaboration is deferred. See [ADR 0005](docs/decisions/0005-supabase-auth-and-managed-backend.md) for the Supabase decision and [ADR 0006](docs/decisions/0006-chatgpt-first-local-development-and-personal-workspaces.md) for the client, development and workspace decisions.

## Project status

Architecture and product requirements are being documented before application implementation. See [the architecture overview](docs/architecture.md), [Meta API research](docs/meta-api-research.md) and [architecture decisions](docs/decisions/).

## Development workflow

- `main` is the stable branch.
- `dev` is the integration and development branch.
- Feature branches are used for isolated changes when appropriate.

Do not commit secrets, OAuth tokens, local environment files or production credentials.
