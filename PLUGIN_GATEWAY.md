# JARVIS Plugin Gateway

JARVIS uses a small server-side gateway between the browser app and remote MCP services.

The browser app is static. It must not contain Canva, Slack, GitHub OAuth client secrets or long-lived service tokens. The gateway owns upstream MCP sessions, OAuth callbacks, token refresh, and service credentials. JARVIS stores only the gateway URL in local settings and keeps the optional gateway access token in the current browser session.

## Configure JARVIS

1. Deploy or run a gateway that implements the API below.
2. Open **Tokens** in JARVIS.
3. Set **Plugin Gateway URL** to the gateway's HTTPS base URL.
4. Optionally add a gateway bearer token. This token is held in sessionStorage and is not written to the app's localStorage.
5. Open **Plugins** in the sidebar and press Refresh.

The gateway must allow the JARVIS origin through CORS. Allow GET, POST, and OPTIONS, and the Authorization and Content-Type request headers. Return JSON errors with a message property.

## Gateway API contract

All routes are relative to the configured gateway base URL. Send the gateway bearer token as Authorization: Bearer <token> when configured.

### List plugins

**GET /v1/plugins**

Return:

~~~json
{
  "plugins": [
    {
      "id": "canva",
      "name": "Canva",
      "category": "Design",
      "description": "Create and edit designs",
      "connected": true,
      "tools": [
        {
          "name": "search-designs",
          "description": "Search the user's Canva designs",
          "inputSchema": {
            "type": "object",
            "properties": {
              "query": { "type": "string" }
            },
            "required": ["query"]
          }
        }
      ]
    }
  ]
}
~~~

Only include tools for connected services. inputSchema must be a JSON Schema object suitable for an OpenAI-compatible function tool. JARVIS discovers tools dynamically; do not hard-code the tools list in the browser app.

### Start a connection

**POST /v1/plugins/:id/connect**

Return either:

~~~json
{ "authorizationUrl": "https://gateway.example.com/oauth/start/..." }
~~~

or, for a connection that is already authorized:

~~~json
{ "connected": true }
~~~

The gateway handles the provider's OAuth flow and callback. After authorization, the user can press Refresh in JARVIS.

### Disconnect a connection

**POST /v1/plugins/:id/disconnect**

Revoke or remove the user's upstream connection and return:

~~~json
{ "disconnected": true }
~~~

### Register a custom MCP server

**POST /v1/plugins/register**

Body:

~~~json
{
  "id": "my-mcp-server",
  "name": "My MCP Server",
  "endpoint": "https://mcp.example.com/mcp",
  "transport": "streamable-http"
}
~~~

Validate the endpoint server-side. Only allow HTTPS endpoints, block private-network and loopback targets, and protect against SSRF. The gateway should manage any upstream authentication securely.

### Call a tool

**POST /v1/tools/call**

Body:

~~~json
{
  "pluginId": "canva",
  "toolName": "search-designs",
  "arguments": {
    "query": "launch poster"
  }
}
~~~

Return either { "content": ... } or { "result": ... }. JARVIS sends the resulting content back to the model as a tool result.

Every tool call is shown to the user in an approval dialog before the gateway receives it. Keep authorization checks and audit logging on the gateway too; browser approval is not a replacement for server-side access control.

## Provider setup references

Use each provider's current documentation when configuring the gateway. OAuth client secrets belong in gateway environment variables or a secret manager, never in index.html, browser storage, or a public repository.

- **Canva:** The official remote MCP URL is https://api.canva.com/connect/v1/mcp. Create a Canva developer app, enable Canva MCP, configure its redirect URL, and keep the client secret server-side. Each user authenticates with their own Canva account. See the [Canva MCP quickstart](https://www.canva.dev/docs/apps/quickstart/) and [authentication and permissions](https://www.canva.dev/docs/apps/mcp/access/).
- **GitHub:** The official remote MCP URL is https://api.githubcopilot.com/mcp/. GitHub documents OAuth-based setup for the remote server. See [GitHub MCP setup](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/set-up-the-github-mcp-server).
- **Slack:** The official remote MCP URL is https://mcp.slack.com/mcp. Slack requires a registered Marketplace or internal Slack app and confidential OAuth credentials; workspace admin approval may be required. Slack does not support Dynamic Client Registration for this server. See the [Slack MCP overview](https://docs.slack.dev/ai/slack-mcp-server/) and [connection setup](https://docs.slack.dev/ai/slack-mcp-server/connect-to-harnesses/).

The Plugins catalog also includes Notion, Google Drive, Figma, Linear, Atlassian, Supabase, Vercel, Sentry, Stripe, Airtable, Asana, and Cloudflare. Add or enable those adapters in the gateway before connecting them from JARVIS.

## Security checklist

- Keep OAuth client secrets, refresh tokens, and upstream MCP tokens exclusively on the gateway.
- Use HTTPS for the gateway and upstream MCP endpoints.
- Use per-user OAuth connections and least-privilege scopes.
- Validate plugin IDs, tool names, argument schemas, and service permissions server-side.
- Apply SSRF protection when registering custom endpoints.
- Set request timeouts, response-size limits, rate limits, and audit logs.
- Do not expose a gateway endpoint that lets one user access another user's connections.
- Re-check authorization on every tool call, not only at connection time.

## Current app boundary

The JARVIS repository contains the browser client and this gateway contract. It does not contain a deployed OAuth gateway or provider credentials. Until a gateway URL is configured and the requested adapters are installed there, the catalog will show **Gateway needed** or **Not connected**; that is intentional and prevents a false connected state.

## Built-in GitHub connection

GitHub also has a built-in browser adapter. It uses the GitHub PAT already entered in **Tokens** and does not require the remote MCP gateway. With a token configured, JARVIS exposes these tools to the model:

- Search repositories.
- Read a text file from a repository.
- List repository issues.
- Create an issue (approval required).

For a fine-grained PAT, grant only the repository access and permissions needed for the tasks you expect to perform. Repository metadata and contents read access are needed for search/file reading; issue read access is needed to list issues; issue write access is needed to create issues. The browser approval dialog is shown before each tool call.
