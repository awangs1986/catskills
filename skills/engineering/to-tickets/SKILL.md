---
name: to-tickets
description: "Turn a technical plan, existing spec or conversation directly into independently verifiable tickets with acceptance checks and dependencies."
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

Use the configured tracker and triage labels for publication. If missing, prepare the proposal and tell the user to run `/setup-matt-pocock-skills` before publication. A preview needs no setup.

## Process

### 1. Account for the whole agreement before drafting

Read the supplied execution plan directly. In a fresh session the complete plan alone is sufficient to draft tickets, even without the original chat or code. Its source anchors explain provenance. Do not demand access to them when the agreement is present. With no argument use the current discussion's plan path or inline plan and available original decisions. Never require or generate an intermediate spec, parent issue or user-story list. Existing specs, plain plans and conversations remain valid sources. A task spreadsheet or recent summary can omit a product. Recover genuinely missing content from accessible originals and relevant comments.

Check the change, base and status. Use completed or superseded plans and closed tickets only as history. Flag conflicts between the new goal and old tests or rules. Preserve continuing guarantees and ask about unresolved changes to binding behavior. Keep draft blockers with their affected IDs and outside ready work.

For a technical plan, combine **Commitments** and **Forbidden effects** into one checklist. Copy confirmed test boundaries as already agreed. Keep IDs, exact qualifications, negative cases, evidence and scope. Trace proposed steps and fallback probes to those IDs. Suggested order, modules, libraries and algorithms are adjustable. Require a specific technique only when explicitly binding. If the code supports a better route, explain it on the affected ticket. Reconfirm changes to behavior, scope, promised compatibility or explicit approvals.

Check what each cited source actually supports. If a row calls itself a design choice, extends a limit beyond the quote or settles an open question, flag the discrepancy. Keep the supported part and put the disputed part outside ready criteria. A plan's wording cannot turn a suggestion into user approval. Gaps in one row do not block unrelated drafts.

Read the whole file for binding details outside the tables. For every prohibition, ask whether a worker could deliver the positive result while also causing that effect. If so, add a separate check proving its absence to each affected ticket, even if the source placed it under Excluded. Cite the section for a missing ID. Only postponed features stay outside the breakdown. Keep undecided behavior open.

Build a short checklist from the sources **before** generating tickets. Group by independently promised product or capability, plus any agreed interaction between them. Capture contracts, limits, negative cases and failure behavior as well as user stories. Reuse requirement IDs. Give unnumbered promises local IDs and split compound items into checkable parts (`R6.1`, `R6.2`) with their source section. Do this even for specs without a requirements list.

Apply explicit corrections to the affected items. An omission in a later summary does not cancel an earlier agreement. Keep explicit deferrals, exclusions and any user-requested subset visible with their basis. If a missing source or conflicting decision affects scope, show the gap and resolve only that point before publication. Flag a stale parent spec without editing it.

When repairing an existing breakdown, read the current tickets first. Reuse their references, preserve accepted work and propose only missing or changed criteria, tickets and affected dependencies. Avoid duplicates on retry.

### 2. Explore the codebase (optional)

When available, inspect relevant code and tests to check the base, use the project's glossary and respect applicable ADRs. With only a plan, use its recorded baseline, label it as supplied and keep unverified details provisional. Keep open choices out of acceptance checks. Identify exactly which work they block.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice delivers a narrow, complete behavior through the layers it needs. The actor may be a person, a caller or an operator.
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

</vertical-slice-rules>

When both a reusable product and its first consumer are deliverables, draft independently verifiable slices for each, then cover their integration. **Remove the first consumer. What would still prove the reusable product works?** Use another caller or a small fixture at its public boundary. A successful consumer demo could still pass with that one consumer hard-coded. Apply this only to agreed capabilities. Keep related criteria together when they have a coherent demo.

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Check coverage, then request approval

Start from the original checklist. For each in-scope item find the ticket and specific acceptance criterion that would fail if the promise were broken. A name in a title, dependency, integration demo or generic "supports X" earns no credit on its own. Check each clause, even when several share an ID. If a ticket covers unrelated outcomes with one vague check, strengthen its criteria or split it. Reverse the check to catch invented work. Repair omissions yourself before presenting the plan and repeat after any split, merge or scope change.

Show one compact, numbered proposal that doubles as the coverage map. Group by deliverable and use these columns. Pair each ID with its own observable result. Keep unrelated checks separate even inside one ticket. Use temporary labels for new tickets until the tracker assigns real IDs. Include the plan reference and any proposed public test boundaries in this review. Obtain explicit agreement on unconfirmed boundaries for TDD, reusing previous confirmations.

Use the source's exact observation. For example, "one pending job per key" cannot justify a check for exactly one delivery. In a proposal, keep the plan reference, shared assumptions and confirmations once outside the table. Put any essential implementation hint beside the affected ID, labelled as adjustable. Save full ticket bodies for an approved publication or a requested draft.

| Ticket | Deliverable and title | Blocked by | Requirement ID and observable check |
| --- | --- | --- | --- |
| 01 | <product and outcome> | <ticket numbers or none> | <ID> <condition and expected result> |

Under the table, identify any confirmed test boundaries once. Ask only about proposed boundaries. Before requesting approval, check the forbidden-effect IDs against every listed path. A line saying the worker need not implement an effect cannot prove it never happens.

Account for already satisfied work with evidence and any remaining regression check. Show unresolved or deferred items separately with reasons. Never claim full coverage with missing, partial or unread requirements. Offer new assumptions as proposals outside the agreed criteria.

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown. Include coverage in that same review. Approval of an incomplete list does not drop unmentioned scope. If a correction changes the approved breakdown, show the revised plan for approval before publishing.

### 5. Publish the tickets to the configured tracker

Publish only the approved breakdown or approved corrections. Before writing, compare the final ticket bodies with the approved checks. Restore any dropped clauses. If an in-scope promise still lacks a check or evidence, show the gap and repair the proposal first. Retain existing ticket identifiers. Follow the tracker configured by `/setup-matt-pocock-skills`.

For each ticket, cite the plan location, change and relevant section or IDs. For inline plans carry the necessary context into each ticket and identify the discussion. Include the user's exact short qualifier or a precise source anchor when easy to misread. Keep the ticket usable without the chat. Carry confirmed test boundaries and useful implementation hints separately. List only prerequisites that genuinely prevent delivery.

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`. Number a new set from `01` in dependency order (blockers first). On repair use unused numbers for additions. Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking / sub-issue relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Read back the saved files or issues. Compare their criteria, source references and blockers with the approved breakdown. Return the mapping with real ticket references and identify anything missing or unverified. On partial publication, retain existing references and reconcile only the gaps before claiming completion. When ready, give the human `/implement-spec <plan reference>` and the ticket location or issue IDs. For an inline plan keep the same thread or supply the original plan with the tickets.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the behavior the user, operator or caller can observe.

**Covers:** the deliverable and its source requirement IDs.

**Reference:** plan, section and critical qualifier or decision source.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] <ID> <condition, action, pass result, failure case and evidence>

**Implementation notes:** optional route and fallback. Identify confirmed test boundaries separately.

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

**Implementation notes:** optional route and fallback. Identify confirmed test boundaries separately.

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
