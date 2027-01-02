## What it does

Start `/implement-spec` once to work through a [feature list](./to-list.md) or approved [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket). The coordinator checks the agreement, runs ready work in isolated Git worktrees and verifies what actually landed on a single integration branch.

Each change uses **one execution record**. Independent work can run together. As each required output lands, the work that depends on it becomes available. Integration and verification are counted separately.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/implement-spec`; the agent won't reach for it on its own.

| Your situation | Next step |
| --- | --- |
| You have a feature list | `/implement-spec .scratch/search/feature_list.json` with your actual path |
| The current list contains a small task's complete agreement | Pass that list directly. No tracker, separate plan or setup interview is needed. |
| A quick local ticket contains the agreed inline plan | `/implement-spec` with that ticket’s actual Markdown path |
| One active change has approved tickets | `/implement-spec` |
| Several changes are in flight | `/implement-spec .scratch/search/plan.md` to select the search change |
| Tickets point to a plan in a custom location | Give the ticket references. The agent follows their source links |
| An older project uses a current spec | `/implement-spec .scratch/search/spec.md` or give the tracker reference |
| Agreed planning is still only in the conversation | [to-plan](./to-plan.md), then [to-tickets](./to-tickets.md) as needed |
| A tiny, concrete behavior with no planning questions | [tdd](./tdd.md) directly |
| Work was interrupted | Resume from the current source and record. The agent verifies existing commits and outstanding checks first. |

## Prerequisites

- A readable current agreement and an authorized scope. Generating the list alone never starts a build.
- For tickets, use the tracker configured by [setup-cat-skills](./setup-cat-skills.md) and the plan or current spec the approved tickets point to. Local quick setup also supports a single approved inline plan.
- For development, a Git base commit and a [harness](https://www.aihero.dev/ai-coding-dictionary/harness) that supports worktrees. Work can run serially when [subagents](https://www.aihero.dev/ai-coding-dictionary/subagent) are unavailable.
- Project check commands. [setup-feedback-loops](./setup-feedback-loops.md) can wire missing checks; an existing feedback-loop record supplies commands and timings.

## Reading a feature list

The coordinator reads the source relative to the list and checks its revision, coverage and real prerequisites before changing anything. If the plan moved on, reconcile with [to-list](./to-list.md) first. When a change already has active tickets, keep a single route.

At `Integrated 3/5` and `Verified 2/5`, three changes have landed and two outcomes have current proof. If the session ended between landing and observation, the next agent checks the integrated behavior before writing more code. An uncertain external operation needs a receipt before anyone considers a retry.

Only the coordinator writes the results. A missing observation stays `NOT_RUN`. A demonstrated failure is `FAIL`. A `PASS` links to what was observed and which build was tested. Earlier evidence that no longer applies becomes `STALE`. A repair or regression can change the verified count without changing the integrated count.

## One integration branch, one quality loop

Before dispatch, the agent checks every promise against the selected record and every mandatory check against the agreement. Missing work goes back to the earliest source that lost it. On a partial plan only independent authorized work runs. The agent checks the revision again at acceptance. A parent or PR covering outstanding work stays open or in draft.

Workers use the agreed checks and applicable public interfaces. User confirmations and agent selections remain distinct. Routine technical decisions stay with the worker. Any explicit approval required by the project still applies.

Workers build with [tdd](./tdd.md), run fast checks and refresh from the integration tip before handing work back. For operations governed by an architecture decision, the coordinator checks the actual path on that base before merging. A focused check or code trace shows who controls the result. A bypass gets repaired before later work can inherit it.

Successfully integrated work advances the graph. Tracker closure waits for final acceptance, so PR-backed tickets do not deadlock the frontier just because they remain open until merge.

After integration, the coordinator runs typechecking and the full suite, then [verify](./verify.md) against the agreement, list steps or ticket criteria and any `test-cases.md`, followed by [test-audit](./test-audit.md) and [code-review](./code-review.md) with conditional security review. Failures, mutation survivors, uncovered criteria and confirmed findings return to a failing test and repair. Affected checks and review repeat on the latest integration tip before close-out.

Read the audit's **Claims** list. If a business rule is wrong, clarify the requirement before repairing the implementation. Unverifiable and by-hand cases stay visible. The final **Checks run** record lists actual commands, results, evidence, the integration commit, tracker state, and worktree cleanup.

**Story acceptance.** With [story-verify](./story-verify.md), the final report distinguishes the integrated count, technical checks and the confirmed experience. All list entries can pass while a promise is missing from the plan. Correct the plan first and hold affected acceptance. If no story was used, existing technical acceptance still applies.

After an interruption, the coordinator checks the current scope and integration evidence before continuing. A side question leaves the task intact. Explicit changes, pauses and cancellations take priority.

## Common questions

**Can a reviewer add a new restriction to a ticket?**

Repeated suggestions alone carry no extra authority. Workers and reviewers check what existing safeguards miss and whether legitimate use still works. Real defects still need repair. Changes to agreed behavior still need your approval.

**Can a ticket pass its functional tests and still need a fix before integration?**

Yes. Two paths can produce the same answer today while only one honors the project's decision. The ticket records the applicable rule and evidence that it controls the result. A permitted indirect route can pass. A confirmed bypass needs repair. Missing evidence leaves that ticket pending while the agent investigates. The usual approval and stall rules still apply.

**Does every ticket need a full architecture review?**

No. The check covers changed operations subject to an existing decision. It runs against the current integration tip, including for repairs. The full [code review](./code-review.md) still checks the combined result for interactions that individual tickets could miss.

**Where is my local ticket updated if the worker cannot see it?**

The coordinator keeps the tracker in the original checkout, gives the worker the necessary source and ticket contents and records the resulting integration commit. Integration unlocks dependent work. The ticket stays open until final acceptance. No Git remote is needed.

**What happens if I just type `/implement-spec` in a new session?**

The agent looks for a single matching list or approved ticket set through the current discussion, project index and local conventions, including ignored change directories. Related plans keep their own scope. With multiple plausible changes, it asks which one to use before dispatch.

**Do I have to start each newly available ticket?**

No. If 01 and 02 are independent and 03 needs both, the agent can start 01 and 02 together. Once both are integrated, it starts 03 automatically. A missing prerequisite or dependency cycle is reported with the affected IDs.

**What does `Integrated 3/8 · #47 Export CSV` mean?**

