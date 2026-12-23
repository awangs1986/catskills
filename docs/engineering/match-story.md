## What it does

`match-story` checks whether your product story is coherent, feasible and verifiable. A complete, confirmed story needs **zero product questions**. You get a readiness verdict and a handoff you can use immediately.

The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) offers once to discuss how to build the product. If you opt in, you can shape the technical approach from the overall design down to the details that matter to you. The approach must also respect the confirmed story.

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
| You want a say in how this story is implemented | Request the technical round in `/match-story` or accept its invitation |
| You want a broader design discussion outside the story | [grill-with-docs](./grill-with-docs.md) |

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

## The optional technical round

| Your choice | What happens |
| --- | --- |
| You want to discuss the approach | The agent recommends an overall direction and explains the trade-offs. Together you work through how the parts interact, then the decisions and checks that matter. |
| You want the agent to decide, decline or go straight to planning | Use the existing handoff. There is no second invitation. |
| You want to stop partway through | Carry your decisions into planning and leave remaining choices to the agent. Unresolved blockers stay visible. |

The agent checks whether the design holds together, can be built, can be verified and **respects the confirmed story**. If the design would change a promised outcome, the agent identifies the conflict and revises the approach. Changing the product requires your explicit decision and confirmation of the affected story revision.

## Common questions

**What if I know what I want but cannot explain how to build it?**

You can skip the whole technical round. The first round already gives you the next step. The invitation alone never blocks planning.

**Does discussing an approach make it mandatory?**

Only choices you explicitly make binding become constraints. The handoff distinguishes them from preferences, recommendations and open risks. An inline handoff preserves the original entries separately. A file handoff points to the exact revision. The discussion stays separate from the original story.

**Will I have to tell the story twice?**

No. A short answer works when its meaning is clear from context. The agent preserves the answer and records the options separately. Only a new or changed revision needs confirmation. The agent asks for that confirmation in its own turn, separately from the optional technical discussion. It never rewrites your story to fit a proposed solution.

**What if I cannot answer a question?**

The agent identifies what still depends on the decision and stops asking. The handoff keeps the blocked scope visible while independent work can proceed. No extra planning document is needed.

## It's working if

- The agent asks about the result you want in words you can answer.
- You can start planning immediately or accept one invitation to discuss the technical approach.
- The agent checks the design against the original experience before recommending it.
- A working first feature never hides another blocked product.
- The next agent can identify the confirmed revision and every unresolved outcome.

## Where it fits

An optional check between [tell-a-story](./tell-a-story.md) and [to-plan](./to-plan.md). The plan carries the details needed by [to-tickets](./to-tickets.md). [ask-matt](./ask-matt.md) maps the wider workflow.
