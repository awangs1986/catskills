---
name: to-tickets
description: "Turn a technical plan, existing spec or conversation directly into independently verifiable tickets with acceptance checks and dependencies."
disable-model-invocation: true
---

# To Tickets

Break the agreement into independently verifiable tickets. You own the technical review. The user's only routine decision is whether the proposed ticket size works for publication.

Use the configured tracker and triage labels for publication. If missing, prepare the proposal and tell the user to run `/setup-matt-pocock-skills` before publication. A preview needs no setup.

## Process

### 1. Account for the whole agreement before drafting

Read the supplied execution plan directly. In a fresh session the complete plan alone is sufficient to draft tickets, even without the original chat or code. Its source anchors explain provenance. Do not demand access to them when the agreement is present. With no argument use the current discussion's plan path or inline plan and available original decisions. Never require or generate an intermediate spec, parent issue or user-story list. Existing specs, plain plans and conversations remain valid sources. A task spreadsheet or recent summary can omit a product. Recover genuinely missing content from accessible originals and relevant comments.

Check the change, base and status. Use completed or superseded plans and closed tickets only as history. Flag conflicts between the new goal and old tests or rules. Preserve continuing guarantees and ask about unresolved changes to binding behavior. Keep draft blockers with their affected IDs and outside ready work.

Read **every** deliverable and integration section before slicing. Combine local commitments and forbidden effects with applicable Shared IDs. Track each shared rule once and check it separately on exactly the paths it governs. Repair missing checks and flag conflicting scope. A check in one product cannot cover another. Older plans with global tables still work. Group by meaning regardless of headings, language or list format. A section may become several tickets, or related outcomes may share a demo.

Carry forward confirmed test boundaries, IDs, exact qualifications, negative cases, evidence and scope. Trace proposed steps and fallback probes to their IDs. Suggested order, modules, libraries and algorithms are adjustable. Require a specific technique only when explicitly binding. If the code supports a better route, explain it on the affected ticket. Reconfirm changes to behavior, scope, promised compatibility or explicit approvals.

Check what each cited source actually supports. A promise about one interface, such as an API error, leaves the corresponding user experience open unless agreed separately. If an entry cites a design choice, extends a limit beyond the quote or settles an open question, flag the discrepancy. Keep the supported part and put the disputed part outside ready criteria. Gaps in one entry do not block unrelated drafts.

Read the whole file for binding details outside the labelled requirements. For every prohibition, ask whether a worker could deliver the positive result while also causing that effect. If so, add a separate check proving its absence to each affected ticket, even if the source placed it under Excluded. Cite the section for a missing ID. Only postponed features stay outside the breakdown. Keep undecided behavior open.

Build a short checklist from the sources **before** generating tickets. Group by independently promised product or capability, plus any agreed interaction between them. Capture contracts, limits, negative cases and failure behavior as well as user stories. Reuse requirement IDs. Give unnumbered promises local IDs and split compound items into checkable parts (`R6.1`, `R6.2`) with their source section. Do this even for specs without a requirements list.

Apply explicit corrections to the affected items. An omission in a later summary does not cancel an earlier agreement. Keep explicit deferrals, exclusions and any user-requested subset visible with their basis. If a missing source or conflicting decision affects scope, show the gap and resolve only that point before publication. Flag a stale parent spec without editing it.

When repairing an existing breakdown, read the current tickets first. Reuse their references, preserve accepted work and propose only missing or changed criteria, tickets and affected dependencies. Avoid duplicates on retry.

### 2. Explore the codebase (optional)

When available, inspect relevant code and tests to check the base, use the project's glossary and respect applicable ADRs. With only a plan, use its recorded baseline, label it as supplied and keep unverified details provisional. Keep open choices out of acceptance checks. Identify exactly which work they block.

Use the source's exact observation. For example, one pending job per key does not imply exactly one delivery.

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice delivers a narrow, complete behavior through the layers it needs. The actor may be a person, a caller or an operator.
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Include preparation in the first slice that needs it. Separate it only when it delivers a checkable prerequisite.

</vertical-slice-rules>

When both a reusable product and its first consumer are deliverables, draft independently verifiable slices for each, then cover their integration. **Remove the first consumer. What would still prove the reusable product works?** Put the independent caller or fixture and the result it observes directly in the acceptance criterion. A successful consumer demo could still pass with that one consumer hard-coded. Apply this only to agreed capabilities. Keep related criteria together when they have a coherent demo.

Draft the direct prerequisites for each slice. A preferred sequence alone creates no dependency.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Review the draft against the original plan yourself

Reopen the full supplied plan or equivalent source after drafting. Review the complete set before showing it, after edits or regrouping, and once more against the final ticket bodies before publication. Fix mistakes and repeat the affected checks yourself.

