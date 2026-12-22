## What it does

`match-story` checks whether someone can turn your story into a faithful plan. Once the whole experience makes sense, can be delivered and has a visible way to tell whether it worked, **the questions stop**. A confirmed story can pass immediately.

The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) works out the technical details. You only need to decide what the product should do when the missing answer changes the result.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

Type `/match-story` to check an existing story. Only you can start it. Your own messages in the conversation are enough. No repository, tracker or separate spec is required.

| Situation | Next step |
| --- | --- |
| You want to tell the story in your own words | [tell-a-story](./tell-a-story.md) |
| You want to catch gaps before planning | `/match-story <story reference>` or supply the original conversation |
| You already know what to build and want a plan | [to-plan](./to-plan.md) directly |
| You want to explore design trade-offs in depth | [grill-with-docs](./grill-with-docs.md) |

## What makes a story ready?

The agent checks three things privately, using only the intended experience and its actual constraints.

- **Coherence.** The user can get from a starting point to a useful result. All promised interactions fit together.
- **Feasibility.** There is a credible way to deliver the intended result. The agent can choose how to build it during planning.
- **Verification.** Someone could observe the result and tell whether the promise was met.

A comparison can clarify your intent. Only the part you actually adopt becomes a requirement. The agent asks one question at a time, and only when it cannot write a faithful plan without your decision.

| Verdict | What happens next |
| --- | --- |
| READY | Every current product and interaction passes all three checks. The confirmed revision travels with the planning command. |
| PARTIAL | Independent work can proceed. The handoff names the ready parts and keeps the remaining IDs and reasons in Open. |
| BLOCKED | No part can be planned faithfully yet. The agent identifies the specific missing source, decision, confirmation or delivery constraint. |

## Common questions

**What if I know what I want but cannot explain how to build it?**

Describe what someone does and what changes for them. The agent investigates facts and proposes the engineering approach during planning. A human observation can be enough to check an experience. You need no test script.

**Will I have to tell the story twice?**

No. A short answer works when its meaning is clear from context. The agent preserves the answer and records the options separately. Only a new or changed revision needs confirmation. It never rewrites your story to fit a proposed solution.

**What if I cannot answer a question?**

The agent identifies what still depends on the decision and stops asking. The handoff keeps the blocked scope visible while independent work can proceed. No extra planning document is needed.

## It's working if

- The agent asks about the result you want in words you can answer.
- A complete, confirmed story goes straight to planning without a technical interview.
- A working first feature never hides another blocked product.
- The next agent can identify the confirmed revision and every unresolved outcome.

## Where it fits

An optional check between [tell-a-story](./tell-a-story.md) and [to-plan](./to-plan.md). The plan carries the details needed by [to-tickets](./to-tickets.md). [ask-matt](./ask-matt.md) maps the wider workflow.
