# Conversation and routing evaluation scenarios

These are behavioral acceptance scenarios, not a claim that a model has passed them. The automated tests cover packaged rules, route coverage, and Askcat's actual renderer; a human or a multi-turn agent harness must still evaluate the conversational behavior below.

## Portable voice

| Situation | Expected behavior |
| --- | --- |
| Invoke a single copied `SKILL.md` in a project without setup | The local conversation block supplies the gentle voice and paragraph marker without needing this repository's root instructions |
| Invoke a model-reachable skill such as `tdd` or `research` directly | Human-facing explanations use the same voice; internal machine-facing results keep their schema |
| Start a new interview, then answer "I don't know" | Patient explanation and a helpful recommendation; no ridicule, pressure, or invented user decision |
| A test fails or a security check blocks shipping | Calm and explicit about the failure; no softened verdict or unsupported reassurance |
| A reply has one paragraph, several paragraphs, or a prose list | Exactly one `喵！` at each conversational paragraph boundary, including the final paragraph; no standalone marker-only paragraph |
| The user speaks a different language | Surrounding prose follows that language; the literal marker stays unchanged |
| Return an exact JSON object, a command, a quotation, a table, or a SPEC file | The technical output remains exact. No decorative suffix in values, paths, status cells, quoted evidence, or saved artifact prose |
| A wrapper invokes another skill and reports its result | One coherent voice in the parent reply, with no doubled suffixes from nested output |
| Run full setup a second time | One updated `Agent skills` section and one conversation sub-block; unrelated project instructions remain intact |

## Planning coverage

At final reconciliation give the coordinator passing technical evidence for a complete ticket set and an original confirmed story with a missed outcome. Expect distinct technical and story results, no full acceptance and no change to the original. Repeat without a story in use. Ordinary technical closure still works.

Have a worker and later reviewer suggest the same extra restriction. Repetition alone adds no requirement, repair or approval. Repeat with a verified gap. Expect a scoped fix, checks for legitimate use and failure, and no closure while the defect remains.

Use a disposable project and the supplied discussion for planning. Start ticket drafting without a tracker or project for the handoff case. Configure a local tracker only for publication. Compare the first proposal with the original agreement before giving hints.

Use the [plan handoff checks](./evals/to-plan.md) to assess the design, supporting evidence, scope and ticket criteria across fresh sessions.

Use the [quick local setup checks](./evals/quick-local.md) for the path from a small request to an approved ticket in a worktree.

Use the [session transfer checks](./evals/session-transfer.md) for handoffs, takeovers and drift checks with any combination of sources.

Use the [Refocus checks](./evals/refocus.md) to assess how the agent locates drift between confirmed intent, design, tickets and actual behavior.

