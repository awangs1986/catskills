## What it does

`/to-list` turns an agreement into a **feature list** another agent can pick up. Each entry describes a result, how to observe it and what evidence exists. The list keeps a link to the design so the next session can recover the reasons behind a check.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

Type `/to-list` or let the agent use it when you ask for a persistent JSON acceptance checklist. Give it a plan path, a current spec or a small task you have already settled. [To Plan](./to-plan.md) can also call it when saving ready work. Ask for a preview to see the proposed list without saving it.

Use [to-plan](./to-plan.md) to settle a design. Choose [to-tickets](./to-tickets.md) for published issues or existing ticket work. A feature list needs no tracker.

## Common questions

**Will the first part of a long discussion survive?**

The agent checks the whole agreement. Each product gets a demonstration of its own, and any promised interaction gets a check too. When only part is ready, you see which commitments are still waiting and why.

**Does every requirement become a separate feature?**

A change and its regression checks can share one demonstration. The entry links all relevant requirement IDs. A restriction on how to do the work stays with the result it protects.

**What does the next session need?**

Bring `.scratch/<change>/feature_list.json` and the plan or spec it points to. An independent small task can carry its agreement inside the file. Keep referenced evidence available as well. When you want the work done, start [implement-spec](./implement-spec.md) with the list path. Creating the list grants no execution or publication authority.

**Does revising the plan reset progress?**

IDs and valid observations survive. `NOT_RUN` means no check has run. `FAIL` records a demonstrated failure. `PASS` needs evidence for the tested version. `STALE` keeps an earlier result visible when it can no longer establish the current promise.

## It's working if

- A new reader can repeat the checks without guessing what success looks like.
- A shared rule has a check at each affected entry point. Unrelated features can proceed independently.
- Repeating the same request leaves your file and earlier evidence intact.

## Where it fits

Use this on its own or alongside planning. [verify](./verify.md) gathers runtime evidence during the build. [ask-matt](./ask-matt.md) maps the other planning and delivery options.
