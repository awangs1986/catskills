## What it does

`ask-matt` is the router over the skills in this repo. You describe the situation you are in (an idea you cannot start, a pile of incoming bug reports, a [session](https://www.aihero.dev/ai-coding-dictionary/session) that has run long), and it names the skill or the sequence of skills that fits, plus where the human decisions in that sequence sit.

It recommends and stops. It does not grill, write a [spec](https://www.aihero.dev/ai-coding-dictionary/spec), open a file or fire the skill it just named; what you get back is the next thing to type, and you type it. It is also a hand-written map of the skills in this repo rather than a scan of what you have installed, so it will not route you over your own skills or another author's.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/ask-matt`; the agent won't reach for it on its own.

| Your situation | What the router gives back |
| --- | --- |
| An idea, and no idea where to start | The head of the main flow, and whether the build is small enough to go straight to a test |
| Bugs and requests arriving from other people | The [triage](./triage.md) on-ramp, and why [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) you generated yourself don't belong on it |
| Two skills that look interchangeable | The line between them, and it is usually one concrete test rather than a matter of taste. [grill-me](../productivity/grill-me.md) or [grill-with-docs](./grill-with-docs.md) turns on whether you are in a working directory; [grill-with-docs](./grill-with-docs.md) or [wayfinder](./wayfinder.md) turns on whether the effort fits one session |
| A long session and a decision about the [context](https://www.aihero.dev/ai-coding-dictionary/context) | The ordered tree over the five options at a phase boundary |
| A skill you have already picked | Nothing useful. Invoke that skill directly. |

## Prerequisites

The router names skills; it does not install them. Everything it points at has to be installed for the recommendation to be actionable, and it only knows the promoted skills in this repo.

Planning and ticket previews work before setup. For small local tasks, `/setup-cat-skills quick` sets up Markdown tickets for execution in Git worktrees. Configure a tracker through [setup-cat-skills](./setup-cat-skills.md) before triage, publication or execution. PR writing and session retrospectives can run independently.

## Flows, not skills

The skill's leading word is **flow**, a path *through* the skills rather than a single skill. When you name your situation, the router places you at a step on a flow. That is a different answer from "here is the skill that matches your keywords". There are five kinds of route, and the skill itself describes them in full:

- **The main flow** takes an idea through discussion, [to-plan](./to-plan.md), [to-tickets](./to-tickets.md), [implement-spec](./implement-spec.md), review and [retro](./retro.md). The current plan governs product design, the technical route, ticket criteria and acceptance. A prototype can settle a question that needs running code. Even a single approved ticket can go through the build step.
- **On-ramps**, for a situation that generates work and then merges onto the main flow: incoming bug reports, something broken, or an effort too foggy and too large to hold in one session.
- **Codebase health**, upkeep rather than feature work. [improve-codebase-architecture](./improve-codebase-architecture.md) surveys the code for deepening opportunities, and each one it finds re-enters the main flow as an idea.
- **Standalones**, which sit off every flow and which you use on their own: the prototype, the questionnaire, the research run.
- **A vocabulary layer underneath**, the two references the other skills pull in when the words rather than the process are the problem.

| Prepared work or session | Route boundary |
| --- | --- |
| A later decision changes one part of the design | [to-plan](./to-plan.md) follows the repository index to the relevant plan and records the new decision in its revision history. Check affected modules and earlier evidence before revising tickets |
| The current plan has partial readiness | Use its coverage audit to find independent outcomes for [to-tickets](./to-tickets.md). Keep blocked work visible until the missing decision is settled |
| A new entry point may bypass an existing rule | [to-plan](./to-plan.md) identifies who owns the decision. [implement-spec](./implement-spec.md) checks the path before integration. [code-review](./code-review.md) checks the combined change against the earlier decision |
| The plan omits a deliverable or conflicts with the confirmed story | [to-plan](./to-plan.md) with the original decisions. Restore the affected IDs and reconcile their design, checks and ticket guidance |
| The project needs a separate specification | [to-spec](./to-spec.md) |
| A commitment has no ticket acceptance check | [to-tickets](./to-tickets.md) with the plan and existing tickets to review the gap |
| You want to execute a local feature list | [to-plan](./to-plan.md) can prepare the list with [to-list](./to-list.md). Give [implement-spec](./implement-spec.md) the current list path without setting up a tracker |
| A plan is ready to split | [to-tickets](./to-tickets.md) reviews the design, blockers and test boundaries. You decide whether to publish at the proposed size |
| Reassess old code or suspected redundant safeguards | [fresh-code](./fresh-code.md) ranks evidence of defects or avoidable costs without editing the product |
| Check product drift, including new barriers to normal use | [story-verify](./story-verify.md) compares existing observations with the confirmed story without changing state |
| Run all approved tickets for one change | [implement-spec](./implement-spec.md) finds the active plan or spec and reports progress per integration. Isolated stalls stay open while independent work continues. A blocked dependency pauses the run |
| A change needs a PR body | [pr](./pr.md) writes the visual summary, evidence, and merge impact; publication and merge follow existing task authorization |
| The current or a supplied session deserves reflection | [retro](./retro.md) ranks environment-improvement candidates for you to choose. Repair a live failure through the bug flow first unless you choose another order |

## The phase boundary

The skill's other key idea is the **phase boundary**. A phase is a chunk of work inside a session (the [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling), the implementation, the QA), and the boundary between two of them is the only place the question "what do I do with this context?" belongs. Mid-phase there is nothing to decide: continue, or split what is left into [subagents](https://www.aihero.dev/ai-coding-dictionary/subagent).

| Option | Take it when |
| --- | --- |
| **Continue** | The next phase wants this one verbatim, or you have [smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone) left. It is the only move that keeps the session as a [primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source), so rule it out first |
| **`/clear`** | Everything behind you is disposable. The cheapest option, and you cannot undo it if you were wrong |
| **[handoff](../productivity/handoff.md)** | Something has to travel: a new [harness](https://www.aihero.dev/ai-coding-dictionary/harness), a new directory, a colleague, a side task forked mid-phase |
| **Subagent** | The task is scoped tightly enough to run with you [away from the keyboard](https://www.aihero.dev/ai-coding-dictionary/afk) |
| **`/compact`** | None of the above. It is the default, and the tree often ends here |

People often get two of these wrong, which is why the router gives the order and not only the list. `/handoff` looks like the general way to move between context windows, but it is not. All it gives you is portability. `/compact` is the last option in the tree, not the first, because each of the four options above it is cheaper or more precise.

## Common questions

**Isn't there just a list of the skills in the right order?**

People keep asking for one in the README. This skill is that list. A static table would say `wayfinder → to-plan → to-tickets → implement-spec → code-review → retro` and be wrong for most situations. The important parts are the branches: is there a codebase, does the build span sessions, can talking settle this question. The cost is that the router is maintained by hand, so it lags behind the repo. `/grilling` shipped long before the router named it.

**It told me half the skills aren't installed.**

This is a known bug, and it is not fixed. Most of the skills the router routes you through set `disable-model-invocation: true`, which means the harness leaves them out of the skill list it injects into the agent's context. The agent reads that list as exhaustive and reports them missing. In one reported session, it declared the whole spec-and-tickets flow absent and rerouted to bare `/grilling` and `/tdd`. Sixteen of the plugin's twenty-seven skills carry the flag, so this is the common case rather than an edge. They are installed. Type the slash command anyway, or check `.claude-plugin/plugin.json`, which is the authority on what is present.

**It described a skill's behaviour, and the skill doesn't do that.**

This is also a real bug, and also not fixed. The router answers from its own one-line summary of each skill rather than from the skill. One detailed report tracked three instances in a single session, including a recommendation to skip [to-spec](./to-spec.md) based only on the summary "turn the thread into a spec". The router never opened `to-spec/SKILL.md`. In every case it verified only after the user pushed back, and never on its own initiative. Skipping `to-spec` there cost a real seam check, and the tickets that came out undercounted the work. When the router states something about another skill that you will act on, ask it to open that `SKILL.md` first. The same applies to questions the map does not cover at all, such as whether to use [plan mode](https://www.aihero.dev/ai-coding-dictionary/agent-mode): that answer is the [model](https://www.aihero.dev/ai-coding-dictionary/model)'s inference, not something written down here.

**Why is it prose instead of a numbered checklist?**

It is a fair complaint. An open issue argues that most of the routing is deterministic and that the narrative makes it hard to scan. Nothing stops you asking for the compressed form: "just give me the sequence" gets you the sequence. The prose carries the conditional part: the branches, where a human decision is expected, and where to clear or compact between steps. A flat checklist drops exactly that.

**Can it route over my own skills, or another author's?**

No. Three separate proposals have asked for a router that reads your local `skills/` directory and recommends from whatever is installed. `ask-matt` is not that. It is a map of one set, maintained by hand, and it knows nothing about skills you wrote or installed from elsewhere.

**It told me to edit a SKILL.md.**

That advice is often correct, but the edit rarely lasts. Someone asked it how to make [implement-spec](./implement-spec.md) close tickets, was told to add a line to the skill, and saw the problem at once. `npx skills update` overwrites the file, and the plugin install is read-only. Put standing behaviour in your own `CLAUDE.md` or `AGENTS.md`, or say it in the invocation. Changes you make in the prompt survive updates. People point the flow at Linear instead of GitHub this way, or ask it which open tickets could run in parallel.

**It named a skill I don't have, or missed one I do.**

Check the changelog for a rename before assuming it is gone. `writing-great-skills` became [writing-for-agents](../productivity/writing-for-agents.md) with no alias, `to-prd` became [to-spec](./to-spec.md), and `pathfinder` became [wayfinder](./wayfinder.md). Four skills were retired outright into the skills that absorbed them: `ubiquitous-language`, `design-an-interface`, `qa` and `request-refactor-plan`. If it misses a skill you have, that is the router's own lag, described above.

## It's working if

- It ends by naming what to type and stops there, instead of starting the work itself.
- The route it gives back mentions where to clear or compact context and where you are expected to review, not just a list of skill names.
- Where two skills are close, it says which one and why the other is wrong for you.
- Any claim it makes about another skill's behaviour shows up in the trace as it reading that skill's `SKILL.md`.
- You recognise your own situation in what it hands back, rather than the nearest generic scenario.

## Fork integration

For solo work, [vibe](./vibe.md) keeps a curated route map. [tell-a-story](./tell-a-story.md) records the user's intended experience, [match-story](./match-story.md) checks readiness and offers an optional technical discussion grounded in the story, [cattytest](./cattytest.md) designs proof cases, and [verify](./verify.md) / [test-audit](./test-audit.md) inspect outcomes and tests. [fresh-agent](./fresh-agent.md) and [fresh-spec](./fresh-spec.md) maintain instructions and specs. In a live session, [refocus](./refocus.md) uses the project index when available to recover the goal, check progress and locate drift. Use [handoff](../productivity/handoff.md) to pass on decisions and source references. [takeover](../productivity/takeover.md) can recover them from a conversation alone. [askcat](../productivity/askcat.md) helps you explore the skills.

## Where it fits

`ask-matt` is a **standalone router** that sits over the whole set. It is never a step in a chain. It points into every chain, and the other docs pages link back to it so none of them has to redraw the graph. From here you most often land on [grill-with-docs](./grill-with-docs.md), the head of the main flow, or [triage](./triage.md), the on-ramp for work that arrived rather than work you started.

It is a [secondary source](https://www.aihero.dev/ai-coding-dictionary/secondary-source) over the skills it describes. Where the router and a `SKILL.md` disagree, the `SKILL.md` is right.
