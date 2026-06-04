# Sidepins Workflow

## Intake

Start with the smallest work queue that matches the request:

- Assigned work: `list_inbox`
- Direct mentions: `list_mentions`
- General triage: `list_comments` with `status`, `priority`, `projectId`, or `limit`

Use `get_comment` before acting. The detail payload may include screenshot data, thread messages, activity, surface context, project metadata, and `nextActions`. Treat `nextActions` as the product's current guidance for legal transitions.

## Claiming

Claim a comment before doing meaningful work:

```text
claim_comment({ commentId, leaseMs? })
```

If the claim fails, do not continue as owner. Read the returned message and either pick another comment, reply with a lightweight note if allowed, or ask the user how to proceed.

For long tasks, renew the lease:

```text
renew_lease({ commentId, leaseMs? })
```

Release a claim when stopping without completing:

```text
release_comment({ commentId, reason? })
```

## Working Comments

Read the latest state before each status-changing action. If you make code changes in the connected workspace, verify them locally before reporting success.

Good replies are short and concrete:

- What you found
- What you changed or decided
- What verification passed
- What is blocked, if anything

Avoid dumping logs, stack traces, or large payloads into user-visible replies. Summarize and include only the highest-signal details.

## Resolving

Resolve only when the comment's request has been completed or no further action is needed:

```text
resolve_comment({ commentId, summary? })
```

The summary should be one or two sentences. Mention verification when relevant.

## Triage, Priority, and Handoff

Use `triage_comment` after reading and categorizing a comment when no implementation action has been taken yet.

Use `set_priority` only when the priority is clear from the content or the user explicitly asks. Priority values are `p0`, `p1`, `p2`, and `p3`.

Use `handoff_comment` when a human teammate must make a decision, provide access, or own the work. Include a note that states why the handoff is needed and what has already been checked.
