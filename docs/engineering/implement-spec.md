## What it does

Start `implement-spec` once to work through all approved [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) for one change. It finds the current execution plan or an existing [spec](https://www.aihero.dev/ai-coding-dictionary/spec). An orchestrating [agent](https://www.aihero.dev/ai-coding-dictionary/agent) runs ready tickets in isolated git worktrees, integrates their commits on one branch, and validates the complete result before tracker close-out.

The tickets are a **task graph**. Blocking relationships decide the ready **frontier**, so independent work runs in parallel and newly integrated blockers unlock more work. A graph with one ticket is valid too; you keep one implementation entry as the feature grows.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/implement-spec`; the agent won't reach for it on its own.

| Your situation | Next step |
| --- | --- |
| A quick local ticket contains the agreed inline plan | `/implement-spec` with that ticket’s actual Markdown path |
| One active change has approved tickets | `/implement-spec` |
| Several changes are in flight | `/implement-spec .scratch/search/plan.md` to select the search change |
| Tickets point to a plan in a custom location | Give the ticket references. The agent follows their source links |
| An older project uses a current spec | `/implement-spec .scratch/search/spec.md` or give the tracker reference |
| Agreed planning is still only in the conversation | [to-plan](./to-plan.md), then [to-tickets](./to-tickets.md) as needed |
| A tiny, concrete behavior with no planning questions | [tdd](./tdd.md) directly |
| Work was interrupted | Resume from the active plan, ticket statuses, and recorded integration commits; preserve completed work |

## Prerequisites

- The plan (file, inline text or ticket reference) or a current spec, with approved tickets and real blocking relationships. No separate spec or parent issue is required for a plan.
- [setup-cat-skills](./setup-cat-skills.md) has configured the tracker. For local work, `/setup-cat-skills quick` and a Git repository with a base commit suffice for setup.
- A [harness](https://www.aihero.dev/ai-coding-dictionary/harness) that supports Git worktrees. Local tickets can run serially when [subagents](https://www.aihero.dev/ai-coding-dictionary/subagent) are unavailable.
- Project check commands. [setup-feedback-loops](./setup-feedback-loops.md) can wire missing checks; an existing feedback-loop record supplies commands and timings.

## One integration branch, one quality loop

Before dispatch, the agent compares tickets with the active plan revision in both directions. Every promised outcome and forbidden effect needs evidence on each affected path. Extra restrictions, stale decisions and missing products go back to [to-tickets](./to-tickets.md) for targeted corrections. On a partial plan only independent approved work runs. The agent checks the revision again at acceptance. A parent or PR covering outstanding work stays open or in draft.

Workers use the reviewed boundaries recorded in each approved ticket. User confirmations and agent selections remain distinct. Routine technical decisions stay with the worker. Any explicit approval required by the project still applies.

Workers claim tickets, build with [tdd](./tdd.md), run fast checks, and refresh from the integration tip before handing work back. For a change to an operation with a binding architecture decision, the coordinator checks the actual path on that base before merging. A focused check or code trace shows who controls the result. A bypass gets repaired before later tickets can inherit it.

Successfully integrated work advances the graph. Tracker closure waits for final acceptance, so PR-backed tickets do not deadlock the frontier just because they remain open until merge.

After integration, the coordinator runs typecheck and the full suite, then [verify](./verify.md) against the plan, ticket criteria and any `test-cases.md`, followed by [test-audit](./test-audit.md) and [code-review](./code-review.md) with conditional security review. FAILs, mutation survivors, uncovered criteria and confirmed findings return to red-test repairs. Affected checks and review repeat on the latest integration tip before close-out.

Read the audit's **Claims** list. If a business rule is wrong, clarify the requirement before repairing the implementation. Unverifiable and by-hand cases stay visible. The final **Checks run** record lists actual commands, results, evidence, the integration commit, tracker state, and worktree cleanup.

**Story acceptance.** With [story-verify](./story-verify.md), the final report distinguishes the integrated count, technical checks and the confirmed experience. If the plan lost a promise, correct it before changing tickets. If no story was used, existing technical acceptance still applies.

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

The agent follows ticket references, the repository plan index when available and project conventions. For example, `.scratch/search/issues/` leads it to `.scratch/search/plan.md`, even when Git ignores that directory. It checks the actual plan, release and ticket criteria. Related plans keep their own execution scope. A current spec can supply the agreement if the plan is absent. With multiple plausible changes, it shows the candidates and asks which to use before dispatch.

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

- You see the selected source, ticket scope and blockers before the first worker starts.
- You can follow each product's requirements from ticket checks to evidence or a named outstanding item. Closing references cover only accepted work.
- Independent ready tickets use separate worktrees and run concurrently when workers are available.
- Newly integrated blockers unlock dependent tickets without restarting the coordinator.
- For a governed operation, you can find the checked revision, decision and path evidence on the ticket before the progress count advances.
- Each progress update names the ticket that landed. Skips leave the total intact and blocking failures explain what needs to change before resuming.
- The integrated result has verification evidence, readable Claims, and a review of its latest commits.
- No known FAIL, audit repair, or review finding is hidden by a green test summary.
- The checks ledger, integration commit, and tracker close-out agree, with preserved work reported honestly.

## Where it fits

The recommended implementation step of the main chain:

```text
grill-with-docs → to-plan → to-tickets → implement-spec → retro
```

[to-tickets](./to-tickets.md) prepares the graph; [verify](./verify.md), [test-audit](./test-audit.md), and [code-review](./code-review.md) validate the result. [vibe](./vibe.md) recommends the next step for solo work, and [ask-matt](./ask-matt.md) maps the whole collection.
