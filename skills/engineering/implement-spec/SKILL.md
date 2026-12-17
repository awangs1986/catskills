---
name: implement-spec
description: "Build from a scoped execution plan or existing spec and approved tickets, then verify, audit and review the integrated result."
disable-model-invocation: true
---

Use the current execution plan and approved tickets directly. Accept a plan path, an inline plan or a reference from a ticket. A current explicit spec also works. A plan needs no conversion, spec file, parent issue or separate user stories. A single ticket is valid.

If the plan is missing, look for its reference in the discussion and tickets before pointing the human to `/to-plan`. For a plan without approved tickets, point to `/to-tickets <plan reference>`. Preserve agreed requirements. A tiny, concrete behavior can use `tdd` directly.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

Implement the current change on a single **integration branch** unless the user explicitly limits this run. Apply the steps below to the requested scope and respect its blockers. Resolve accepted work using the tracker's conventions.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Give workers the current plan reference, relevant IDs, tickets, research notes and previous commits. If an inline or uncommitted plan is unavailable in a worktree, pass the relevant original sections and shared constraints directly.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the current plan and associated tickets before dispatch. Check the change, expiry and base against the actual code. Treat completed or superseded plans as history. Surface conflicts with older tests and preserve continuing guarantees. Compare each in-scope commitment, including forbidden effects on each affected path, technical contracts and failure cases, with an actual ticket acceptance criterion or evidence it is already satisfied. Match by meaning even without IDs. Check each product independently and the agreed integration.

   If coverage is incomplete, name the missing outcomes and propose the smallest ticket corrections. Direct the human to `/to-tickets` for approval and publication before dispatch. Leave existing tickets and completed work intact. Honor an explicitly requested subset and report the remaining scope separately.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5. Reference the plan and included tickets. Add closing references at acceptance in step 8.

4. Use **implementer subagents** to implement each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - starts from the current integration branch tip, preserving existing work and the project's approval rules for destructive git operations;
   - claims its ticket using the tracker's in-progress convention;
   - may adapt the proposed implementation to the code or probe results. Record the change and reason on the affected ticket. Get agreement before changing behavior, scope, promised compatibility or an explicit constraint. Carry forward existing approvals and respect project gates.
   - invokes the "tdd" skill to build the ticket at agreed seams, runs typechecking and single-file tests regularly, and reads `docs/agents/feedback-loops.md` when present for commands and timings;
   - merges the integration branch tip into its own branch before reporting done, with the commit and checks it actually ran. Formal ticket closure waits for final acceptance.

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**. Record the integration commit against the ticket. Only successfully integrated work unlocks its dependents; use that recorded progress to resume an interrupted run.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are integrated, run the quality loop on the integration branch:
   - Run the final typecheck and full test suite using the project's configured commands.
   - Invoke the "verify" skill against the plan's commitments and forbidden effects, any supplied stories, every ticket's acceptance criteria and associated `test-cases.md`. Carry IDs into the evidence. Send each FAIL back through an implementer invoking "tdd" with a new red test. Keep unresolved FAILs open and report UNVERIFIABLE and by-hand cases to the user.
   - Invoke the "test-audit" skill with the same requirements and tickets. Send its **Next red tests** (mutation survivors, uncovered criteria, or empty claims) through the same repair loop. Keep its **Claims** list visible and unchanged for the user. A disputed business rule needs requirements clarification before repair.
   - Invoke the "code-review" skill on the integrated result with the original base, active plan and tickets. Its own instructions govern conditional security review. Check each finding against its cited source, fix confirmed findings in an implementer subagent, and merge the fixes. Record evidence when rejecting an unsupported finding. Judgement-call smells are advisory.
   - After a fix, rerun the affected checks and review the latest integration tip. Proceed only when no known FAIL, audit repair, or review finding remains unresolved. Preserve explicit approval requirements and report any acceptance decision the user still needs to make.

8. Reconcile evidence by deliverable. Attach the integration commit and **Checks run** record to tickets. Close accepted work per the tracker, or mark the draft PR ready with its closing references. Close a parent only if one exists and its full scope is accepted, including any work outside a requested subset. Keep unmet criteria unticked and identify user-approved exclusions. Report the integration branch. Publication and merge follow existing task authorization. The plan becomes historical on delivery or supersession. A draft PR alone does not establish delivery.

9. Clean up the worktrees created for this run once their work is safely integrated, preserving any uncommitted work and the project's cleanup approval requirements.

End with a **Checks run** block for the final integration tip, listing actual commands, results, and evidence. Do not report planned checks as completed:

```
## Checks run
- requirements: <deliverable, accepted IDs, outstanding IDs or none>
- tickets: <integrated / total>; tracker close-out: <resolved / PR references / pending>
- typecheck: <command> → <result>
- tests: <command> → <n passed, n files>; single-file runs: <n>
- verify: <n criteria> → <pass / fail / unverifiable>, evidence at <path>; test cases: <n walked, n passed, n by hand>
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
