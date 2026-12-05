# Social Media Management MCP

A social media management product exposed initially through the Model Context Protocol (MCP).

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

## Project status

Architecture and product requirements are being documented before application implementation. See [the architecture overview](docs/architecture.md), [Meta API research](docs/meta-api-research.md) and [architecture decisions](docs/decisions/).

## Development workflow

- `main` is the stable branch.
- `dev` is the integration and development branch.
- Feature branches are used for isolated changes when appropriate.

Do not commit secrets, OAuth tokens, local environment files or production credentials.
