---
name: implement-spec
description: "Run a feature_list.json or approved tickets for one change. Resume safely, check architecture, integrate and verify against the agreement."
disable-model-invocation: true
---

# Implement Spec

One invocation covers the authorized scope, including newly unblocked work. Use **one execution record** per change, a feature list or approved tickets. Discovery, planning and generating a list confer no authority to build or publish. Honor the user's execution request, explicit limits and existing approvals. A list needs no ticket setup or publication. Respect every project approval gate.

## Select before writing

Honor an explicit list, ticket, plan or spec. If a named input is missing or incompatible, report it without switching sources. Follow the current discussion, relevant project instructions, index links, tracker references and project paths. Look for a matching `feature_list.json` or `issues/` beside the plan or spec and in ignored `.scratch/<change>/` directories. Include standalone lists. Check scope, release, original base and branch. A single verified match suffices. For competing changes or conflicting active records, resolve only the ambiguity before writing. Never combine them, choose by date or maintain both. If there is no execution record, point to `/to-list` for settled local work or the missing ticket step below.

### Feature list

No tracker or setup required. Even for an explicit list, check sibling `issues/` and known tracker references. **If active tickets overlap, stop before work, checks or writes.** Name both records and resolve which one stays active. Naming the list alone never retires tickets. Follow mandatory ticket rules.

Read the complete JSON and its agreement. Resolve `source.path` relative to the list and compare `source.revision` with the governing plan or current spec. For a settled small task without a governing document use `source.agreement` directly. Never let an inline agreement bypass an active plan. A mismatched or missing source blocks execution. Report the stored statuses unchanged. A stale list reference is distinct from a `STALE` observation.

Validate a nonempty `features` array with unique stable IDs, descriptions, nonempty observable `steps`, known statuses and optional `requirements` mappings. Check `depends_on` for missing IDs, cycles and actual prerequisite outputs. Use each item's ID or its mapped requirements to trace every applicable decision and check. If the list is invalid or drifts, name the affected IDs and the smallest correction for `/to-list`. Never repair acceptance targets during execution.

### Approved tickets

Only this route needs the configured tracker (usually `docs/agents/issue-tracker.md`). Read all associated tickets including blocked and integrated work. Follow local ticket paths and sibling issues or tracker links. Use the matching active plan, including supplied inline plans, or a current spec if no plan governs. A single approved quick-local ticket may carry its own complete `## Inline plan` when no other source governs. Check its original agreement, scope, binding IDs, approach, criteria and approval. Status alone grants nothing.

For a missing ticket prerequisite, name only the missing step. Use `/setup-cat-skills quick` for local tracking or `/setup-cat-skills` for shared tracking, `/to-plan` for missing design and `/to-tickets` for preparation, corrections or approval. Leave existing tickets and accepted work intact.

## Reconcile and resume

Compare the source and execution record in both directions before starting. Check each product and promised interaction independently, including prohibited effects, compatibility, required methods and failures on each affected path. Surface conflicts with older tests. Keep suggestions adjustable. Match by meaning even without IDs. Hold dispatch for material gaps. For list corrections suggest `/to-list`. For ticket corrections return to `/to-tickets` for review and approval. For a missed promise in the plan, return to `/to-plan` first.

Only ready work from the active revision advances. Drafts and delivered or superseded plans cannot start new work. Keep blocked, deferred, satisfied and out-of-scope outcomes visible. Respect a requested subset. A missing prerequisite outside authorization stays a blocker. Briefly report the chosen source, revision, scope and initial blockers.

- Inspect Git, the base commit, existing worktrees, edits, claims, progress notes and integration history. Verify recorded commits on the integration branch. Match by change and ID, checking the actual output still exists. Reuse existing work. For integrated but unverified changes, verify first. Never reimplement just because a status is `NOT_RUN`, `FAIL` or `STALE`.
- For an operation already sent with unknown outcome, recover its receipt or inspect authoritative state. Never blindly replay it. Hold the affected operation while uncertain.
- Check prior evidence against the current scope, build, paths and dependencies. Recheck affected core behavior before extending it. A regression reopens the item. A previous `PASS` alone proves neither integration nor current acceptance.

