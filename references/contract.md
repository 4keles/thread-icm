# Task contract

A human owner sets priorities and approves consequential actions. One designated coordinator dispatches work and checks results. Workers report evidence; they do not close their own tasks. No backup takes over merely because the coordinator is offline.

## Route by account, not product

Keep this roster in an approved private location. Use one row per account:

| Alias | Reported tools | Verified scope and date | Default work | Restrictions |
|---|---|---|---|---|
| mail-worker | Mail, documents | Mail sandbox, read only | Draft correspondence | No sends |
| repo-worker | Repository, documents | Public project, read only | Review changes | No pushes |

These rows are fictional. If both workers have a document tool, prefer the owner of the source material, not the first available account. Do not assume they share files. If scope is unknown, request a scoped check before assigning sensitive work.

## Dispatch

Post a root card only where the owner authorized dispatch. Name one worker. The stable key is the original thread plus task ID and attempt. Use the same key on resume; increment the attempt only on an explicit reassignment or revision.

```text
TASK R17/1 | assignee: repo-worker
Output: summarize the public change supplied with the request.
Accept: name the affected component and cite one changed line.
Allowed: read the supplied diff only. No other tools or writes.
```

## Receipts

```text
R17/1 | REVIEW | result: parser accepts blank lines | evidence: supplied diff, parser:42 | next: coordinator verifies
R17/1 | BLOCKED | reason: diff missing | next: coordinator supplies the diff
```

- **REVIEW:** the worker supplies an observable result and a safe evidence reference. The coordinator checks it against the root, then records **DONE** or explicitly requests a new attempt.
- **BLOCKED:** stop at the missing input, permission or failed check. A request for a draft is not permission to send it. Never publish secrets, full logs or private links to a wider audience.
- **HANDOFF:** the coordinator records the completed step, evidence, remaining check and proposed successor. Only an explicit new assignment starts the successor. The former worker stops. Keep the same thread and task ID.
- **DONE:** no further work on that attempt. An acknowledgement, duplicate event or late reply does not reopen it.

On a shared device, use the account selected for the assignment. If you cannot distinguish accounts, stop before reading any private resource.
