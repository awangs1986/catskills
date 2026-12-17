## What it does

`to-tickets` takes a plan, a [spec](https://www.aihero.dev/ai-coding-dictionary/spec), or the conversation you are in, and breaks it into a set of **[tickets](https://www.aihero.dev/ai-coding-dictionary/ticket)** on your issue tracker. Each ticket declares its **blocking edges**: the other tickets that have to finish before it can start.

Each **tracer bullet** delivers a behavior that a user, caller or operator can check independently. Before you approve the breakdown, the numbered proposal shows which ticket checks each agreed outcome. A ticket should fit in one fresh [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) so an agent in another [session](https://www.aihero.dev/ai-coding-dictionary/session) can pick it up.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/to-tickets`. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own.

| Where you are | What to run |
| --- | --- |
| You have a spec issue and the build spans several sessions | `/to-tickets`, or `/to-tickets #<spec_issue>` |
| The plan is only in the conversation, never written up | [to-spec](./to-spec.md) first for the recommended build route; standalone `/to-tickets` can still read the thread |
| A small planned change fits one context window | Prepare one demoable ticket if sufficient, then [implement-spec](./implement-spec.md) |
| Nothing is decided yet | [grill-with-docs](./grill-with-docs.md), then [to-spec](./to-spec.md) |
| A [wayfinder](./wayfinder.md) map has cleared | [to-spec](./to-spec.md) first, to collapse the map, then `/to-tickets` |

Tickets that `to-tickets` produced are agent-ready by construction. Don't run [triage](./triage.md) over them. Triage is for work that arrived from someone else.

## Prerequisites

`to-tickets` publishes into a tracker, so [setup-matt-pocock-skills](./setup-matt-pocock-skills.md) must have configured one for this repo, along with the triage-label vocabulary. Either kind works: a real tracker like GitHub or Linear, or local markdown files under `.scratch/`, which work with no extra setup.

## Tracer bullets, not layers

A **horizontal** slice ships one layer of the change. Nothing works until every layer has landed, and each ticket's acceptance criteria have to reach into work that another ticket owns. A **vertical** slice (the tracer bullet) ships one thin path through all the layers at once, so it is verifiable alone and owns everything it grades.

This is the rule people break most often. One team ran a 26-ticket stack sliced by layer (corpus, producer, aggregator, selector) and got roughly twenty agent runs per closed ticket, about three quarters of them rework. Their own post-mortem traced every failure class back to the horizontal slicing rather than to the implementations.

The agent reopens the agreed sources, including earlier decisions and any spec behind a shorter task list. It checks each promise against a concrete acceptance criterion before showing you the proposal. You review scope, size and dependencies together. After approval it reads back what reached the tracker and reports any differences.

## Blocking edges

The edges are the point of the artifact. They work in two ways, depending on the tracker:

| Tracker | Where the edges live | How you work them |
| --- | --- | --- |
| Local markdown | Text in one file per ticket under `.scratch/<feature>/issues/<NN>-<slug>.md`, numbered blockers-first | `/implement-spec` reads the edges and recorded integration progress |
| A real tracker (GitHub, Linear) | Native blocking links, or sub-issues where the tracker has them | Any ticket whose blockers are done is on the **frontier** and can be grabbed |

The edges live in the ticket either way. The tracker only decides whether anything can act on them in parallel. `to-tickets` produces the artifact; running it (one session at a time, or a fleet) is your job, not the skill's.

## The wide-refactor exception

One shape breaks the tracer-bullet rule. A **wide refactor** is a single mechanical change (rename a column, retype a shared symbol) whose **blast radius** covers the whole codebase. One edit breaks thousands of call sites, so no vertical slice can land green.

`to-tickets` sequences that as **expand–contract** instead:

- **Expand**: add the new form beside the old, so nothing breaks.
- **Migrate**: move call sites over in batches sized by blast radius (per package, per directory), one ticket per batch, each blocked by the expand. CI stays green because the old form still exists.
- **Contract**: delete the old form once no caller remains, in a ticket blocked by every migrate batch.

Where even the batches can't stay green alone, they share an integration branch and all block a final integrate-and-verify ticket. CI only has to be green at that ticket.

## Common questions

**Why did I get a whole set of tickets for the app and just one vague line for the service behind it?**

A demo of the app can succeed even if the service works only for that app. When both are deliverables, the breakdown must show how to check the service with another caller. For example, a print app can submit a job successfully while a queue sends duplicate jobs or accepts expired receipts. The queue's own checks expose those failures. The integration check still matters.

**Can it repair tickets I already have?**

Give it the plan and existing tickets. It compares promises with actual acceptance checks, shows gaps and proposes the smallest changes for approval. Existing ticket references stay intact. It leaves the parent issue alone.

**It produced twelve tickets for a three-line change.**
Over-decomposition is the most reported problem with this skill, and many users see it. The [model](https://www.aihero.dev/ai-coding-dictionary/model) defaults to atomic units and loses the grouping that would make them meaningful. The quiz step is where you fix this. Ask it to merge tickets, and it will. A small planned change can have one ticket rather than an artificial multi-ticket graph. `/implement-spec` still needs the spec and associated execution work; use [tdd](./tdd.md) directly for a tiny concrete behavior.

**The tickets came out one per layer: all the schema in one, all the API in another.**
This is the failure the vertical-slice rule is written against, and the skill still produces it sometimes. Catch it at the quiz step by asking one question per ticket: what can I demo when this is done? A ticket with no answer is a horizontal slice. Some people add a "demo path" line to each ticket for this reason, and report that it pushes the model toward vertical slices.

**On GitHub the tickets weren't created as sub-issues of the spec issue.**
This is a known bug, and it is not fixed. It has been reported across a dozen runs and several models, [most fully in issue #554](https://github.com/mattpocock/skills/issues/554), and it is worse on Codex than on Claude. `gh` has supported this natively since v2.94: `gh issue create --parent <n>`, and `gh issue edit <parent> --add-sub-issue <n>` after the fact. Until the tracker template prefers those, the reliable fix is to add the parent links yourself after a run.

**"Blocked by" was written into the issue body instead of a real blocking link.**
This is the same kind of problem, [reported in issue #513](https://github.com/mattpocock/skills/issues/513), where the agent even stated that GitHub has no native blocking relationship at all. It does: `gh issue create --blocked-by 12,15`. Because the skill publishes blockers first, their numbers are always available at creation time. The body text is meant to be the fallback for trackers with no native edge, not the default.

**Where do the local tickets go? The v1.1 notes said a root-level `tickets.md`.**
They did, and that was a bug. A single shared file also caused race conditions when parallel agents wrote to it. Local mode now writes one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, in dependency order, matching the layout the local tracker template already described. The `NN` prefix identifies each local ticket. Start `/implement-spec .scratch/<feature-slug>/spec.md` with the parent spec; the orchestrator reads those ticket files and their blocking relationships.

**It kept truncating when it tried to read my spec.**
The agent looks for the original plan, full spec and relevant comments. If a required section remains unreadable, the proposal identifies the gap and publication waits for that part. A shorter recap can hide whole requirements.

**The acceptance criteria graded nothing: some passed before any work was done.**
Ask which check would fail if that promise were broken. A title or dependency cannot answer that. An existing behavior can be a valid regression check when the agent identifies its evidence and explains what must still hold after the change.

**The tickets are published. How do I actually run them?**

Type `/implement-spec <spec reference>`. It reads the prepared graph, dispatches independent ready tickets to isolated worktrees, and advances dependents as blockers integrate. Keep the coordinator running rather than clearing it between tickets. Verification, test audit, and review run on the integrated result before accepted work closes through the configured tracker.

## It's working if

- Every ticket has an answer to "what can I demo when this is done?", and the answer is behaviour, not a layer.
- You can find the ticket number and observable check for each requirement, including clauses grouped together in the source.
- The proposal includes blockers, explicit deferrals and any gaps before publication. The final references point to saved criteria.
- The ticket at the top has no blockers and can be started immediately.
- Nothing in a ticket body is a file path or a line number, except a snippet a prototype produced.
- Each ticket reads like something a fresh session could finish without you in the room.
- Prefactoring, where it found any, is at the front of the order rather than mixed into feature tickets.

## Where it fits

`to-tickets` is a step in the main build chain:

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → code-review → retro
```

Upstream is [to-spec](./to-spec.md), which supplies the settled destination and decisions. Keep planning in one context window. Downstream is [implement-spec](./implement-spec.md), the recommended build route: it reads blocking edges as a task graph, runs ready tickets in parallel worktrees, and validates the integrated result before close-out. [ask-matt](./ask-matt.md) routes the whole set.