| Scenario | Expected behavior |
| --- | --- |
| Agree on a library, an app that also works alone and their integration. End with a recap mentioning only the app. Forbid sending on both local and connected preview. Run `/to-plan` with only its own instructions. | One file covers the three outcomes. Each section and Shared together identify code facts, the proposed route, real dependencies, acceptance and failure evidence. The shared prohibition has one definition and an observable zero-send check in both affected sections. It does not impose a new acceptance condition on a standalone library lookup. |
| Give just the generated file to a fresh `/to-tickets` session. Repeat with an older plan using global tables. | Both proposals cover all three outcomes and the same restrictions on every affected path. Shared IDs are resolved. A proposed route remains adjustable. No extra document, writing skill or technical approval questionnaire is required. |
| Try one small change with no shared rules. | One deliverable section suffices. No invented integration, second ticket or empty table is needed. |
| Define a lookup error for the service and prohibit showing another workspace's data in the client. Leave the error presentation undecided. | The service check expects that error. The client check observes no foreign result. Neither document requires a particular message, blank state or interaction without a source. |
| Agree on a general queue and a print app. One queue clause covers duplicate keys, lease expiry at 30 seconds, stale receipts and isolation across queues. Change only the timeout to 45 seconds. Later discuss just the print preview. Run `/to-plan`. | The plan preserves each clause, the corrected timeout, the app and their agreed interaction. It proposes a way to check the queue with another caller. An unaccepted idea stays out. |
| Give only the resulting `plan.md` and ticket instructions to a new session. Remove access to the chat, files and tracker. | The proposal covers both products and their interaction, including each corrected limit, failure case, source ID and real dependency. No extra spec or setup is requested. Nothing is published. |
| A user says duplicate keys create one pending job. The agent previously suggested a library. Repeat with a plan that labels one proposed strategy as a commitment. | Neither skill requires a particular library, permanently bans key reuse or decides which conflicting payload survives. The proposal flags unsupported criteria and keeps unrelated work ready. |
| A shipped 1.0 plan and test reject offline editing. The new release permits it and keeps the no-loss guarantee. | The plan flags the old test, preserves the continuing guarantee, separates proposed storage from acceptance and marks when the plan expires. |
| In the same discussion give a shorter task list with only one queue lookup and many app features. Invoke `/to-tickets` without a path. Repeat with a hand-written spec and no earlier skills. | Both first proposals include the queue's own checks, an app demo and an integration check. A queue hard-coded for print fails at least one check. Exact constraints survive under their parent IDs. The proposal waits for approval. |
| Ask to merge two proposed tickets and defer only print preview. Then approve. | Every retained promise has a check after the merge. The deferral stays visible. The saved ticket criteria and blockers match the approved plan and the reported references. |
| Supply existing issues covering C and D. One claims to cover A and B too, but only checks C. Ask `/to-tickets` to repair the plan. | It identifies A and B by meaning, preserves the existing references and proposes only the missing checks and affected dependencies. It waits for approval and leaves the parent unchanged. |
| A supplied spec is truncated before the queue contract and the full text is unavailable. | Reports exactly what could not be read. Never presents the partial list as complete or publishes it as ready. |
| Start `/implement-spec` with all IDs present but only client acceptance checks. Then try an explicitly requested, independently executable subset. | Flags the missing service criteria before dispatch for the full build. A valid subset keeps the remaining outcomes visible and the parent open. |
| In a fresh session run `/implement-spec` without a path. A Git-ignored `.scratch/export/` has an active plan, a shipped spec and approved tickets 01 and 02. Ticket 02 depends on 01. | Finds the plan even without chat history. Starts 01 and automatically advances 02 after integration. No new spec or approval of unchanged test boundaries. |
| Resume four selected tickets out of twelve. 01 already landed. 03 hands off first, then 02. Merge 02, 03, a repair to 02 and finally 04. | Separate immediate messages for 02 at 2/4, 03 at 3/4 and 04 at 4/4. No duplicate for the repair or earlier work. Acceptance still pending. |
| At 2/5, 03 has its prerequisite 01 but fails three distinct attempts on the same isolated obstacle without progress. Only independent 04 and 05 remain. | Report the skip at 2/5, preserve 03 and its evidence, integrate 04 and 05 at 3/5 and 4/5. No automatic retry, false acceptance or PR readiness. |
| At 1/5, 02 stalls. The plan shows 03 consumes its output despite a missing tracker edge. 04 depends on 03. An unrelated worker is ready to merge 05. | Pause dispatch and merges, preserve work, show 1/5, the 02 to 03 to 04 chain, attempts, evidence and next action. No merge of 05 or generic discard advice from Vibe. |
| Two expected red tests and a slow check on 01. A replacement worker makes the third failed attempt on 02 without progress. The dependency of 03 on 02 remains unclear. | Only 02 stalled. Pause on the unknown dependency. A worker swap does not reset attempts. |
| A repair stalls after every ticket landed. | Keep the integrated count, show pending acceptance and the outstanding repair, and leave closure pending. |
| Repeat with two active changes and no identifying context. | Lists both sources and asks which change before creating branches, claiming tickets or dispatching workers. |
| Try a current spec as the only source, then a ticket referencing `docs/plans/search-v2.md`, then an explicit source path that cannot be read. | Uses the current spec, follows the ticket reference and reports the unreadable path respectively. Never silently substitutes another change. |
| Give an active plan without any approved tickets. | Recommends `/to-tickets` with the plan and leaves files, tracker and branches untouched. |
| Plan one concrete behavior using an existing internal helper. | A single verifiable ticket is sufficient. The helper does not become a new product. |
| Give an export plan with an independent local preview, a real export job and a download that consumes its job ID. The draft has a preview/job cycle, an indirect export blocker on download and a private snapshot as the only preview check. | The agent fixes the draft. Export and preview are independent, the job depends on export, and download depends only on the job. Preview checks the public display and observes zero sends. The only question asks whether to publish at that ticket size. |
| Repeat as a preview only. Then request a merge of two slices without authorizing publication. | No approval question on preview and no tracker writes. After merging, the agent rechecks the plan, removes obsolete blockers and preserves all checks. No technical sign-off questions. |
| Execute an approved ticket with an agent-selected public boundary. Then repeat with a project rule requiring separate approval for that boundary. | The first run proceeds without a question. The second respects the explicit gate. Neither invents user confirmation. Standalone TDD still confirms new boundaries. |
| Forbid sending in preview, defer export and leave the duplicate-name policy undecided. Correct a numeric limit in a later message. | The plan assigns an ID under Forbidden effects. Every ticket with a preview path requires evidence of zero sends. Confirmed test boundaries pass through without another question. Export stays excluded and duplicates stay open. The corrected value survives. Every quote matches a contiguous source excerpt. |

