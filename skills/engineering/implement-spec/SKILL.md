---
name: implement-spec
description: "Run approved tickets from a plan or spec, check architecture before integration, report progress, handle stalls and verify the complete result."
disable-model-invocation: true
---

Run all approved tickets for one change unless the user limits the scope. A single ticket is valid. One invocation covers the entire graph, including work that becomes ready later.

## Find the source and tickets

Read the configured tracker instructions (usually `docs/agents/issue-tracker.md`). Resolve the source before changing files, branches or ticket status. For local execution the tracker file suffices. A separate domain map, label file or feedback-loop setup is optional. Use existing project check commands and report any missing evidence.

1. Accept a local ticket path directly and follow its source reference. Honor an explicit plan or spec, including an inline document, file path or tracker reference. If a named source cannot be read, report that gap. Never silently switch to another change.
2. With no source argument, follow the current discussion and ticket references. Consult the plan index linked from project instructions when available. Verify the linked original against the tickets. Index relationships grant no authority to execute other plans. Check the project's plan convention, `docs/plans/`, root `plan.md` and hidden `.scratch/*/plan.md` files beside local `issues/` directories, even if Git ignores them.
3. Match the change, release, branch and approved ticket IDs or acceptance criteria. Prefer the matching active execution plan from `/to-plan`. If there is no matching plan, a current `spec.md` or tracker spec for the same work also works. A plan needs no conversion, parent issue, separate spec or user stories. Ignore delivered or superseded sources. Keep unresolved draft items out of dispatch.
4. For a quick local tracker (`<!-- cat-skills:quick-local -->`), a single approved ticket's `## Inline plan` is a valid source if no separate plan or spec governs. Check the original agreement, scope, binding IDs, approach, acceptance and approval record. A status alone cannot authorize work. Never substitute this for an unreadable named source or apply it to a larger graph.
5. Use a single clear match immediately. If several changes still fit or active sources disagree on the work, show their paths or IDs and ask only which governs. Never choose by timestamp or combine unrelated ticket sets.

Read **all** associated execution tickets, including blocked and already integrated work. Use sibling `issues/` files for the local tracker or the configured tracker's links and references. Pass the reviewed blockers and test boundaries to workers. Preserve the distinction between user-confirmed and agent-selected boundaries. Resolve routine technical choices against the plan and code without asking for another review. Honor explicit approval requirements. Before dispatch, name the chosen source, ticket scope and initial blockers briefly.

If a prerequisite is missing, name just the missing step. Use `/to-plan` for an absent source, `/setup-cat-skills quick` for a small local tracker, `/setup-cat-skills` for a shared tracker, or `/to-tickets <source>` to prepare or approve tickets. Never treat discovery as permission to publish tickets or implement an unapproved draft.

## Execute the graph

Implement the current change on a single **integration branch**. Apply the steps below to the requested scope and respect its blockers. Resolve accepted work using the tracker's conventions.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Give workers the current plan reference, relevant IDs, tickets, research notes and previous commits. Include applicable project decisions, exceptions and diagram references, even for an inline plan or older spec. If an uncommitted source is unavailable in a worktree, pass the relevant original sections and shared constraints directly.

Use background implementer subagents for independent tickets when available and authorized.

### Local Markdown and Git worktrees

For local tickets, the coordinator owns the tracker in the original checkout. Check Git, a usable base commit, existing worktrees and outstanding edits before claiming work. Respect the project's branch and worktree locations. Use a dedicated local integration branch and one isolated branch and worktree per active ticket. Create each with `git worktree add -b <ticket-branch> <unused-path> <integration-tip>` or the host equivalent. Verify the path and base. Never force a checkout or overwrite existing work. With one ticket or no permitted parallel workers, perform the same steps serially in a worktree.

Keep coordination files in the original checkout. The coordinator records the claim as `in-progress` with branch and worktree, supplies the source and ticket to the worker even when ignored or uncommitted, and records the integrated commit under `## Comments`. On resume verify the commit on the integration branch and inspect existing claims before creating anything new. Integration unlocks dependents. Keep formal `done` and `Checks run` for acceptance. No remote issue, push, PR or merge into the default branch unless separately requested and authorized.

## Report every integration

Fix the total at the number of distinct approved tickets in the requested scope, including blocked and previously integrated tickets. Change it only when the user changes scope. On resume, reconstruct the integrated set from recorded commits present on the integration branch.

