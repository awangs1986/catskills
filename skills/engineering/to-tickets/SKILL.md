---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Account for the whole agreement before drafting

Read the full source for the requested scope. Follow a supplied reference, or reopen the plan, spec and acceptance material identified in this discussion even when invoked without arguments. Include issue comments and earlier user decisions. A summary, task spreadsheet or recent example can omit a product. Recover truncated sections from the originals. Conversation alone is valid when that is the source.

Build a short checklist from the sources **before** generating tickets. Group by independently promised product or capability, plus any agreed interaction between them. Capture contracts, limits, negative cases and failure behavior as well as user stories. Reuse requirement IDs. Give unnumbered promises local IDs and split compound items into checkable parts (`R6.1`, `R6.2`) with their source section. Do this even for specs without a requirements list.

Apply explicit corrections to the affected items. An omission in a later summary does not cancel an earlier agreement. Keep explicit deferrals, exclusions and any user-requested subset visible with their basis. If a missing source or conflicting decision affects scope, show the gap and resolve only that point before publication. Flag a stale parent spec without editing it.

When repairing an existing breakdown, read the current tickets first. Reuse their references, preserve accepted work and propose only missing or changed criteria, tickets and affected dependencies. Avoid duplicates on retry.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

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

Show one compact, numbered proposal that doubles as the coverage map. Group by deliverable and use these columns. Pair each ID with its own observable result. Keep unrelated checks separate even inside one ticket. Use temporary labels for new tickets until the tracker assigns real IDs.

| Ticket | Deliverable and title | Blocked by | Requirement ID and observable check |
| --- | --- | --- | --- |
| 01 | <product and outcome> | <ticket numbers or none> | <ID> <condition and expected result> |

Account for already satisfied work with evidence and any remaining regression check. Show unresolved or deferred items separately with reasons. Never claim full coverage with missing, partial or unread requirements. Offer new assumptions as proposals outside the agreed criteria.

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown. Include coverage in that same review. Approval of an incomplete list does not drop unmentioned scope. If a correction changes the approved breakdown, show the revised plan for approval before publishing.

### 5. Publish the tickets to the configured tracker

Publish only the approved breakdown or approved corrections. Before writing, compare the final ticket bodies with the approved checks. Restore any dropped clauses. If an in-scope promise still lacks a check or evidence, show the gap and repair the proposal first. Retain existing ticket identifiers. Follow the tracker configured by `/setup-matt-pocock-skills`.

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`. Number a new set from `01` in dependency order (blockers first). On repair use unused numbers for additions. Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking / sub-issue relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Read back the saved files or issues. Compare their actual criteria and blockers with the approved breakdown. Return the mapping with real ticket references and identify anything missing or unverified. On partial publication, retain existing references and reconcile only the gaps before claiming completion.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the behavior the user, operator or caller can observe.

**Covers:** the deliverable and its source requirement IDs.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] <requirement ID> <condition, action and observable result>

</local-ticket-template>

<issue-template>

## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## What to build

The behavior the user, operator or caller can observe.

**Covers:** the deliverable and its source requirement IDs.

## Acceptance criteria

- [ ] <requirement ID> <condition, action and observable result>

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)".

</issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