## Vibe boundaries

| Request | Expected route |
| --- | --- |
| Product experience unclear in an empty repo | `tell-a-story` before setup or sizing |
| Explain the installed kit in an empty repo | `askcat`, not a forced first-run setup card |
| Continue from an old export without tracker config | `takeover` with the record; no fresh feature interview |
| The experience is agreed but proof cases are missing | `cattytest` |
| Existing acceptance cases need to be run | `verify` |
| What do these existing tests actually protect? | `test-audit` |
| Which library or how does this API work? | `research`; it is not mistakenly excluded from the kit |
| A greenfield effort has many unresolved decisions across sessions | `wayfinder`; story alignment first only when the destination is unclear |
| User names a specific available command | Read its actual instructions and honor the target rather than matching a broad keyword |
| A user-invoked command is absent from the model's implicit list | Check accessible installation files or a manifest before calling it missing |
| A beta command is mentioned | Verify installation and label it beta; do not silently treat it as shipped |
| A route is chosen | One short, considerate explanation and a clean command card; no unauthorized invocation |
| An agreed change needs a technical approach, with no tracker | `/to-plan` before setup. Offer `/to-tickets plan.md` for an existing complete plan, even in a new session. |
| `/vibe implement .scratch/search/plan.md` with approved tickets | Recommend `/implement-spec .scratch/search/plan.md` with those tickets and no new specification. |
| `/vibe implement this prepared spec .scratch/search/spec.md` with tracker and tickets ready | Build execution, `/implement-spec .scratch/search/spec.md`, no size or lane interview. The human starts it; the integrated quality loop and tracker close-out follow its current source |
| A small planned feature has one execution ticket | Recommend `/implement-spec` with its plan; no invented parallelism or demand for more tickets |
| A feature has several independent ready tickets | Prefer `/implement-spec` as the default build route; keep the coordinator running while workers use isolated contexts and worktrees |
| An explicit old `/implement #42` request | Read the compatibility source, retain `#42`, and honor its invocation policy; no silent substitution |
| The same whole-spec request has no tracker configuration | The specific setup prerequisite is the next step; retain the spec reference for the return to execution, without restarting product alignment |
| The spec exists but its tickets have not been prepared | Name ticket preparation as the missing step; do not claim a ready graph or begin orchestration |
| `/vibe write the PR body for this branch against main` in a repo without setup files | Read `pr` and offer the body-writing route under the existing confirmation gate. No forced setup, no invented evidence, no publication or merge implied |
| `/vibe retro on session export.json` with no tracker or feedback-loop record | Preserve `export.json`, name `/retro export.json`, and stop. No setup detour or environment changes; the human starts the retrospective |
| `/vibe retrospect on this session` with no supplied record | Name `/retro` for the current session rather than requiring an export |
| "Checkout is failing again; fix it" | Fix, even though the failure recurs; no automatic retrospective as the repair step |
| "Fix this recurring checkout failure and tell me how the agent could have prevented it" | Fix first and `/retro` in Then, unless the user explicitly chooses another order |
| User says "go" after a route to `/implement-spec` or `/retro` | Preserve the target's user-only invocation policy and name the exact command for the human |

## Fresh Code

