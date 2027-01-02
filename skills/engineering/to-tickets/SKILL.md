---
name: to-tickets
description: "Turn a technical plan, existing spec or conversation directly into independently verifiable tickets with acceptance checks and dependencies."
disable-model-invocation: true
---

# To Tickets

Break the agreement into independently verifiable tickets. You own the technical review. The user's only routine decision is whether the proposed ticket size works for publication.

A preview needs no setup. Before publication read the project's tracker instructions, normally `docs/agents/issue-tracker.md`. If absent, prepare the proposal and recommend `/setup-cat-skills quick` for small local work or full setup for shared trackers. Local Markdown tickets use the tracker's status values directly. No separate triage labels, domain docs or feedback-loop setup are needed.

## Process

### 1. Account for the whole agreement before drafting

Read the supplied execution plan directly. In a fresh session the complete plan alone is sufficient to draft tickets, even without the original chat or code. Its source anchors explain provenance. Do not demand access to them when the agreement is present. With no argument use the current discussion's plan path or inline plan and available original decisions. Never require or generate an intermediate spec, parent issue or user-story list. Existing specs, plain plans and conversations remain valid sources. A task spreadsheet or recent summary can omit a product. Recover genuinely missing content from accessible originals and relevant comments.

For a plan ID or lost reference, follow the project instructions to the repository plan index when available. Open the matching plan and verify its scope. Related entries supply context and never expand the requested ticket set. A supplied plan alone remains sufficient.

When there is a current plan, **its active revision governs the tickets**. Check scope, revision, base, lifecycle and readiness. Use earlier releases and superseded plans only as history. A partial plan authorizes drafting only its independent ready scope. Account for blocked IDs and reasons separately. Drafts are for review only. Preserve project approval rules.

Read every deliverable, product journey, interaction, shared contract, design and ticket guidance section. Older plans with global tables still work. Match by meaning across layouts and languages. Use the guidance to choose slices and verify coverage. The plan's behavior governs even if a suggested split misses it.

Build a private checklist by ID before slicing. Preserve source basis, actor, scope, limits, exceptions, duration, direct dependencies and decision status. Split compound promises with stable linked IDs. An omission in a later recap never removes a promise.

**Establish the complete set of binding requirements first.** Read the cited source excerpts. Keep the supported part of each clause and flag contradictions.

- **Plan with explicit binding IDs.** Use those IDs and the applicable shared rules for acceptance. Only cite IDs already in the plan. Keep unnumbered details from product summaries, agreed behavior, implementation notes and proposed tests in the design notes. If source evidence establishes a missing obligation, flag the gap for plan repair and preserve its substance. Do not invent local IDs or hide extra checks under a valid ID.
- **Older or unstructured source.** Give each unnumbered obligation a local ID and source section. Never derive requirements from illustrations or suggested methods.

- **Acceptance** comes from commitments, explicit forbidden effects and binding decisions with evidence. Preserve applicable project rules. Include a local observable check for each shared obligation on every affected path. Check the exact forbidden result. A broader absence check can reject valid behavior. A passing integration cannot replace independent proof.
- **Binding technical decisions** require source words that explicitly mandate the method, or a precise applicable project rule. A design section alone never qualifies, even if it specifies just one mechanism. For each required method name the component, configuration or runtime path to inspect. If another method could produce the same visible result, a behavior test alone is insufficient.
- **Implementation notes** carry the concrete technical design, contract references, preferences, delegated choices, agent proposals, probes and fallback. Show how a proposed method serves the outcome. A method is mandatory only where the source requires that specific method. Suggested metrics and test data never create new product limits.
- **Outside ready work**, preserve deferred and open items separately. An undecided or postponed outcome does not forbid it. A real prohibition still needs a check even if filed under exclusions. Flag a contradiction between an unresolved item and a binding claim on the same decision. Preserve unaffected obligations.
- **Verification** distinguishes user-confirmed boundaries with explicit approval evidence from agent-selected methods. Approval of a goal or breakdown never confirms an unstated technical choice.