## Execute and integrate

For new development, create a dedicated integration branch from the agreed base or reuse the verified branch on resume. Preserve the coordinator and original checkout. Dispatch ready independent items in parallel when workers are available and authorized, otherwise serially. Use an isolated Git branch and worktree per active item even for one item. Start each from the latest integration commit at an unused path. Keep the project’s branch and worktree conventions. Never force a checkout or overwrite existing edits. Verification alone needs no new implementation branch.

1. Supply workers the relevant original sections even when ignored or uncommitted, IDs, constraints, decisions, diagrams, exceptions, direct blockers, test boundaries and prior results. For local tickets the coordinator records `in-progress`, branch and worktree. For remote tickets follow the tracker's claim rules. For lists track the item and branch in existing progress records or Git. Workers return commits, checks and observations to the coordinator. They never edit the list.
2. Invoke the "tdd" skill at the reviewed public boundaries. Supply the authorized item's checks as the work assignment. Select missing boundaries from the source and code, distinguish agent selections from confirmed ones and preserve mandated boundaries. Run focused tests and typechecks using project commands and `docs/agents/feedback-loops.md` when available. Record adaptations and reasons. Changing agreed behavior, compatibility, scope or constraints requires agreement. Extend safeguards only for an obligation, credible risk or demonstrated gap in existing controls. Check legitimate use and recovery too.
3. Sync each candidate or repair with the integration tip. Before merging, check the entire item, including behavior it must preserve, even after a focused test passes. Repair known regressions first. For every changed operation governed by an architecture decision, trace entry to effect and back to the owner, even when the owner is unchanged. Expose duplicated or ignored decisions despite identical output. Allow compliant indirect paths and scoped exceptions. Record the candidate, path, decision and evidence. Repair bypasses and hold unknown conformance. Repeat when either revision changes. Keep authorized diagrams and pointers current without rewriting history.
4. Integrate verified candidates. Record each landing against the change and item ID in Git or existing progress records, and in `## Comments` for local tickets. Never create a tracker for list work. A usable integrated output unlocks dependents. If the tracker closes through PRs or a PR was requested, follow the applicable authorization for a draft after the first integration. Reserve closing references for acceptance.
5. After each list integration, verify that item's steps on the integrated version and record the result below. Between items and after interruptions or compaction, recheck source, scope, progress and the next dependency. Handle side questions without changing the mission. Respect redirects, pauses and cancellations. Continue without per-item prompts.

## Progress and stalls

Fix the denominator at distinct authorized items, including previously integrated, blocked and skipped items. Change it only on an authorized scope change. Send one immediate message per first integration with ID, title and `Integrated x/y`. Count only verified landings for this change. A pre-existing behavior can pass without a new landing. No batching, worker handoffs or repeat counts for repairs. For lists also report `Verified n/y` separately using only current evidenced passes. Update it when evidence changes. Neither count establishes delivery.

Track attempts per item and obstacle across workers, merges and repairs. Unless specified otherwise, after three consecutive failures without measurable progress, including the first, stop retrying. Expected red tests and waiting for checks do not count. Change tactics using new evidence. Never repeat unsafe actions or bypass approval. Preserve the worktree, attempts, evidence and next action. Include counts even at zero.

- **Skip only a safely isolated stall that no unfinished item needs**, directly or indirectly. Record the attempts and next action on the ticket or in existing progress notes. Report the skip, keep it open and in the total, unlock nothing and continue independent work. No automatic retry this run.
- **Otherwise pause the whole run**, including unrelated dispatch and merges. Pause workers safely. Report the missing output, dependency chain, affected IDs and unblock action. Uncertain isolation and shared failures require the same pause. Resume once the cause changes. Keep a stalled repair's integration count with acceptance pending.

## Record list evidence

