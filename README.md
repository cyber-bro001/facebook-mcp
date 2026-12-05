# Social Platform MCP

A platform-agnostic social media management product exposed initially through the Model Context Protocol (MCP).

The product is designed to connect multiple social platforms through provider adapters and a shared application domain. Meta/Facebook is the first provider integration, not the product boundary. Odd Signal is an initial pilot Page only.

## Product direction

- Multi-customer workspaces and isolated provider connections
- Provider-neutral publishing destinations, content, media and scheduling
- Capability-aware publishing, scheduling and engagement
- Meta/Facebook Pages as the first supported integration
- Additional social platforms added through independent provider adapters
- MCP as the first interface, with room for web and other clients later

Not every provider supports every operation, content type or scheduling behavior. The product will expose capabilities according to each provider's official API, permissions and account requirements.

## Project status

Architecture and product requirements are being documented before application implementation. See [the architecture overview](docs/architecture.md), [Meta API research](docs/meta-api-research.md) and [architecture decisions](docs/decisions/).

## Development workflow

- `main` is the stable branch.
- `dev` is the integration and development branch.
- Feature branches are used for isolated changes when appropriate.

Do not commit secrets, OAuth tokens, local environment files or production credentials.
