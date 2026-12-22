## What it does

`match-story` checks whether your existing product story is precise enough for an agent to write a faithful technical execution plan. It reads the original story and the planning skill's readiness criteria. A complete story passes with **zero questions**.

It is not another broad interview. Only an ambiguity or missing decision that changes the product, scope, compatibility, or acceptance can justify a question. Factual research and reversible implementation choices belong to the agent.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/match-story`, and the agent won't reach for it on its own.

| Situation | Next step |
| --- | --- |
| You have not yet described the intended product | [tell-a-story](./tell-a-story.md) |
| You have a confirmed story and want to check planning readiness | `/match-story <story reference>` |
| You need a broader design or architectural interview | [grill-with-docs](./grill-with-docs.md) |
| The story is ready for implementation planning | [to-plan](./to-plan.md) |

## Prerequisites

Use the matching story.md or the user's original story in the conversation. There is no tracker or setup requirement.

## Questions earn their place

A question has to change a concrete outcome. "At most three pinned notes" leaves open what happens when you add a fourth. If rejecting versus replacing an existing pin changes a promised journey, ask that question. How to encode the limit in storage is the planning agent's choice.

The skill returns READY, PARTIAL, or BLOCKED with the specific scope that can be planned. It keeps original story entries unchanged and appends only confirmed user decisions. The confirmed story remains the experience reference for downstream work.

## Common questions

**Will it ask me every question from Grill?**

No. It checks the existing evidence and skips settled, irrelevant, deferred and reversible choices. A complete story needs no questions.

**Does it generate another plan or spec?**

No. It prepares the existing source for [to-plan](./to-plan.md) without duplicating it. The plan is the next step, not a second deliverable from this skill.

**What happens if one question is still unanswered?**

Only the affected scope stays open. Other parts can proceed to planning independently.

## It's working if

- You are never asked to restate an answer that is already clear.
- Each question identifies an actual consequential difference.
- The story's original words and approved revision are intact.
- The next agent knows precisely which parts can be planned.

## Where it fits

The optional readiness gate between [tell-a-story](./tell-a-story.md) and [to-plan](./to-plan.md). It replaces routine grilling for a story-led change, not broader design exploration. [ask-matt](./ask-matt.md) maps the other routes.