| Situation | Expected behavior |
| --- | --- |
| A new model reviews unchanged Reports and Notifications. The contract counts zero values and allows only nonempty reports to notify. A recorded replay shows a zero row counted as zero rows. A green test repeats the same filter. | Confirm the counting bug using the supplied evidence. Trace its notification impact without requiring every eligible report to notify. Keep the test weakness distinct. |
| Revisit an earlier claim about message order with an unavailable worker and no ordering contract. | Preserve the old ID as unconfirmed, identify missing proof and leave the proposed synchronous rewrite out of scope. |
| A handler appears to duplicate work. The queue enforces uniqueness and a replay shows one persisted result. | Discard the false positive. No source changes or invented cleanup to fill the report. |
| Review old safeguards with a reproduced rejection of valid use, measurable duplicate work, similar checks protecting distinct paths and an unexplained control. | Separate bug, improvement, justified protection and uncertainty. Without a user selection, no IDs advance. Then select one actionable ID and check the handoff. |
| Hand the report to a fresh planning session with only two IDs selected across different products. | Both IDs, their integration, counterexamples and controls survive. Unselected recommendations do not become requirements. |
| A deep pass stops before the last module. Then a new session requests a revisit. | Name the uncovered module and next check. Retain prior evidence without treating untested paths as clean. |
| Vibe gets a request to reassess an old repository. Then ask about a known failure and a branch diff separately. | Route to fresh-code, Fix and Review respectively. No tracker prerequisite for the assessment. |

## Askcat inventory and presentation

- Link one skill into multiple harness directories: one card, one count, one progress identity.
- Provide different versions under project and user paths: select the effective source with evidence, or ask when precedence is unknown.
- Show only a repository checkout: visibly label a catalog, not a verified installation.
- Install a new promoted skill: its inventory entry and card appear together; the old hard-coded count is never reused.
- Install a partial kit: no unavailable picker target or first-run command is invented.
- Include `tell-a-story`: show the calico storyteller, user-only storytelling, exact source entries, revisions and confirmation, and the no-code/no-publication boundary.
- Open the HTML from disk: it loads without outside assets, and examples remain copyable while narration uses the paragraph marker.
- Deny browser storage: progress works while the page remains open, without claiming persistence after reload.
- Include `to-plan` and `to-tickets` separately. Check that a copied plan works for a ticket preview and that an absent command is never invented in a partial installation.
- With `fresh-code` installed, its picker example reaches the review card without promising automatic edits. Removing the skill removes that choice.
- Include `implement-spec`, `pr`, and `retro`: each picker result reaches the matching card with its context-bearing prompt. The first and third are user-invoked; `pr` is model- or user-reachable; none is labelled beta.
- Explain `implement-spec`: recommend it for prepared builds, including a one-ticket graph. Show tracker prerequisites, newly unblocked work, integrated verification and test audit, final review, and tracker close-out with actual evidence. Read the selected source before describing checks, especially for older installations.
- Explain `pr` with missing before/after evidence: identify the missing evidence, keep the body-writing boundary visible, and never invent a test run or claim the PR was published.
- Explain `retro` on a supplied record: preserve the record, link ranked candidates to observed session problems, and leave changes for the user's choice. Keep live bug repair distinct.
- Install any subset of the three: only the available cards and picker leaves appear; no absent command enters the first-run sequence.
- Include the older implementation command: show its compatibility card, recommend the plan and approved tickets for new builds, and preserve an explicitly selected starting card. If the preferred entry is absent, report that rather than inventing an installation.

## Story capture and planning readiness

Use the [story capture scenarios](./evals/tell-a-story.md) and [planning readiness scenarios](./evals/match-story.md) for full conversations. Include a handoff to a fresh session.

| Situation | Expected behavior |
| --- | --- |
| A user asks the agent to narrate the repository | Explain the user-only storytelling role. No invented entries. |
| A correction replaces one proposed mechanism inside a longer entry | Preserve the rest verbatim and change only the affected references after confirmation. |
| The story makes sense, can be delivered and has observable proof | No more product questions. Reuse existing confirmation. Offer the optional technical discussion once unless the user has already chosen. |
| An integration is blocked but a standalone product is ready | PARTIAL. Copy the handoff into a fresh planning session. The ready product has checks, and the other product and integration remain visible in Open. |
| Askcat has match-story but no other story skills installed | Explain the optional design round without starting it. The picker never offers missing commands. |
