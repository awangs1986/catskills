## What it does

`to-plan` turns an agreed change into one technical execution plan that [to-tickets](./to-tickets.md) can use directly. Before choosing a design, the agent accounts for every promised deliverable and interaction, including earlier decisions that a short recap may have missed. Each section keeps one outcome beside its current code, proposed approach, dependencies and evidence.

The file must be sufficient for a fresh agent to draft tickets without the conversation or repository. It applies to one change or release. Once that work ships or is superseded, the plan explains past choices. It cannot veto the next release.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

For a story-led change, keep the confirmed source and revision in the plan. A [match-story](./match-story.md) PARTIAL handoff keeps every blocked product and interaction under Open with its IDs and reasons. The ready work includes the facts and checks a ticket writer will need without reopening the story. If you discussed the technical approach, the plan separates binding decisions from suggestions and checks the route against the story. You can skip the discussion without delaying planning.

## When to reach for it

You invoke this by typing `/to-plan`. The agent won't reach for it on its own.

| Your situation | Next step |
| --- | --- |
| The team can describe success and wants a technical approach | `/to-plan` in the discussion or with a reference to it |
| You selected findings from [fresh-code](./fresh-code.md) | `/to-plan <report path> <selected IDs>` keeps the selected IDs and checks the evidence against current code |
| People disagree about a result or a counterexample | [grill-with-docs](./grill-with-docs.md) to settle that question |
| A current plan already covers the outcomes | [to-tickets](./to-tickets.md) with that plan |
| The project explicitly requires a published [spec](https://www.aihero.dev/ai-coding-dictionary/spec) | [to-spec](./to-spec.md) remains available |

## Prerequisites

The agent needs the discussion or decision sources and access to the relevant workspace. No tracker setup is required for planning. The default location is `.scratch/<change>/plan.md`. An inline draft also works for a handoff in the same conversation.

## What another agent needs

A fresh agent needs the agreed outcome, current behavior, relevant constraints, proposed approach, dependencies and observable checks for each deliverable. Keep the original meaning of comparisons without carrying incidental details into scope.

| Agreement | What travels into a ticket |
| --- | --- |
| Independent use | A separate check that demonstrates the promised behavior on its own |
| Shared restriction | A reference to the rule and an observable check on each affected path |
| Interaction between deliverables | A check that follows the outcome across the handoff |

## Common questions

**What should I send to an agent that has never seen the project?**

Send just `plan.md` to an agent with [to-tickets](./to-tickets.md). It contains the local vocabulary, relevant current behavior, decisions, limits, shared contracts, dependencies and evidence needed for each outcome. References help check those facts later. If a material decision is missing, the agent identifies the affected work and keeps it open.

**Do I have to run `/to-spec` before or after this?**

No. Start with the original discussion. Give the resulting plan directly to `/to-tickets <plan reference>`. After ticket approval, use `/implement-spec <plan reference>`. The command name still works with a plan and no spec file.

**Does one section mean one ticket?**

No. A section gathers the facts for a deliverable. A single public demo might prove several commitments, or one deliverable might need several separately verifiable tickets.

**Do I need to install `writing-for-agents` too?**

No. The plan already uses the relevant [writing principles](../productivity/writing-for-agents.md). The agent checks for omissions before design, keeps related facts together and describes observable results for restrictions. It needs no second writing skill or separate planning document.

**What if the proposed design turns out to be wrong?**

Use the probe and fallback in the plan. Explain a change of approach on the affected ticket. Changing agreed behavior, extending scope or dropping promised compatibility needs your decision. The implementation still honors the project's approval rules.

**How does the plan handle something I said to leave out?**

| What you decided | Where it goes |
| --- | --- |
| Explicit prohibition | A forbidden effect with an ID and an observable check for every affected path |
| Work postponed by agreement | Deferred work, with the reason if known |
| Unresolved decision | An open question identifying the affected work |

**Can the plan keep one deliverable from disappearing behind another?**

Each independently promised outcome gets its own checks. Any agreed interaction has its own check too. The ticket proposal shows where each ID lands.

## It's working if

- A fresh agent can locate the first change, see which assumptions need checking and explain how to demonstrate success.
- Each section and the shared rules it names explain how to accept that deliverable. Each shared restriction has a check on every affected path.
- You can trace each binding outcome back to an agreement and forward to ticket criteria.
- An earlier release's temporary restriction stays in its historical context.
- Planning produces one document. You still approve the breakdown before tickets are published.

## Where it fits

The default planning step between [grill-with-docs](./grill-with-docs.md) and [to-tickets](./to-tickets.md). [implement-spec](./implement-spec.md) uses the same plan with the approved tickets. [ask-matt](./ask-matt.md) maps the whole collection.
