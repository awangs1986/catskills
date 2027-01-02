## What it does

Choose how much setup the project needs. FULL links the tracker, domain guidance and a project index. QUICK prepares local tickets for Git worktrees. Rebuild restores navigation while keeping the existing tracker.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You start `/setup-cat-skills`. It waits for A FULL (default) or B QUICK. You can also name the action directly.

| Command | Result |
| --- | --- |
| `/setup-cat-skills full` | Review the proposed files, index and root pointer before any writes. |
| `/setup-cat-skills quick` | Create only `docs/agents/issue-tracker.md` when needed. No questionnaire. |
| `/setup-cat-skills rebuild` | Review a new or repaired index and pointer. Keep existing IDs, history, custom locations and notes. |

## Common questions

**Does a one-off task need an index?**

No. [Planning](./to-plan.md) and [ticket previews](./to-tickets.md) work before setup. QUICK supports local publication after approval. [Execution](./implement-spec.md) needs Git and a base commit to create worktrees.

**Will rebuild find a local feature list?**

It checks project paths, including ignored change folders, and links the [list](./to-list.md) to its source when present. The index points to the latest known integration, evidence, pending IDs and blockers. Rebuild leaves the list and its results untouched.

**What happens to an existing tracker?**

A compatible setup stays intact. Review a switch in FULL. GitHub, GitLab and local Markdown have templates. For Gitea or another tracker, describe the existing workflow.

**What changed for older projects?**

This replaces `/setup-matt-pocock-skills`. Existing configuration remains usable. Rebuild can discover earlier plans and trace their evolution. Missing evidence stays visible. The index alone cannot confirm a story or prove delivery.

## It's working if

- Repeating QUICK preserves the tracker and leaves root guidance alone.
- FULL links the reviewed configuration and one index from the maintained root instructions.
- After rebuild, a fresh session can find an active plan, its predecessors and the evidence for progress.

## Where it fits

[Ask Matt](./ask-matt.md) routes setup requests. [Refocus](./refocus.md) can use the index to recover a session. [Feedback loops](./setup-feedback-loops.md) can be configured separately.