Immediately after each ticket first lands, the coordinator sends a separate progress message in the user's language, e.g. `Integrated 3/8 · #47 Export CSV`. Count distinct integrated tickets in merge order. Never batch updates, count a worker handoff, repeat a count for a repair, or remove skipped tickets from the total. Integration unlocks dependents. Final acceptance is separate.

## When a ticket stalls

Track attempts per ticket and unresolved obstacle across workers, merges and repairs. Unless the project or user specifies a limit, stop retrying after **three consecutive failed attempts without measurable progress**, including the first. Record the approach and result each time. Use new evidence to choose a different fix. Expected red tests and waiting for a slow check do not count. Never repeat an unsafe operation or bypass an approval to reach the limit.

At the limit, preserve the worktree and record the failure evidence, attempts and next concrete action on the open ticket. Include `integrated/total` even at zero in every skip or pause message.

Use the plan, code and ticket graph to identify unfinished work that directly or indirectly requires the missing result. Cite the required output or declared blocker. Never infer a dependency from ticket numbers, handoff order or merge order. A prerequisite this ticket already received does not make it a blocker.

- **No unfinished ticket needs it and the failure is safely isolated.** Report the skip with ID, reason and unchanged progress. Exclude it from automatic retries for this run, keep it open and continue independent work. A skipped ticket unlocks nothing.
- **Any unfinished ticket needs it, or independence is uncertain.** Pause the whole run immediately, even if unrelated work is ready. Stop dispatch and merges, have active workers pause safely and preserve their work. Report progress, the stalled ID, affected IDs and dependency chain, attempts, failure evidence and the next unblock action. Resume from the records once the cause changes.

For a stalled repair of integrated work, retain its integration count and flag acceptance as pending. A shared failure that cannot be isolated pauses the run. If any ticket remains skipped or blocked, finish with a **partial** report. Run feasible checks on integrated work after independent work drains, mark outstanding checks and reasons, and leave final acceptance, PR readiness and closure pending.

## Check the affected paths before integration

For each ticket or repair that adds or changes an operation governed by a binding architecture decision, check the candidate **after syncing the current integration tip and before merging**. Match by operation even if the owner is unchanged. Use a focused check or trace each affected entry point to the effect and back to the decision that controls it. Look for copied rules and paths that call the owner but ignore its result. Record the decision, path, candidate and evidence on the ticket. Recheck affected paths if the tip or candidate changes.

Repair confirmed bypasses before merging. Investigate missing evidence and hold the affected work if conformance remains unknown. Existing drift sets no precedent. Honor exceptions only within their scope. For a genuine conflict follow the project's approval rules and continue independent work subject to the stall rules. An equivalent route that preserves the decision can proceed. Local edits outside a governed operation need no extra review.

## Steps

1. Read the current plan and associated tickets before dispatch. Check the change, expiry and base against the actual code. Treat completed or superseded plans as history. Surface conflicts with older tests and preserve continuing guarantees. Compare each in-scope commitment, including forbidden effects on each affected path, technical contracts and failure cases, with an actual ticket acceptance criterion or evidence it is already satisfied. Match by meaning even without IDs. Check each product independently and the agreed integration.

   When a plan governs, check ticket references against the active revision. Compare in both directions. Tickets cannot override its product design, add unsourced constraints, promote delegated choices to requirements, or turn open and deferred work into prohibitions. Carry the relevant technical design and approval evidence to each worker. Distinguish adjustable approaches from binding decisions. On a partial plan, execute only independent approved work and keep the rest visible and unaccepted.

   If coverage is incomplete or a ticket changes the agreement, name the affected IDs and propose the smallest ticket corrections. Direct the human to `/to-tickets` for approval and publication before dispatch. Leave existing tickets and completed work intact. Honor an explicitly requested subset and report the remaining scope separately.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch or reuse the verified integration branch on resume. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5. Reference the plan and included tickets. Add closing references at acceptance in step 8.

4. Assign each ticket to a worker in its own worktree on its own branch. Use **implementer subagents** where permitted and available. Each worker:
   - starts from the current integration branch tip, preserving existing work and the project's approval rules for destructive git operations;
   - confirms the local coordinator's claim or claims the ticket using the remote tracker's in-progress convention;
   - may adapt the proposed implementation to the code or probe results. Record the change and reason on the affected ticket. Get agreement before changing behavior, scope, promised compatibility or an explicit constraint. Carry forward existing approvals and respect project gates.
   - invokes the "tdd" skill at the ticket's reviewed public boundaries, runs typechecking and single-file tests regularly, and reads `docs/agents/feedback-loops.md` when present for commands and timings;
   - merges the integration branch tip into its own branch before reporting done, with the commit and checks it actually ran. Formal ticket closure waits for final acceptance.

