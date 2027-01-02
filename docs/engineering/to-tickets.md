## What it does

`to-tickets` turns a technical plan, a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) or a conversation into a proposal for independently verifiable **[tickets](https://www.aihero.dev/ai-coding-dictionary/ticket)**. Each ticket lists only the dependencies that genuinely block it. Publication follows your approval.

Each **tracer bullet** delivers a behavior that a user, caller or operator can check independently. Before you approve the breakdown, the numbered proposal shows which ticket checks each agreed outcome. A ticket should fit in one fresh [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) so an agent in another [session](https://www.aihero.dev/ai-coding-dictionary/session) can pick it up.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/to-tickets`. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own.

| Where you are | What to run |
| --- | --- |
| Someone sent you a complete plan, with no chat or repository | `/to-tickets plan.md` to draft the breakdown in a fresh session |
| You have a plan ID or lost the path after compaction | The agent can find the plan through the repository index and verify the actual revision. Related plans stay outside the ticket set unless included in the agreed scope |
| You have a spec issue and the build spans several sessions | `/to-tickets`, or `/to-tickets #<spec_issue>` |
| The agreement is still in the conversation | Use [to-plan](./to-plan.md) for a portable technical handoff. `/to-tickets` can also read the thread directly |
| A small planned change fits one context window | Prepare one demoable ticket if sufficient, then [implement-spec](./implement-spec.md) |
| Nothing is decided yet | [grill-with-docs](./grill-with-docs.md), then [to-plan](./to-plan.md) |
| A [wayfinder](./wayfinder.md) map has cleared | [to-plan](./to-plan.md) first, to collapse the map, then `/to-tickets` |

Tickets that `to-tickets` produced are agent-ready by construction. Don't run [triage](./triage.md) over them. Triage is for work that arrived from someone else.

## Prerequisites

A preview needs only the agreement. For publication, configure the tracker through [setup-cat-skills](./setup-cat-skills.md). Local Markdown works without a label mapping or parent issue. Remote trackers follow their configured conventions.

If [a feature list](./to-list.md) already tracks this work, you can still preview a breakdown. Choose a single place to track execution before publishing. Existing work and evidence stay intact.

## Tracer bullets, not layers

A **horizontal** slice ships one layer of the change. Nothing works until every layer has landed, and each ticket's acceptance criteria have to reach into work that another ticket owns. A **vertical** slice (the tracer bullet) ships one thin path through all the layers at once, so it is verifiable alone and owns everything it grades.

This is the rule people break most often. One team ran a 26-ticket stack sliced by layer (corpus, producer, aggregator, selector) and got roughly twenty agent runs per closed ticket, about three quarters of them rework. Their own post-mortem traced every failure class back to the horizontal slicing rather than to the implementations.

When a plan governs, the agent checks every ticket against the active revision. It carries the product behavior, relevant design steps, real prerequisites and proof into each slice. Every binding criterion must trace to an obligation. The preview names any required technology, the evidence of its use and the tickets it affects. Adjustable methods stay in implementation notes. A proposed test does not become user-approved through ticket publication. Open and deferred decisions stay outside ready work without turning into prohibitions. The agent checks again after edits and before publication.

## Blocking edges

The edges are the point of the artifact. They work in two ways, depending on the tracker:

| Tracker | Where the edges live | How you work them |
| --- | --- | --- |
| Local markdown | Text in one file per ticket under `.scratch/<feature>/issues/<NN>-<slug>.md`, numbered blockers-first | `/implement-spec` reads the edges and recorded integration progress |
| A real tracker (GitHub, Linear) | Native blocking links, or sub-issues where the tracker has them | Any ticket whose blockers are done is on the **frontier** and can be grabbed |

The agent checks what each prerequisite actually supplies. If the preview can use a local file, it can proceed independently of the export service. If download needs a job ID and the job already requires export, download lists only the job as its direct blocker. The agent checks for cycles, missing dependencies and redundant links.

## The wide-refactor exception

One shape breaks the tracer-bullet rule. A **wide refactor** is a single mechanical change (rename a column, retype a shared symbol) whose **blast radius** covers the whole codebase. One edit breaks thousands of call sites, so no vertical slice can land green.

`to-tickets` sequences that as **expand–contract** instead:

- **Expand**: add the new form beside the old, so nothing breaks.
- **Migrate**: move call sites over in batches sized by blast radius (per package, per directory), one ticket per batch, each blocked by the expand. CI stays green because the old form still exists.
- **Contract**: delete the old form once no caller remains, in a ticket blocked by every migrate batch.

Where even the batches can't stay green alone, they share an integration branch and all block a final integrate-and-verify ticket. CI only has to be green at that ticket.

## Common questions

**Can I turn a small request into one local ticket?**

Yes. After `/setup-cat-skills quick`, give `/to-tickets` the settled change. If it fits one ticket and no plan or spec already governs, the approved ticket can carry its own inline plan and approval record. Use the returned file path with [implement-spec](./implement-spec.md), even in another session. Existing plans stay authoritative.

**What do I have to decide?**

For a ready breakdown, you decide whether to publish at the proposed ticket size. The dependency column explains what can run together. The agent handles the technical review. A preview alone needs no approval question and publishes nothing.

**Who decides where to test?**

The agent keeps confirmed boundaries and chooses public interfaces that can prove the remaining outcomes. For example, if a preview must never send mail, the check observes the preview and counts delivery attempts. A screenshot alone cannot establish zero sends. Each ticket records which boundaries you confirmed and which the agent selected. [tdd](./tdd.md) uses those choices during approved work. Explicit project approvals still apply.

**Can someone draft the tickets with only my plan?**

Yes. Give them the complete file. The agent reads every deliverable and interaction, then applies shared rules to each affected path. With explicit binding IDs, the preview uses those IDs and flags missing obligations for plan repair. Additional design details stay in notes. Older plans with global tables still work. If the plan treats a guess like a requirement, the agent flags that point and continues with independent work.

**Will a prohibition survive if I put it under exclusions?**

Yes. A promise that preview never sends a message requires an observation of zero sends. A decision to defer export creates no export ticket. A question about duplicate names stays open until decided.

**Why did I get a whole set of tickets for the app and just one vague line for the service behind it?**

A demo of the app can succeed even if the service works only for that app. When both are deliverables, the breakdown must show how to check the service with another caller. For example, a print app can submit a job successfully while a queue sends duplicate jobs or accepts expired receipts. The queue's own checks expose those failures. The integration check still matters.

**Can it repair tickets I already have?**

Give it the plan and existing tickets. It compares promises with actual acceptance checks, shows gaps and proposes the smallest changes for approval. Existing ticket references stay intact. It leaves the parent issue alone.

**It produced twelve tickets for a three-line change.**
Group checks that tell one coherent story. A small planned change can have one ticket. `/implement-spec` accepts that ticket and its plan. For a tiny concrete behavior you can also use [tdd](./tdd.md) directly.

**The tickets came out one per layer: all the schema in one, all the API in another.**
Each ticket needs a result a caller can demonstrate. If a database-only ticket cannot show an outcome, the agent should group the necessary work into a small end-to-end change before asking about size.

**On GitHub the tickets weren't created as sub-issues of the spec issue.**
This is a known bug, and it is not fixed. It has been reported across a dozen runs and several models, [most fully in issue #554](https://github.com/mattpocock/skills/issues/554), and it is worse on Codex than on Claude. `gh` has supported this natively since v2.94: `gh issue create --parent <n>`, and `gh issue edit <parent> --add-sub-issue <n>` after the fact. Until the tracker template prefers those, the reliable fix is to add the parent links yourself after a run.

**"Blocked by" was written into the issue body instead of a real blocking link.**
This is the same kind of problem, [reported in issue #513](https://github.com/mattpocock/skills/issues/513), where the agent even stated that GitHub has no native blocking relationship at all. It does: `gh issue create --blocked-by 12,15`. Because the skill publishes blockers first, their numbers are always available at creation time. The body text is meant to be the fallback for trackers with no native edge, not the default.

**Where do the local tickets go? The v1.1 notes said a root-level `tickets.md`.**
They did, and that was a bug. A single shared file also caused race conditions when parallel agents wrote to it. Local mode now writes one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, in dependency order, matching the layout the local tracker template already described. The `NN` prefix identifies each local ticket. Start `/implement-spec .scratch/<feature-slug>/plan.md` with the ticket location. The orchestrator reads those files and their blocking relationships.

**It kept truncating when it tried to read my spec.**
The agent looks for the original plan, full spec and relevant comments. If a required section remains unreadable, the proposal identifies the gap and publication waits for that part. A shorter recap can hide whole requirements.

**The acceptance criteria graded nothing: some passed before any work was done.**
Ask which check would fail if that promise were broken. A title or dependency cannot answer that. An existing behavior can be a valid regression check when the agent identifies its evidence and explains what must still hold after the change.

**The tickets are published. How do I actually run them?**

Type `/implement-spec <plan reference>`. It reads the prepared graph, dispatches independent ready tickets to isolated worktrees, and advances dependents as blockers integrate. Keep the coordinator running rather than clearing it between tickets. Verification, test audit, and review run on the integrated result before accepted work closes through the configured tracker.

## It's working if

- Every ticket has an answer to "what can I demo when this is done?", and the answer is behaviour, not a layer.
- You can find the ticket number and observable check for each requirement, including clauses grouped together in the source.
- The proposal includes blockers, explicit deferrals and any gaps before publication. The final references point to saved criteria.
- The ticket at the top has no blockers and can be started immediately.
- The proposal asks at most one routine question about publishing at the proposed size. The saved tickets include direct blockers, the plan reference and test boundaries.
- Each ticket reads like something a fresh session could finish without you in the room.
- A preferred order creates no extra blockers. Supporting refactors stay with the first slice that needs them unless they deliver a real prerequisite.

## Where it fits

`to-tickets` is a step in the main build chain:

```txt
grill-with-docs → to-plan → to-tickets → implement-spec → code-review → retro
```

[to-plan](./to-plan.md) provides the decisions, code context and evidence for a fresh session. [implement-spec](./implement-spec.md) runs the approved graph and verifies the integrated result. [ask-matt](./ask-matt.md) routes the whole set.
