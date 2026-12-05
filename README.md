# Facebook MCP

An MCP server for managing Facebook Pages through Meta's official Graph API.

The first connected Page is Odd Signal. The application is being designed for multiple independent users and provider connections rather than a single hard-coded account.

## Planned capabilities

- Meta OAuth and Page discovery
- Immediate text and image publishing
- Draft management
- Application-managed scheduled publishing
- Page comments and replies
- Later: Page analytics and additional social platforms

## Project status

Architecture and product requirements are being documented before application implementation. See [the architecture overview](docs/architecture.md) and [architecture decisions](docs/decisions/).

## Development workflow

- `main` is the stable branch.
- `dev` is the integration and development branch.
- Feature branches are used for isolated changes when appropriate.

Do not commit secrets, OAuth tokens, local environment files or production credentials.