1. **Design and coverage.** Walk the plan's stages, shared contracts, failure paths, compatibility, exclusions and open decisions. For each commitment and forbidden effect, find a specific check that would fail on every affected path if it were violated. A title, ID or successful integration alone proves nothing. Trace each ticket back to the plan to catch invented scope. Preserve binding design choices. Record justified changes to adjustable steps and any fallback probes on the affected ticket.
2. **Direct prerequisites.** For every proposed blocker, name the output the next slice needs. Remove the edge mentally. Could that slice still run and prove its result independently? If so, drop the edge. Keep real prerequisites such as a required interface or migration. Remove indirect duplicates (if 03 needs 02 and 02 needs 01, list only 02 on 03). Check for missing dependencies, cycles, invalid references and supposedly parallel slices that actually need each other's outputs. Repair the split or order and recompute blockers.
3. **Test boundaries.** For each result, choose the smallest public interface that can show both success and a meaningful failure. Reuse confirmed boundaries. Evaluate proposed ones against the plan and available code, dropping redundant ones and filling gaps yourself. For example, a client demo may hide a hard-coded service. Exercise the service through an independent caller. For a prohibited effect, observe its absence on every affected path. Record the boundary, evidence and whether it was user-confirmed or agent-selected. A plan-only draft can use the described interfaces and mark implementation details for verification in the repo.

### 5. Present one decision

Show the plan reference once and a compact, numbered proposal grouped by deliverable. Pair each ID with its observable check. Keep direct blockers in their column for information. Save technical reasoning, test boundary decisions and their provenance for the ticket bodies. Omit the review narrative, technical sign-off checklist and boundary appendix unless requested.

| Ticket | Deliverable and title | Blocked by | Requirement ID and observable check |
| --- | --- | --- | --- |
| 01 | <product and outcome> | <ticket numbers or none> | <ID> <condition and expected result> |

Show existing evidence, gaps and deferrals briefly when relevant. Keep unresolved items out of ready work. Only surface a genuine decision about behavior, scope, compatibility or an explicit approval rule that the sources cannot settle. Explain the consequence in plain words. Never ask the user to audit blockers, choose test boundaries or validate your technical review.

For a preview only, stop after the proposal. For publication, reuse explicit approval of an unchanged breakdown. Otherwise use the following question as the closing line in the user's language.

> Can I publish the tickets at this size?

Keep that question strictly about ticket size and publication. Never include dependencies, coverage or test boundaries in it, even as part of a combined question. A request to split or merge is feedback on size. Revise and repeat the review. Never infer permission to publish from silence or a size preference alone.

### 6. Publish the tickets to the configured tracker

Publish only the approved breakdown or approved corrections. Run the review in step 4 on the final bodies. Restore dropped clauses. If the reviewed breakdown materially changes, show the revision for approval first. Never treat approval as dropping an omitted requirement or as a waiver of a separate project rule. Retain existing ticket identifiers. Follow the tracker configured by `/setup-matt-pocock-skills`.

For each ticket, cite the plan location, change and relevant section or IDs. Include the substance of every applicable shared rule and its local check. For inline plans carry the necessary context into each ticket and identify the discussion. Include the user's exact short qualifier or a precise source anchor when easy to misread. Keep the ticket usable without the chat. Record why each direct blocker is necessary. Keep optional implementation hints separate from acceptance.

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`. Number a new set from `01` in dependency order (blockers first). On repair use unused numbers for additions. Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking / sub-issue relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Read back the saved files or issues. Compare their criteria, source references, blockers and test boundaries with the reviewed breakdown. Return the mapping with real ticket references and identify anything missing or unverified. On partial publication, retain existing references and reconcile only the gaps before claiming completion. When ready, give the human `/implement-spec <plan reference>` and the ticket location or issue IDs. For an inline plan keep the same thread or supply the original plan with the tickets.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the behavior the user, operator or caller can observe.

**Covers:** the deliverable and its source requirement IDs.

**Reference:** plan, section and critical qualifier or decision source.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] <ID> <condition, action, pass result, failure case and evidence>

**Test boundary:** <public interface, evidence, user-confirmed or agent-selected>

**Implementation notes:** optional route and fallback.

</local-ticket-template>

<issue-template>

## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## What to build

The behavior the user, operator or caller can observe.

**Covers:** the deliverable and its source requirement IDs.

**Reference:** plan, section and critical qualifier or decision source.

## Acceptance criteria

- [ ] <ID> <condition, action, pass result, failure case and evidence>

**Test boundary:** <public interface, evidence, user-confirmed or agent-selected>

**Implementation notes:** optional route and fallback.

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
