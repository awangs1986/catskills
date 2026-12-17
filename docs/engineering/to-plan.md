## What it does

`to-plan` turns an agreed change into one technical execution plan that [to-tickets](./to-tickets.md) can use directly. It reads the discussion, current code and tests. Each commitment has a stable ID and an observable check. The implementation route can change as the agent learns more.

The file must be sufficient for a fresh agent to draft tickets without the conversation or repository. It applies to one change or release. Once that work ships or is superseded, the plan explains past choices. It cannot veto the next release.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/to-plan`. The agent won't reach for it on its own.

| Your situation | Next step |
| --- | --- |
| The team can describe success and wants a technical approach | `/to-plan` in the discussion or with a reference to it |
| People disagree about a result or a counterexample | [grill-with-docs](./grill-with-docs.md) to settle that question |
| A current plan already covers the outcomes | [to-tickets](./to-tickets.md) with that plan |
| The project explicitly requires a published [spec](https://www.aihero.dev/ai-coding-dictionary/spec) | [to-spec](./to-spec.md) remains available |

## Prerequisites

The agent needs the discussion or decision sources and access to the relevant workspace. No tracker setup is required for planning. The default location is `.scratch/<change>/plan.md`. An inline draft also works for a handoff in the same conversation.

## What another agent needs

Try the [standalone example plan](../examples/notes-2-plan.md) in a fresh session with `/to-tickets`. It includes everything the ticket writer needs for a fictional release. Look for independent outbox checks, the editor experience and their interaction.

Imagine that release 1 required an internet connection. For release 2 you agree that edits must survive going offline and reopening the app. The agent finds the save path and a test that rejects offline edits. It points out the conflict, identifies which earlier guarantee still matters and proposes how to make the first edit survive a restart.

| Plan entry | What travels into a ticket |
| --- | --- |
| N1, offline recovery | Edit offline, close and reopen while still offline. The exact new text must be present. A cached screen before restart proves too little. |
| N2, synchronization | Reconnect and read from a second client. The changed note must appear there. |
| Proposed local queue | A starting approach. A worker can reuse an existing store and record why if it preserves N1 and N2. |

## Common questions

**What should I send to an agent that has never seen the project?**

Send just `plan.md` to an agent with [to-tickets](./to-tickets.md). It contains the local vocabulary, relevant current behavior, decisions, limits, shared contracts, dependencies and evidence needed for each outcome. References help check those facts later. If a material decision is missing, the agent identifies the affected work and keeps it open.

**Do I have to run `/to-spec` before or after this?**

No. Start with the original discussion. Give the resulting plan directly to `/to-tickets .scratch/notes-v2/plan.md`. After ticket approval, use `/implement-spec .scratch/notes-v2/plan.md`. The command name still works with a plan and no spec file.

**What if the proposed design turns out to be wrong?**

Use the probe and fallback in the plan. Explain a change of approach on the affected ticket. Changing agreed behavior, extending scope or dropping promised compatibility needs your decision. The implementation still honors the project's approval rules.

**How does the plan handle something I said to leave out?**

| What you decided | Where it goes |
| --- | --- |
| Preview must never send a message | An ID under Forbidden effects, with a check for zero sends on each preview path |
| Export is deferred to a later release | Deferred work, with the reason if known |
| You still need to decide how to handle duplicate names | An open question identifying the affected work |

**Can the plan keep a reusable service from disappearing behind its first client?**

Each gets its own outcomes and independent checks when both are in scope. Their integration has its own check too. The ticket proposal shows where each ID lands.

## It's working if

- A fresh agent can locate the first change, see which assumptions need checking and explain how to demonstrate success.
- You can trace each binding outcome back to an agreement and forward to ticket criteria.
- An earlier release's temporary restriction stays in its historical context.
- Planning produces one document. You still approve the breakdown before tickets are published.

## Where it fits

The default planning step between [grill-with-docs](./grill-with-docs.md) and [to-tickets](./to-tickets.md). [implement-spec](./implement-spec.md) uses the same plan with the approved tickets. [ask-matt](./ask-matt.md) maps the whole collection.
