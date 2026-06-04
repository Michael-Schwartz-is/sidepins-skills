# Sidepins Skills

Installable skills for agents working with Sidepins.

## Skills

- `sidepins-review-agent` - Work Sidepins comments through the published `sidepins-mcp` MCP server.

## MCP Server

The skill expects the Sidepins MCP server to be configured in the host agent:

```bash
SIDEPINS_API_KEY=sp_... npx -y sidepins-mcp
```

For local/dev keys, also set `SIDEPINS_API_URL`.
