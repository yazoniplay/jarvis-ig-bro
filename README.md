# jarvis-ig-bro

## Plugins

JARVIS supports an MCP-based plugin catalog and tool-calling client for Canva, GitHub, Slack, and other services. Configure a secure server-side Plugin Gateway in **Tokens** to handle OAuth, upstream MCP sessions, and service credentials.

See [PLUGIN_GATEWAY.md](PLUGIN_GATEWAY.md) for the gateway API contract, provider setup references, and security requirements. The repository contains the browser client; it does not include a deployed gateway or provider credentials.

### GitHub without a gateway

When a GitHub PAT is saved in **Tokens**, JARVIS enables a built-in GitHub connector for repository search, file reading, issue listing, and issue creation. Each tool call still asks for approval. The PAT stays in the app's existing local token settings and is sent only to the GitHub API.

Canva, Slack, and the other remote MCP connectors use the server-side gateway described in [PLUGIN_GATEWAY.md](PLUGIN_GATEWAY.md).