Ticket #47 was the third ticket to land on the integration branch. You get one message per integration, even when workers finish together. The eight tickets are the approved scope you asked to run, including any blocked or skipped ones. Resuming keeps earlier integrations in the count. Repairs never count twice. Even at 8/8, final checks can still be pending.

**Will one stuck ticket hold up the rest?**

By default the agent stops retrying the same obstacle after three consecutive failed attempts without progress, including the first. A slow check or an expected failing test during TDD does not use an attempt. You or the project can set a different limit.

| What still needs the missing work? | What you see |
| --- | --- |
| Nothing else needs an isolated preview fix | The agent explains the skip and continues. If seven of eight tickets land, the result stays partial at 7/8. The preview ticket and its worktree stay available. |
| A download needs the export job, and a report needs that download | The entire run pauses, including unrelated merges. You see the dependency chain, the failed attempts, evidence and the next step to unblock the job. |
| The agent cannot establish whether a shared change is safe to skip | It pauses and names the uncertainty. Work is preserved for resumption. |

**Does the name require a spec file?**

No. Pass the same [execution plan](./to-plan.md) used to draft the tickets. Workers can adjust the proposed route and record why on the ticket. A change to scope, agreed behavior or promised compatibility needs your decision. A completed plan is historical.

**Does this overlap the old implementation command?**

Both build agreed work. This is now the recommended planned-build route, with task-graph scheduling, isolated worker contexts, and integrated quality checks. The older entry is retained for compatibility with explicit existing calls.

**Do I need several tickets before using it?**

No. One demoable ticket is enough for a small planned feature. Independent tickets run in parallel when there are several; a dependency chain runs in order. Keep the planning proportional to the work.

**Must I open a PR or merge it?**

No. A draft PR is used when the tracker closes through PRs or you request one, after the branch has a first integrated commit. Otherwise the result is the integration branch and configured tracker close-out. Publishing and merging follow the task's existing authorization.

**Two workers touch the same file. What prevents collisions?**

Worktrees isolate edits but do not eliminate merge conflicts. Use blocking edges for dependent work and shared exploration notes for names and interfaces. Resolve conflicts against the current commitments and preserve existing work.

**A blocker has merged, but its PR-backed ticket is still open.**

The orchestrator computes progress from recorded integration commits as well as the starting graph. Formal tracker closure follows final acceptance, rather than holding all dependents until the PR merges.

## It's working if

- You see the source, scope and blockers before the first worker starts.
- On a list, an interrupted verification resumes without repeating an integrated change. Each pass has an observation tied to a build.
- You can follow each product's requirements from list or ticket checks to evidence or a named outstanding item. Closing references cover only accepted work.
- Independent ready tickets use separate worktrees and run concurrently when workers are available.
- Newly integrated blockers unlock dependent tickets without restarting the coordinator.
- For a governed operation, you can find the checked revision, decision and path evidence on the ticket before the progress count advances.
- Each progress update names the item that landed. Skips leave the total intact and blocking failures explain what needs to change before resuming.
- The integrated result has verification evidence, readable Claims, and a review of its latest commits.
- No known FAIL, audit repair, or review finding is hidden by a green test summary.
- The checks ledger, integration commit, and tracker close-out agree, with preserved work reported honestly.

## Where it fits

[to-plan](./to-plan.md) can prepare the feature list for a change. [to-tickets](./to-tickets.md) prepares work for issue tracking. Both routes use the same implementation and quality checks. [vibe](./vibe.md) recommends a next step and [ask-matt](./ask-matt.md) maps the collection.
