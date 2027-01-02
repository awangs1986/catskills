## What it does

Compare the experience people were promised with what they can actually do. The comparison starts from the confirmed story, even when every feature or ticket passed. Results stay in the conversation. No files, issues, or product state change.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

Type `/story-verify` at any stage, or let the agent use it for a story acceptance request. [Verify](./verify.md) can supply current observations after a technical walk. Include a story path or release if several fit.

## Common questions

**Can every check pass while the story fails?**

Yes. Several releases can add enough prerequisites to block a promised task or recovery path. The comparison identifies the impact on the person using it. An extra safeguard alone does not prove drift.

**Can two entry points share a passing result?**

Only when the evidence actually shows both. The agent opens available evidence for the relevant build and compares each promised interaction with the original story. A passing [feature list](./to-list.md) entry for one path leaves the other unverified.

**Can I use it before implementation is finished?**

Yes. Ready work can still be pending. An outcome missing from a plan that should cover it can already be identified as drift.

**What if I have no running application?**

It reads existing evidence only. It will not even run a read-only command in the product to fill a gap. Unobserved behavior stays unverified. A confirmed inline story works without an index.

**Will it fix the problem?**

It reports the earliest gap. A promise missing from the [plan](./to-plan.md) belongs there first. A missing check belongs in the list or tickets. A product defect needs a repair and fresh evidence. [Refocus](./refocus.md) helps recover the current task.

## It's working if

- You can trace each conclusion to the correct original entry and available evidence.
- A missed outcome stays visible beside passing ones.
- Running it again leaves the project and tracker untouched.

## Where it fits

[Tell a Story](./tell-a-story.md) preserves intent. [Match Story](./match-story.md) checks readiness for planning. Story Verify checks the result. [Ask Matt](./ask-matt.md) maps the full workflow.
