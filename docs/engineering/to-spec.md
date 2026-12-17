## What it does

`to-spec` turns the conversation you have just had into a **[spec](https://www.aihero.dev/ai-coding-dictionary/spec)**, and publishes it to your issue tracker as a single issue.

It checks the draft against the original agreement. Each promised outcome keeps an ID and an observable acceptance criterion, even when the latest discussion focused on just one part of the work.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/to-spec`; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own.

Reach for it when agreed planning needs a durable spec for the recommended implementation route. Keep a single-session feature concise; multi-session work needs enough detail for isolated workers:

| Where you are | What to run |
| --- | --- |
| You haven't decided anything yet | [grill-with-docs](./grill-with-docs.md) first |
| Decided, and the planned work fits one [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) | A concise spec, [to-tickets](./to-tickets.md), then [implement-spec](./implement-spec.md); one ticket can be enough |
| Decided, and the work spans several sessions | `/to-spec`, then [to-tickets](./to-tickets.md) |
| A [wayfinder](./wayfinder.md) map has cleared | `/to-spec #<map_issue>` |

## Prerequisites

`to-spec` publishes the spec as an issue, so [setup-matt-pocock-skills](./setup-matt-pocock-skills.md) must first configure a tracker and the triage-label vocabulary for this repo. Either kind of tracker works: a real tracker like GitHub, or local markdown files under `.scratch/`, which work with no extra setup.

## The spec is a decision record

The spec exists because context windows end. You settled many things while [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling): the shape of the solution, the choices you argued through, and what you deliberately refused. All of that is in one conversation that you are about to clear. The spec keeps it.

The spec groups requirements by deliverable. A service, its first client and their interaction can each have their own promises. If one source paragraph specifies both a limit and what happens when you exceed it, both checks stay visible under that source ID. User stories illustrate the agreed journeys. The same IDs carry into ticket criteria.

## Seams before prose

Before publishing, `to-spec` checks the **seams** with you. These are the public interfaces where the results can be observed. It reuses your explicit confirmation when the boundaries are unchanged. A service may need its own check when a client could appear to work with just one hard-coded response.

Other skills use those agreed seams later. [tdd](./tdd.md) works only at seams you agreed in advance. [code-review](./code-review.md) reviews the diff against the spec, so a seam nobody agreed to shows up as a review finding. Both connections go through this document. That is why you should take the seam conversation seriously here, and not leave it for implementation.

## Common questions

**We settled four things, but the last few messages only discuss two. What survives?**

All four agreed outcomes remain in scope unless you changed them. The agent checks the earlier agreement, plans and corrections against the draft. It restores clear omissions itself. If a missing source or contradiction makes the scope uncertain, it points out the specific gap before publishing. A conversation alone is enough when that is where you made the decisions.

**Where did `/to-prd` go?**
It is this skill, renamed in v1.1. "Spec" is now the one term used throughout, and the old `to-prd` slug no longer works, so reinstall under the new name. The old vocabulary is replaced by the pair *spec* and *tickets*. The spec is the destination and the decisions that fix it. The [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) are the steps that get there. If you change direction, delete the unfinished tickets and keep the spec.

**Why does the spec get the `ready-for-agent` label? I don't want an agent implementing off it.**
The label means "no further triage needed": the document is complete enough for an agent to work from. It marks an input, not a work order. But [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) agents that poll for `ready-for-agent` cannot see that difference. They will try to build the whole spec in one run instead of picking up the ticket slices. This is the most-reported problem with the skill. Until it changes, exclude the parent spec explicitly in your AFK agent's prompt, or remove the label after `/to-tickets` has run.

**Why not go straight from grilling to `/to-tickets` and skip the spec?**

The recommended `/implement-spec` route needs a spec pointer and associated tickets. Capture the agreed reasoning in a concise spec rather than repeating the interview; a small feature may have one ticket. Keep the spec as the destination and the tickets as its execution graph. A tiny, already clear behavior can use [tdd](./tdd.md) directly.

**I just finished a wayfinder map. What do I feed it?**
Give it the main map issue, `/to-spec #<map_issue>`, not the individual decision tickets. [wayfinder](./wayfinder.md) produces decisions spread across a map, not deliverables. `to-spec` collapses them into one document you can build from. If you loop the map straight into `/implement-spec`, you lose that step.

**Is the spec for me to review, or is it just for the agent?**
Start with the list of deliverables and requirement IDs. Check the acceptance criteria, test boundaries and exclusions. A short spec can be complete when the change is small.

**Do I keep the spec frozen once tickets start, or let the agent rewrite it?**
Nothing keeps it in sync. In practice it is a snapshot of what you knew at that moment, and it goes out of date the first time implementation teaches you something. Treat it as disposable after the work ships. Your `GLOSSARY.md` and ADRs are the files meant to last. If you learn something during implementation that should last, put it there, not in an edited spec.

**My work is a refactor or a module boundary, not a feature. Does the template fit?**
Yes. An interface contract or invariant can have a direct acceptance check without inventing a persona. The implementation and testing sections keep the agreed design and its test boundaries.

**Will it check the tracker for related work, or cite the ADRs it's respecting?**
No to both. It reads and follows the ADRs for the area it touches, but it does not link them. It also does not search the tracker for overlapping issues before it writes, so a spec can duplicate work that someone already filed, and nothing warns you. If the area is busy, search the tracker yourself first.

**`/to-tickets` couldn't read my spec: it kept truncating.**
Keep the original plan and spec accessible. [to-tickets](./to-tickets.md) checks them even in the same conversation and reports any missing section that prevents a complete breakdown.

## It's working if

- Each deliverable has checkable outcomes that preserve the original limits, exclusions and failure cases.
- It shows you the seams before it writes, and proposes as few as it can.
- It uses your project's nouns, not generic product-management boilerplate.
- You remember making every decision in it. It invented nothing to fill a section.
- The out-of-scope section lists real things. The things you refused are usually the most useful lines on the page.

## Where it fits

`to-spec` records the agreed plan for the recommended build chain. Keep a small feature concise and a larger one self-contained:

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → code-review → retro
```

Upstream, [grill-with-docs](./grill-with-docs.md) makes the decisions that this skill only records, and a finished [wayfinder](./wayfinder.md) map joins the chain here. Downstream, [to-tickets](./to-tickets.md) cuts the spec into tracer-bullet tickets for [implement-spec](./implement-spec.md) to build. When you're unsure which skill or flow fits, [ask-matt](./ask-matt.md) routes you.
