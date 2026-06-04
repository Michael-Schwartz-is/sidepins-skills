# Sidepins Troubleshooting

## Server Starts But No Tools Appear

Run a local MCP smoke through stdio:

```bash
printf '%s\n%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"sidepins-smoke","version":"0.0.0"}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  | SIDEPINS_API_KEY=sp_smoke npx -y sidepins-mcp
```

`tools/list` should work with a fake key because it does not call the API.

## Auth Fails

Check that `SIDEPINS_API_KEY` is set in the MCP client environment, not only in the interactive shell. Redact the key in all logs and chat.

If a key was pasted into chat, logs, screenshots, or a public issue, ask the user to revoke/regenerate it in Sidepins Settings.

## Dev Keys Hit Production

Production keys use the default API URL:

```bash
https://api.sidepins.com
```

Local/dev keys need the matching Convex site URL:

```bash
SIDEPINS_API_URL=https://opulent-wolf-814.convex.site
```

If a key works in Settings but fails through MCP, verify the Settings page copied the command with the correct `SIDEPINS_API_URL`.

## Huge Tool Output

`list_comments` can return large thread contexts. Prefer:

- `list_inbox` or `list_mentions` for targeted queues
- `list_comments` with `limit`, `status`, `priority`, or `projectId`
- `get_comment` only for the specific item you will work

If the output is still too large, ask for a narrower project, status, or priority filter.

## Direct Server Output

When run directly, the server may print:

```text
Sidepins MCP server ready, waiting on stdio.
```

That is expected. The server is meant to be launched by an MCP client over stdio.
