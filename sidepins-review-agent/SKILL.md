---
name: sidepins-review-agent
description: Use when an agent needs to work Sidepins comments through the published Sidepins MCP server, including reading assigned comments, claiming work, replying, resolving, handing off, triaging, and managing priorities.
---

# Sidepins Review Agent

Use this skill when the user asks you to handle Sidepins comments, review inbox items, respond to mentions, triage project feedback, or operate the Sidepins MCP tools.

## Setup

Sidepins is exposed through the published `sidepins-mcp` stdio server. The agent or host MCP client must configure:

```bash
SIDEPINS_API_KEY=sp_... npx -y sidepins-mcp
```

For local/dev keys, include the dev API URL from Sidepins Settings:

```bash
SIDEPINS_API_URL=https://opulent-wolf-814.convex.site SIDEPINS_API_KEY=sp_... npx -y sidepins-mcp
```

Do not ask the user to paste API keys back into chat. If an API key was exposed in chat or logs, tell the user to revoke/regenerate it in Sidepins Settings.

## Operating Loop

1. Call `get_agent_profile` first when context is missing; follow its instructions and available verbs.
2. Find work with `list_inbox`, `list_mentions`, or `list_comments` using narrow filters when possible.
3. Read the full item with `get_comment` before taking action.
4. Claim with `claim_comment` before editing code, replying with a substantive answer, or changing status.
5. Work from the latest comment state. If the work takes time, renew the lease before it expires.
6. Reply with concise, user-visible progress or results through `reply_to_comment`.
7. Resolve with `resolve_comment` only after the requested work is actually complete and verified; include a short summary.
8. Release or hand off when blocked, out of scope, or better owned by a human teammate.

## Reference Files

- Read `references/workflow.md` for detailed comment handling patterns.
- Read `references/tools.md` when you need exact MCP tool names, arguments, or expected use.
- Read `references/troubleshooting.md` when MCP setup, auth, endpoint, or output-size problems appear.

## Guardrails

- Treat Sidepins comments as live collaboration. Avoid speculative status changes.
- Prefer compact listings; use full context only for the specific comments you will handle.
- Keep replies specific about what changed, what was verified, and what remains blocked.
- Never print, store, or re-share an API key. Redact keys as `sp_...`.
