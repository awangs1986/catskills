---
name: to-plan
description: "Turn an agreed change and current code into one technical execution plan with acceptance checks for direct ticket creation."
disable-model-invocation: true
---

# To Plan

Write a single, self-contained Markdown execution plan for this change. **The recipient has only this file and the ticketing instructions.** They must be able to draft accurate tickets without the chat, repository, external documents or your memory. Go directly from the original discussion to the plan. Skip `/to-spec`, including any intermediate or abbreviated spec. Planning needs no tracker. Leave publication, ticket creation and implementation to their own steps.

**Only the agreement can create requirements.** Before designing anything, sort the original decisions by what a ticket writer should do with them.

- **Commitments** describe results people must get.
- **Forbidden effects** describe what must never happen while using a delivered feature. They are binding commitments with their own IDs and evidence. "Preview only, do not send" requires observing zero sends on every preview path.
- **Deferred work** lists features the user agreed to postpone. "Build export next year" needs no export ticket now.
- **Open** holds unsettled behavior. If the user reserved a decision, identify what it blocks.

Keep this list fixed during design. Never use your design, an inferred need or an earlier assistant suggestion as a source. Use quotation marks only for an exact, contiguous excerpt. Cite a correction separately or paraphrase the final decision without quotes.

## Establish the change

1. Read the original request, earlier decisions, corrections, rejected alternatives and relevant linked material. Use a recap as an index. Preserve exact limits, prohibitions, reasons and phrases like "this release only". A later focus on one product leaves the other agreed products in scope. If a named source is incomplete, recover it or say exactly what remains unknown.
2. Inspect current instructions, relevant glossary and ADRs, the affected code, existing tests and project check commands. Trace the path from actual callers through state changes to the result. Follow dependencies far enough to explain where a change belongs. Include the relevant facts in the file. Distinguish observed code from proposed additions and unrun checks. In a new project mark the starting point as proposed.
3. Compare the current goal with earlier plans, closed tickets and tests. Flag conflicts and explain what needs to change. Completed or superseded plans are historical even if their files still say active. A test may encode a decision for an earlier version. Keep applicable project rules, explicit approvals and continuing guarantees. Surface uncertainty about which still apply before relying on it.
4. Choose a concrete route and explain the main trade-off. Resolve reversible technical details from the code. If two plausible choices give different visible results, put the difference in Open with its affected IDs and leave independent work clear. A constraint on count alone leaves overwrite policy and later reuse undecided. Preserve existing behavior outside the requested change.

## Write one plan

Use the user's destination or the project's plan convention, otherwise `.scratch/<change>/plan.md`. Read the destination first. Preserve unrelated work and prior releases, using a distinct change slug when needed. For a requested preview or a read-only workspace, return the same Markdown inline. Follow the project's document language, otherwise the user's. Keep IDs stable across revisions and carry over existing IDs. Use short local IDs for new promises.

Give every independently falsifiable promise a row, **including each explicit compatibility or preservation requirement**. Use an existing caller or fixture to show what must keep working. A mention in Current code alone loses that requirement in handoff. Split compound clauses under their original ID (`R6.1`, `R6.2`). Merge repeated statements of the same promise. Omit empty optional details and use labels in the document's language.

```md
# <change>
Scope: <change or release> | Base: <branch, revision or observed workspace state>
Status: <active or draft> | Expires: <delivery or supersession, then historical>
Outcome: <actors, products, what changes for each and how they interact>
Confirmed test boundaries: <exact approvals and source, or none recorded>
Proposed test boundaries: <only unconfirmed boundaries>

## Current code
<project terms, units and examples needed to interpret the plan>
<entry point → current behavior → result, reusable symbols and relevant tests>
<what already works, what changes and how to distinguish them>

## Commitments
| ID | Deliverable and binding outcome | Source and duration | Acceptance, counterexample and evidence |
| --- | --- | --- | --- |
| <original ID or ID.part> | <one promised outcome> | <short source quote or specific binding rule, duration> | <condition → action → observed result, what would fail, how to tell> |

## Forbidden effects
| ID | Prohibition and source | Affected paths | How to observe absence |
| --- | --- | --- | --- |
| <ID> | <one forbidden effect and duration> | <commitment IDs> | <exercise each path and check zero occurrences> |

Deferred work: <future features only, who deferred them and why>

## Proposed implementation
<first end-to-end path, then each remaining stage with IDs, change points and proof>
<shared contracts, inputs, outputs, state transitions, errors and trade-offs>
<ID depends on ID because of a specific prerequisite, or independent>
<what can change freely, what requires renewed agreement>

## Verification and fallback
<IDs → boundary, data, command and working directory or manual steps, expected observations>
<unverified assumption → first probe → alternate route if false, safe retry or rollback where relevant>

## Open
<open issue → affected IDs and whether it blocks them>
```

Write for ticket drafting. Use one short line per current fact, commitment, stage or probe. Aim for about 40 words per row and 300 words outside the table for a small change. Expand only to preserve decisive details. Group verification by boundary and refer to IDs instead of repeating checks. Keep schema sketches and algorithms to what affects a ticket boundary. Define local terms and include the substance behind references. Never invent commands, defaults, evidence or approvals. Missing from an excerpt means unknown.

Example of two distinct commitments from one decision

```md
| R6.1 | Allow three pins | "up to three pinned notes", this release | Pin three notes. All three appear. Attempt a fourth. More than three visible pins fails. |
| R6.2 | Preserve existing callers | "keep pin(id) working", continuing | Run the old one-argument caller on an unpinned note below the limit. The note is pinned. A new required argument fails. |
```

Stop at the stated observation. Whether the fourth pin is rejected or replaces an older one belongs in Open for R6.1. A proposed design cannot decide that for the user.

## Check the handoff

Compare the rows with the original decisions both ways. Check each quote verbatim. **Could a different implementation satisfy the agreement but fail this check?** If so, narrow the check. Move optional mechanisms to Proposed implementation and unanswered behavior to Open. Verify that each supplied ID survives unchanged or as the prefix of each split row. If a platform and its first application are both promised, include a way to check each independently and a separate integration check.

Re-read every "only", "never", "do not", "keep" and "approved" in the original discussion. Point to the ID and failing check for each restriction, and the explicit status of each approval. Fix omissions before handing off. Then put the chat aside. Using only the draft, reconstruct each product, its proof, real blockers, deferred work and freedom to change the route. Repair any missing definition or plausible wrong result that could pass all checks. Keep this check private.

An active plan applies only to the identified change. Keep a draft when scope or the first viable path is blocked. Never install the plan as standing project rules. For a saved file give its location and the next human command `/to-tickets <plan reference>` when ready. An inline plan is an exact-format technical artifact. Return the Markdown document alone, with no conversational text or closing marker. Never invoke the next skill yourself.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
