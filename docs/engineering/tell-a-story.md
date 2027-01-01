## What it does

`tell-a-story` helps you describe the product you want before you have to write technical requirements. You are the only storyteller. The agent asks about important missing parts of the experience and organizes your exact words into a confirmed `story.md`, rather than rewriting the story into its own narrative.

The story is an experience reference for the finished product: even if the plan and tickets are complete, a later acceptance pass should return to the user's original intended experience.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/tell-a-story`, and the agent won't reach for it on its own.

| Your situation | Start with |
| --- | --- |
| You can picture using the product but cannot write requirements | Tell the story in your own words |
| You already shared the story but need to refine a decision | Revisit the saved story and add your correction |
| The story is clear but detailed design decisions remain | [grill-with-docs](./grill-with-docs.md) |
| You need to understand or reassess actual code | [research](./research.md) or [fresh-code](./fresh-code.md), not an agent-invented story |
| You need proof that the built thing delivers the experience | [cattytest](./cattytest.md) and [verify](./verify.md) |

## Prerequisites

No issue tracker or setup is needed. The confirmed story goes in the project's story location or `.scratch/<feature>/story.md` by default. A read-only workspace can receive the complete Markdown inline instead.

## The story stays yours

The agent listens for your product vision, the steps someone takes, important limits, technical ideas, mental model and release scope. These guide how it indexes your words. It invites you to fill gaps that make the experience hard to follow. You can leave the entire implementation and test strategy to the agent.

The file preserves your original messages in chronological order. A category index links to them. Your comparisons stay intact. Only the details you adopt become requirements. Corrections govern the passages they change. Code observations stay separate. Once confirmed, your story remains available for final acceptance.

After you confirm the finished story, the agent offers [match-story](./match-story.md) once with the reference ready. You choose whether to start it. You can also go straight to planning.

## Common questions

**Does the agent write my story or make it sound more professional?**

No. It may organize headings, IDs and categories, but it does not paraphrase, polish, translate or fill the missing content. You provide any clarifications and corrections in your own words.

**What if I have not chosen a technical stack?**

Leave it to planning. The story separates binding choices from tentative ideas and open decisions. It is not a forced technical questionnaire.

**Do I have to write a spec?**

No. Confirming the story produces `story.md`. A separate product SPEC or proposed BACKLOG is optional and only produced when you request it. Neither is a published issue or permission to code.

**What if the product changes?**

Add your corrections as original entries, and confirm a new revision. Do not rewrite the story to excuse an implementation that missed the agreed experience.

## It's working if

- You speak naturally rather than fill out a requirements form.
- The agent asks about consequential gaps and leaves optional choices open.
- You can compare the saved entries with your own messages and find exact matches.
- The invitation leaves you in control and preserves the confirmed revision.
- A later agent has the original experience, not only a technical decomposition.

## Where it fits

[match-story](./match-story.md) can check your confirmed story and offer one optional technical discussion before [to-plan](./to-plan.md). A complete story can go straight to planning when requested. The story survives the technical plan and ticket lifecycle and remains available to [verify](./verify.md) and [cattytest](./cattytest.md). [ask-matt](./ask-matt.md) routes the broader collection.