Use only what the supplied authority supports. Apply explicit corrections to affected clauses. If a later instruction changes a binding commitment, identify the affected IDs and reconcile the plan before publishing changed tickets. A conflicting draft must not silently replace the plan. Keep unrelated work moving. Flag a stale parent spec without editing it.

When repairing an existing breakdown, read the current tickets first. Reuse their references, preserve accepted work and propose only missing or changed criteria, tickets and affected dependencies. Avoid duplicates on retry.

### 2. Explore the codebase (optional)

When available, inspect relevant code and tests to check the base, use the project's glossary and respect applicable ADRs. With only a plan, use its recorded baseline, label it as supplied and keep unverified details provisional. Keep open choices out of acceptance checks. Identify exactly which work they block.

Use the exact observation promised at the affected interface. Do not extend it to an unagreed outcome elsewhere.

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice delivers a narrow, complete behavior through the layers it needs. The actor may be a person, a caller or an operator.
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Include preparation in the first slice that needs it. Separate it only when it delivers a checkable prerequisite.

</vertical-slice-rules>

For each independently promised capability, name an independent actor, setup and observable result that could demonstrate it without relying on other deliverables. Check each agreed interaction separately. A related group of criteria can share a demo if each obligation is observable there.

Draft the direct prerequisites for each slice. A preferred sequence alone creates no dependency.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Review the draft against the original plan yourself

Reopen the full supplied plan or equivalent source after drafting. Review the complete set before showing it, after edits or regrouping, and once more against the final ticket bodies before publication. Fix mistakes and repeat the affected checks yourself.

1. **Design and coverage.** Walk the plan's stages, shared contracts, failure paths, compatibility, exclusions and open decisions. For each commitment and forbidden effect, find a specific check that would fail on every affected path if it were violated. A title, ID or successful integration alone proves nothing. Trace each ticket back to the plan to catch invented scope. Preserve binding design choices. Record justified changes to adjustable steps and any fallback probes on the affected ticket.
2. **Direct prerequisites.** For every proposed blocker, name the output the next slice needs. Remove the edge mentally. Could that slice still run and prove its result independently? If so, drop the edge. Keep real prerequisites such as a required interface or migration. Remove indirect duplicates (if 03 needs 02 and 02 needs 01, list only 02 on 03). Check for missing dependencies, cycles, invalid references and supposedly parallel slices that actually need each other's outputs. Repair the split or order and recompute blockers.
3. **Test boundaries.** Choose the smallest public interface that can demonstrate the result and a meaningful failure. Reuse confirmed boundaries. Evaluate proposed ones against the plan and available code. For prohibitions, observe absence on every affected path. Record boundary, evidence and provenance. With the plan alone, mark details for later verification as needed.
4. **Meaning.** Compare each part of a check with its supporting words in the plan, including shared rules. For each prohibition keep the exact action and protected object. For each positive result remove extra behavior. If an alternative can meet the agreement and fail the check, narrow the check. If a meaningful violation could pass, strengthen the observation. Keep useful engineering safeguards in the implementation notes and unresolved decisions visible.

### 5. Present one decision

Show the plan reference and revision once and a compact, numbered proposal grouped by deliverable. Write the check column from the binding checklist alone. Pair each ID with its shortest sufficient observable check. Keep direct blockers in their column for information. Save adjustable choices and detailed test procedures for the ticket notes. Omit the review narrative, technical sign-off checklist and boundary appendix unless requested.

For each required method include one compact preview line with `ID | decisive source words or project rule | required method | evidence of use | affected tickets`. Omit the line entirely when the source specifies only the outcome. Move methods supported only by the selected design out of all acceptance checks. Keep the required ones in every applicable published ticket.

| Ticket | Deliverable and title | Blocked by | Requirement ID and observable check |
| --- | --- | --- | --- |
| 01 | <product and outcome> | <ticket numbers or none> | <ID> <condition and expected result> |

