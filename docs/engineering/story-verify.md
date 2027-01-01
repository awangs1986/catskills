## What it does

Compare the experience people were promised with what they can actually do. The comparison starts from the confirmed story, even when every ticket passed. Results stay in the conversation. No files, issues, or product state change.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

Type `/story-verify` at any stage, or let the agent use it for a story acceptance request. [Verify](./verify.md) can supply current observations after a technical walk. Include a story path or release if several fit.

## Common questions

**Can every ticket pass while the story fails?**

Yes. Several releases can add enough prerequisites to block a promised task or recovery path. The comparison identifies the impact on the person using it. An extra safeguard alone does not prove drift.

**Can I use it before implementation is finished?**

Yes. An outstanding promise is pending. A promise dropped from a supposedly complete plan can already be identified as drift.

**What if I have no running application?**

The agent can inspect existing evidence. A code change or a green ticket alone cannot establish what a user experienced. Missing observations stay unverified. A confirmed inline story works without an index.

**Will it fix the problem?**

It only reports the gap. [Refocus](./refocus.md) helps recover the current task. [To Plan](./to-plan.md) can repair a plan that lost an outcome.

## It's working if

- You can trace each conclusion to the correct original entry and available evidence.
- A missed outcome stays visible beside passing ones.
- Running it again leaves the project and tracker untouched.

## Where it fits

[Tell a Story](./tell-a-story.md) preserves intent. [Match Story](./match-story.md) checks readiness for planning. Story Verify checks the result. [Ask Matt](./ask-matt.md) maps the full workflow.
