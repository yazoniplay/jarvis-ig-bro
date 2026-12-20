# jarvis-ig-bro

## Plugins

JARVIS supports an MCP-based plugin catalog and tool-calling client for Canva, GitHub, Slack, and other services. Configure a secure server-side Plugin Gateway in **Tokens** to handle OAuth, upstream MCP sessions, and service credentials.

See [PLUGIN_GATEWAY.md](PLUGIN_GATEWAY.md) for the gateway API contract, provider setup references, and security requirements. The repository contains the browser client; it does not include a deployed gateway or provider credentials.

### GitHub without a gateway

When a GitHub PAT is saved in **Tokens**, JARVIS enables a built-in GitHub connector for repository search, file reading, issue listing, and issue creation. Each tool call still asks for approval. The PAT stays in the app's existing local token settings and is sent only to the GitHub API.

Canva, Slack, and the other remote MCP connectors use the server-side gateway described in [PLUGIN_GATEWAY.md](PLUGIN_GATEWAY.md).

## Direct GitHub file pushes

With a GitHub PAT that has **Contents: Read and write** permission, JARVIS can push generated artifacts or create/update up to 10 files at their exact repository paths. Each multi-file action is shown in an approval dialog before it runs. The writer fetches each existing file SHA before updating it.

Direct pushes to `main` are supported when you explicitly request them. The artifact commit card asks for an additional confirmation for `main`; the GitHub file tool displays the full target branch and file list for approval. Repository branch-protection rules still apply, and JARVIS does not bypass them. Direct pushes to `master` remain disabled.

## Agent Skills

JARVIS can import portable Agent Skills using a `SKILL.md` file or a complete skill folder. See [AGENT_SKILLS.md](AGENT_SKILLS.md) for the import format, progressive loading behavior, and browser limitations.
