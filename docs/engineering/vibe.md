## What it does

`vibe` is a dispatcher for one developer working alone. You tell it what you are trying to do (or nothing, and it asks), and it hands back a **route card**: which of four lanes you are on (Build, Fix, Review, Tidy), or which standalone you need, how big the work is when sizing applies, the exact next command to type, the next steps within your request, and what to do with your [context](https://www.aihero.dev/ai-coding-dictionary/context) between them. A standalone result can complete the request without adding more work.

It gives a short, considerate explanation and a route card, then stops. It does not tell the product story, grill, write a plan or [spec](https://www.aihero.dev/ai-coding-dictionary/spec), or start coding; where a lane's first step is a model-invoked skill (`tdd`, `diagnosing-bugs`, `code-review`) it offers to fire that one on a "go", and otherwise you type what the card names.

It is a curated subset, not the full map. The kit is thirty skills chosen for solo work; `wayfinder`, `triage`, `to-questionnaire` and the rest are named as deliberately out, each with the moment to bring it back. The full map stays [ask-matt](ask-matt.md).

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/vibe`; the agent won't reach for it on its own.

| Your situation | What the card gives back |
| --- | --- |
| You can picture using the product but cannot write its requirements | [tell-a-story](./tell-a-story.md), before setup or sizing if needed; save the confirmed user-authored story |
| You want to check a story before planning | [match-story](./match-story.md) checks the whole journey, feasibility and observable proof. It offers one optional discussion of the technical approach and checks it against the story |
| You want a guide to the commands you have | [askcat](../productivity/askcat.md), without a setup detour |
| You want to compare the actual product with the confirmed original | [story-verify](./story-verify.md) uses existing evidence without side effects |
| You need proof cases, running evidence, or an audit of existing tests | [cattytest](./cattytest.md), [verify](./verify.md), or [test-audit](./test-audit.md), selected by what is missing rather than overlapping keywords |
| A library or API fact needs checking | [research](./research.md), which is part of the solo kit |
| An idea with unresolved questions | Discuss it, use `/grill-with-docs` for consequential choices, then `/to-plan` and `/to-tickets`. A tiny clear change can go directly to `tdd` |
| Something broke, flaky, or slow | Fix lane, split on whether you already know the cause: `tdd` straight in, or the gated `diagnosing-bugs` loop |
| A branch you want checked | `/code-review main`, and what to do with each axis of findings |
| You suspect a new feature bypasses a shared rule | Use [to-plan](./to-plan.md) to identify the owner before building. For a committed change, [code-review](./code-review.md) traces who actually controls the result |
| You want to revise one behavior while protecting others | Give [to-plan](./to-plan.md) your change. The agent can follow the index linked from the root instructions to recover the right plan, dependencies and revision history |
| The outcome is clear and needs a technical route | [to-plan](./to-plan.md) records the product and technical design, evidence and ticket guidance in one authoritative plan, even without a tracker |
| You want a standalone JSON checklist of agreed outcomes | [to-list](./to-list.md) creates or updates the list without tracker setup or implementation |
| You want to execute a current list | [implement-spec](./implement-spec.md) takes the list directly and reports integration separately from verification. Skip tracker setup. |
| A plan is ready for ticket drafting | Give [to-tickets](./to-tickets.md) the active plan alone. With partial readiness, only independent ready outcomes advance. The agent checks dependencies and test boundaries. You decide whether to publish at the proposed size |
| An outcome is missing or an assumption became a requirement | Use `/to-plan` if the plan drifted from the story. Use `/to-tickets` if the tickets drifted from the plan |
| You want to execute every approved ticket for one change | [implement-spec](./implement-spec.md) can find the plan or current spec. Supply a path if several changes fit. You start it once |
| You need the PR body for a change | [pr](./pr.md), a standalone writing step before setup, with the router's existing offer/confirmation gate |
| You want to learn from the current or a recorded session | [retro](./retro.md), a standalone retrospective before setup; you start it and choose which proposed changes to make |
| The codebase feels harder to change than it should | `/improve-codebase-architecture`, and how the idea it produces goes back onto Build |
| A ticket stalls during an active build | Keep the worktrees and progress records. The coordinator skips isolated stalls or pauses to report affected tickets. Resume from the same plan after unblocking |
| Outside a ticket run, you've asked for the same change three times and it's still wrong | Not a fifth attempt. Discard, clear, write one input / expected / actual example; whether you can write it picks the lane |
| A detour or context loss interrupted your work | [refocus](./refocus.md) checks the active task and progress using the project index when available, then confirms where to resume |
| The session is moving or has already ended | [handoff](../productivity/handoff.md) carries decisions and source references. [takeover](../productivity/takeover.md) checks them on arrival. Both work with just a conversation |
| A grill question only running code can settle | The prototype detour: `/handoff` the question, [prototype](prototype.md) in a fresh session, the decision comes back to the grill |
| A greenfield product with decisions spanning several sessions | [wayfinder](./wayfinder.md), with story alignment first if the destination is still unclear |
| Revisit old code without a known bug or branch diff | [fresh-code](./fresh-code.md) checks existing behavior and separates reproducible errors from suggestions before planning |
| Bloated project instructions or an outdated spec | [fresh-agent](./fresh-agent.md) for pruning and consolidating accumulated instructions, or [fresh-spec](./fresh-spec.md) for evidence-backed spec maintenance; both are standalone tools outside the daily kit |
| A team or outside stakeholders | [ask-matt](./ask-matt.md), the broader map |

## Prerequisites

Publication and implementation assume [setup-cat-skills](setup-cat-skills.md) has configured the tracker. Plans, ticket previews, stories, the Askcat guide, clarifications, PR bodies, retrospectives, and session care are routed before setup checks. Evidence and research skills retain their own prerequisites instead of acquiring a tracker dependency from the router. An explicit command wins over a generic setup suggestion.

For an inherited project with lost navigation, use `/setup-cat-skills rebuild`. FULL configures a tracker and index. For quick local ticket work, the card suggests `/setup-cat-skills quick` when needed. With a local tracker, it goes straight to ticket drafting or execution of approved work. No first-run interview is needed.

For other requests, a repo with no tracker, feedback-loop record, or glossary gets the first-run card. A missing tracker in an otherwise configured repo routes to setup. Local markdown is the solo default; GitHub works the same way with issues in place of files.

## Nothing silently falls off the map

The dispatcher has an explicit coverage table for every promoted skill: in the daily kit, a situational detour, or outside the kit with a named route. The repository check compares that table with the actual skill directories and invocation metadata. A new promoted skill with no guidance fails the check.

User-invoked commands remain yours to type. A missing entry in the model's automatic-skill list is not enough to call one uninstalled; the dispatcher checks accessible files or a manifest. Beta skills remain opt-in rather than being mistaken for shipped commands.

## Lanes and size

The word to think with is **lane**. You are always in exactly one, and each has one decision inside it:

| Lane | The one decision | Why it matters |
| --- | --- | --- |
| **Build** | Align the product first if needed, then size: S, M or L | Size decides how much ceremony you pay. S is a concrete behavior; M and L prepare a scoped plan and ticket graph, then use `/implement-spec` |
| **Fix** | Do you know the cause? | Yes goes straight to a failing test. No goes to a loop that refuses to theorise until one command goes red on the bug |
| **Review** | None | Two axes, Standards and Spec, never merged into one score |
| **Tidy** | Which candidate | The survey produces an idea; the idea goes back onto Build |

The sizing question is asked in order and the first yes wins: can you write it as one sentence with no open questions (S); does it fit one sitting but you have questions first (M); neither (L). Most solo work is S or M, and the card recommends against L until you have caught yourself re-explaining a decision in a second session.

An explicit implementation command or request to execute a prepared plan already chooses the execution step. The card preserves the source reference and skips sizing. `implement-spec` is the default planned-build route, including a one-ticket graph. Workers run in isolated contexts while the coordinator stays active. Governed operations get a focused check before integration. Verification, test audit, review and the checks ledger precede tracker close-out.

PR writing produces the body, with evidence and merge impact; publishing or merging follows the task's existing authorization. A retrospective proposes improvements to the agent's environment from the session record. A recurring live failure still goes to Fix, with a retrospective afterward if you also want prevention, unless you choose another order.

## Common questions

**How is this different from `ask-matt`?**

`ask-matt` is the map of everything, written as prose so it can carry the branches. `vibe` is a fixed subset with the branches pre-decided for one person working alone, and it hands back a fill-in-the-blanks card rather than a paragraph. If your situation involves other people (incoming bug reports, a stakeholder, a colleague picking up the work) you have left the subset, and it says so.

**Can I skip it and just type the skills?**

Yes, and after a week you will. The card exists for the first few sessions, and for the moments where you have a bug and can't tell whether it is a `tdd` bug or a `diagnosing-bugs` bug. The cheatsheet at the bottom of the skill's `WORKFLOW.md` is the same information as a table, and [the poster](./vibe-workflow-poster.png) is the same information as one picture.

**It offered to start `tdd` for me. Is that safe?**

It only fires model-invoked skills, and only after you say go. Every user-invoked step (`tell-a-story`, `match-story`, `grill-with-docs`, `to-plan`, `to-spec`, `to-tickets`, `implement-spec`, `improve-codebase-architecture`, `refocus`, `handoff`, `takeover`) stays yours to type; no skill in this repo can fire those for you.

## It's working if

- A warm, brief explanation leads to one next command, then the router stops instead of starting the work.
- When the product picture is missing, the next step is a story rather than a premature size or a setup questionnaire.
- You can see why a particular change needs a plan or can go straight to a test.
- A fresh agent with just `plan.md` can draft accurate tickets. A temporary decision from an earlier release stays historical.
- A hard bug's fix commit names the hypothesis that turned out right, because the Fix lane went through the loop rather than around it.
- A prepared plan and approved tickets reach `/implement-spec` without repeating the planning interview.
- A PR-body or retrospective request avoids forced setup, and a live repair request remains in Fix.

## Where it fits

A **run-first dispatcher**: the thing you type when you don't yet know which chain step you're at. It offers [tell-a-story](./tell-a-story.md) when the product experience needs aligning, then hands off to the main chain ([match-story](match-story.md) → [to-plan](to-plan.md) → [to-tickets](to-tickets.md) → [implement-spec](implement-spec.md) → [code-review](code-review.md)) at whichever step the size calls for, to [diagnosing-bugs](diagnosing-bugs.md) for a hard bug, and to [improve-codebase-architecture](improve-codebase-architecture.md) for upkeep. [ask-matt](ask-matt.md) remains the router over the whole set, because it covers the situations this one deliberately leaves out.