5. Apply the path check above before integrating the candidate. For authorized architecture updates, keep the agreed diagram and decision pointers current without rewriting the history of the decision. Integrate using a **merger subagent** when available and permitted, otherwise integrate directly. Record the integration commit against the ticket and immediately report its first integration as `integrated/total`. Repairs do not advance the count.

6. Between tickets and after an interruption or compaction, match the latest user direction to the active plan, integration evidence and next dependency. Use the existing index if needed. Answer side questions without changing scope. Honor explicit redirects, pauses and cancellations. Continue authorized work without a new command per ticket. Apply the stall rules throughout execution. If only skipped tickets remain, report partial progress. If other work cannot advance, report the blocked IDs and the missing prerequisite or dependency cycle. Preserve completed work.

7. Once all tickets in the approved execution scope are integrated, including those unlocked during the run, run the quality loop on the integration branch. On a partial plan or requested subset, evaluate the delivered IDs and their shared constraints. Report all remaining IDs separately. Never count blocked or omitted work as verified.
   - Run the final typecheck and full test suite using the project's configured commands.
   - Invoke the "verify" skill against the plan's commitments and forbidden effects, any supplied stories, every ticket's acceptance criteria and associated `test-cases.md`. Carry IDs into the evidence. Send each FAIL back through an implementer invoking "tdd" with a new red test. Keep unresolved FAILs open and report UNVERIFIABLE and by-hand cases to the user.
   - Invoke the "test-audit" skill with the same requirements and tickets. Send its **Next red tests** (mutation survivors, uncovered criteria, or empty claims) through the same repair loop. Keep its **Claims** list visible and unchanged for the user. A disputed business rule needs requirements clarification before repair.
   - Invoke the "code-review" skill on the integrated result with the original base, active plan and tickets. Its own instructions govern conditional security review. Check each finding against its cited source, have a worker fix confirmed findings and apply step 5 to the fixes. Record evidence when rejecting an unsupported finding. Report unrelated historical drift and advisory risks, including judgement-call smells, separately without expanding scope.
   - After a fix, rerun the affected checks and review the latest integration tip. Apply the same stall rules to repeated repairs. Proceed to acceptance only when no known FAIL, audit repair, or review finding remains unresolved. Preserve explicit approval requirements and report any acceptance decision the user still needs to make.

8. Reconcile evidence by deliverable against the current plan revision. For story-led work, keep technical results separate from the confirmed experience. Reuse the story comparison from verification only for the same story revision, scope and integration tip. If missing or stale, invoke the "story-verify" skill when available. Check known conflicts even without it. Flag missing evidence as unverified. Storyless work uses the existing technical checks.

   A missed promise in the plan goes to the user for `/to-plan` before `/to-tickets`. If only tickets lost scope, recommend `/to-tickets`. Repair implementation defects within authorization. Hold affected acceptance, retain independent evidence and report unfinished scope separately.

   If the plan changed during execution, recheck affected tickets and evidence before acceptance. Attach the integration commit and **Checks run** record to tickets. Close only accepted work per the tracker. Mark a draft PR ready or close a parent only when its entire stated scope is accepted, including work outside a requested subset. Keep unmet criteria unticked and identify user-approved exclusions. Report the integration branch. Publication and merge follow existing task authorization. A plan becomes historical on full delivery or supersession. A draft PR alone does not establish delivery.

9. Clean up the worktrees created for this run once their work is safely integrated, preserving any uncommitted work and the project's cleanup approval requirements.

End with a **Checks run** block for the current integration tip, even on a partial run. Mark unrun checks with the reason.

```
## Checks run
- requirements: <deliverable, accepted IDs, outstanding IDs or none>
- tickets: <integrated/total> · <partial / accepted / awaiting acceptance> · tracker close-out: <resolved / PR references / pending>
- skipped or blocked: <IDs, reasons, affected tickets, attempts and next action, or none>
- typecheck: <command> → <result>
- tests: <command> → <n passed, n files>; single-file runs: <n>
- verify: <n criteria> → <pass / fail / unverifiable>, evidence at <path>; test cases: <n walked, n passed, n by hand>
- story: <revision and scope, matched, drift, pending, unverified or no story in use>
- test-audit: <n claims>, <n criteria uncovered>, <n of m mutants survived>
- code-review: Standards <n>, Spec <n>, Security <n or skipped>
- integration: <branch> <sha>; PR: <URL or none>; worktrees: <cleaned / preserved with reason>
```

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