Only the coordinator updates the original list. Serialize worker results by ID. Confirm the observation applies to the integrated build, including any later merges. Re-read the latest file and governing revision before each update. Match by ID, merge only that item's `status` and `evidence`, preserve unrelated edits and verify the saved result. Reject conflicting or stale worker results. Reconcile changed sources before continuing. Never overwrite the file from a worker snapshot, alter the source, targets, order or dependencies, or drop items.

- `NOT_RUN` until observed. Retain any unresolved failure or invalidated result when a new check cannot run. Missing access or by-hand proof stays outstanding.
- `FAIL` for an observed violation, including a regression. Keep the observation, tested revision, reference and reason through repairs.
- `PASS` only after observing all applicable steps and binding conditions on the integrated result. Record `evidence.revision` (tested build), `evidence.observation` and a retrievable `evidence.ref`, with entry point and environment when relevant. Preserve prior failures. Never use the plan revision as a build ID.
- `STALE` when earlier proof is missing, invalidated or no longer applicable. Retain the earlier evidence and reason. Reuse valid evidence only where scope, paths and relevant dependencies still match. Recheck affected results after changes.

## Accept the integrated change

Run the quality loop on the latest integration tip. Supply the agreement, IDs and actual item checks to each skill, including list steps as acceptance criteria. Use project commands. Report missing evidence and unrun checks. Keep acceptance pending for any missing required check or unverifiable promise. On a partial run, perform feasible checks, report remaining work separately and leave final acceptance, closure and PR readiness pending.

1. Run final typechecking and the full test suite. Invoke the "verify" skill on commitments, prohibited effects, item criteria, supplied stories and associated `test-cases.md`. Keep evidence by ID. For lists apply the rules above after each observation. Pass existing receipts through to avoid repeating external effects. Preserve unverifiable and by-hand cases.
2. Invoke the "test-audit" skill. Keep its **Claims** visible and unchanged. Clarify disputed business rules. Return failed checks and **Next red tests** (surviving mutations, uncovered criteria or empty claims) to the repair loop.
3. Invoke the "code-review" skill with the original base, agreement and items. Follow its conditional security review. Check findings against their sources. Repeated suggestions count once. Explain declined speculative hardening. Separate advisory risks and unrelated drift.
4. For confirmed defects and audit gaps, invoke the "tdd" skill with a failing test, then repeat integration, affected checks and review on the latest tip. Apply the same stall rules. Hold acceptance for unresolved findings or required approvals.
5. Reopen the source and record before acceptance. Reconcile every deliverable, item check and observation against the current revision. For story-led work, keep technical results separate from the confirmed experience. Reuse story findings only for the same revision, scope and tip. Otherwise invoke the "story-verify" skill when available. Report contradictions and missing proof even if every item passed. Hold affected acceptance, preserve independent evidence and route missing scope to the earliest incorrect source. Storyless work uses technical acceptance.
6. For tickets, attach the integration commit and **Checks run**, close only accepted work per tracker and mark a parent complete or PR ready only when its entire scope is accepted. For lists, report outstanding IDs and evidence without tracker changes. A plan becomes history only on full delivery or supersession. Push, publication and default-branch merge require existing authorization. Clean up only safely integrated worktrees created for this run, preserving edits and project cleanup approvals.

End even a partial run with **Checks run** for the latest integration tip. Use the applicable progress line.

```
## Checks run
- requirements: <source and revision, accepted IDs, outstanding IDs, partial / accepted / pending>
- features: <integrated/total, verified/total, FAIL, STALE, NOT_RUN, evidence references>
- tickets: <integrated/total, tracker close-out or pending>
- skipped or blocked: <IDs, reasons, affected items, attempts and next action>
- typecheck and tests: <commands, results, focused runs or reasons skipped>
- verify: <results, test cases, by-hand checks, evidence>
- story: <revision, scope, matches, drift, pending, unverified or no story>
- test-audit: <claims, uncovered criteria, surviving mutations>
- code-review: <standards, agreement, security or skipped>
- integration: <branch, SHA, PR if applicable, preserved worktrees>
```

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