Show existing evidence, gaps and deferrals briefly when relevant. Keep unresolved items out of ready work. Only surface a genuine decision about behavior, scope, compatibility or an explicit approval rule that the sources cannot settle. Explain the consequence in plain words. Never ask the user to audit blockers, choose test boundaries or validate your technical review.

For a preview only, stop after the proposal and any scope gaps. Skip tracker setup, publication instructions and approval questions. For publication, reuse explicit approval of an unchanged breakdown. Otherwise use the following question as the closing line in the user's language.

> Can I publish the tickets at this size?

Keep that question strictly about ticket size and publication. Never include dependencies, coverage or test boundaries in it, even as part of a combined question. A request to split or merge is feedback on size. Revise and repeat the review. Never infer permission to publish from silence or a size preference alone.

### 6. Publish the tickets to the configured tracker

If a feature list already tracks this scope, keep previews read-only. Before publication resolve any overlap with the user unless they have already chosen a switch. Preserve prior IDs and evidence. Never run two active records for the same work or silently migrate in-flight items.

Publish only the approved breakdown or approved corrections. Run the review in step 4 on the final bodies. Restore dropped clauses. If the reviewed breakdown materially changes, show the revision for approval first. Never treat approval as dropping an omitted requirement or as a waiver of a separate project rule. Retain existing ticket identifiers. Follow the tracker configured by `/setup-cat-skills`.

For each ticket, cite the plan location, revision when supplied, change and relevant section or IDs. Include the substance of every applicable shared rule and its local check. For inline plans carry the necessary context into each ticket and identify the discussion. Include the user's exact short qualifier or a precise source anchor when easy to misread. Keep the ticket usable without the chat. Record why each direct blocker is necessary. Include the applicable design steps, trade-offs, direct prerequisites and evidence. Keep adjustable implementation details separate from acceptance.

For a quick local tracker (`<!-- cat-skills:quick-local -->`), a settled conversation can supply an inline plan for **one self-contained ticket**. Use this only if no existing plan or spec governs and the agreed outcome, scope, constraints and evidence are clear. Keep the normal size and publication decision. On approval include a short `## Inline plan` in that ticket with the agreed source words, binding IDs, selected approach, observable checks and a record of the actual approval and its scope. Use the ticket's own path and section as its reference. Never manufacture approval, shrink the task to fit one ticket or overwrite a missing named source. Preserve the full plan for broader work.

- **Local files** → respect a configured custom path. By default write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`. Number a new set from `01` in dependency order (blockers first). On repair use unused numbers for additions. Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below.
- **A remote issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking / sub-issue relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Read back the saved files or issues. Compare their criteria, source references, blockers and test boundaries with the reviewed breakdown. Return the mapping with real ticket references and identify anything missing or unverified. On partial publication, retain existing references and reconcile only the gaps before claiming completion. When ready, give the human `/implement-spec <plan reference>` and the ticket location or issue IDs. For a self-contained quick ticket use `/implement-spec <actual ticket path>`. For other inline plans keep the same thread or supply the original plan with the tickets.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the behavior the user, operator or caller can observe.

**Covers:** the deliverable and its source requirement IDs.

**Reference:** plan, revision, section and critical qualifier or decision source.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] <ID> <condition, action, pass result, failure case and evidence>

**Test boundary:** <public interface, evidence, user-confirmed or agent-selected>

**Implementation notes:** technical route, affected contracts, adjustable choices and fallback.

</local-ticket-template>

<issue-template>

## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## What to build

The behavior the user, operator or caller can observe.

**Covers:** the deliverable and its source requirement IDs.

**Reference:** plan, revision, section and critical qualifier or decision source.

## Acceptance criteria

- [ ] <ID> <condition, action, pass result, failure case and evidence>

**Test boundary:** <public interface, evidence, user-confirmed or agent-selected>

**Implementation notes:** technical route, affected contracts, adjustable choices and fallback.

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)".

</issue-template>

Keep the plan reference. Leave volatile source paths in the plan. A short attributed prototype snippet can convey a settled decision more precisely than prose.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
