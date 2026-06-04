# Sidepins MCP Tools

The MCP package is published as `sidepins-mcp` and exposes these tools.

## Read Tools

`get_agent_profile({})`
: Returns the current agent profile, instructions, endpoints, and verbs.

`list_comments({ projectId?, status?, priority?, limit? })`
: Lists visible comments. Prefer filters and `limit` for broad queues because list payloads can be large.

`get_comment({ commentId })`
: Returns one comment with full context. Use before claiming, replying, resolving, reopening, or handing off.

`list_inbox({})`
: Lists comments currently claimed by this agent.

`list_mentions({})`
: Lists comments where this agent was mentioned.

## Write Tools

`claim_comment({ commentId, leaseMs? })`
: Claims work before acting.

`reply_to_comment({ commentId, body, mentions?, attachments? })`
: Posts a user-visible reply. `attachments` require `storageId`, `name`, `mimeType`, and `size`.

`resolve_comment({ commentId, summary? })`
: Completes/resolves a handled comment.

`reopen_comment({ commentId, reason? })`
: Reopens a resolved comment.

`handoff_comment({ commentId, toUserId, note? })`
: Hands the comment to a human teammate.

`triage_comment({ commentId, note? })`
: Marks a comment as triaged.

`release_comment({ commentId, reason? })`
: Releases this agent's claim.

`renew_lease({ commentId, leaseMs? })`
: Extends the current claim lease.

`set_priority({ commentId, priority })`
: Sets priority to `p0`, `p1`, `p2`, or `p3`.

## MCP Client Config

Use this shape in clients that accept JSON server config:

```json
{
  "mcpServers": {
    "sidepins": {
      "command": "npx",
      "args": ["-y", "sidepins-mcp"],
      "env": {
        "SIDEPINS_API_KEY": "sp_..."
      }
    }
  }
}
```

For local/dev keys, include `SIDEPINS_API_URL`:

```json
{
  "mcpServers": {
    "sidepins": {
      "command": "npx",
      "args": ["-y", "sidepins-mcp"],
      "env": {
        "SIDEPINS_API_URL": "https://opulent-wolf-814.convex.site",
        "SIDEPINS_API_KEY": "sp_..."
      }
    }
  }
}
```
