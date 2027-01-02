---
name: to-plan
description: "Write or revise a self-contained development plan. Prepare the feature list for ready local work and maintain an existing project index."
disable-model-invocation: true
---

# To Plan

Write **one self-contained Markdown plan**. Its active revision governs product design, engineering, scope and technical acceptance for this change. A fresh agent must be able to draft a feature list or tickets from the plan alone, without the chat, repository, story or an intermediate spec. The list is derived from the plan. Planning grants no permission to set up a tracker, publish, implement or release.

**A normal local save includes a companion list for ready work.** Apply step 7 after saving the plan. Naming a Markdown destination or limiting implementation files still includes the companion list.

## Find the governing plan

Check for a project. Read its root guidance and follow the index pointer if present. Otherwise check established catalogs such as `docs/plans/index.md`. Use explicit references first. Open only relevant originals, dependencies, decisions and earlier revisions. Verify scope, lifecycle and readiness. Identify any existing list or ticket workflow for this change. Siblings stay separate. Recency and index entries grant no authority.

Without a usable index, follow the task references, project conventions, root `plan.md` or matching `.scratch/<change>/plan.md`, even if ignored. Skip examples and templates. Ask only if remaining ambiguity changes the work. A standalone plan needs no repository, setup or inventory.

## 1. Recover the full agreement

Start with the user's original purpose. Read the original request, corrections, decisions, applicable project rules and prior plan. Use summaries to find originals. Preserve every promised product, outcome and interaction, even if later messages focus on just one. When a source is unavailable, retain what the supplied material establishes and mark the evidence gap.

| Input when present | Carry into the plan |
| --- | --- |
| Confirmed story | Reference, revision, original entries, context for short answers and passage-level corrections. Check the entire journey against them. Only a confirmed product revision changes the story. Keep missing confirmation open for the affected work only. Planning without a story is valid. |
| `match-story` handoff | Ready and blocked IDs with reasons, technical decisions and sources, preferences, delegated choices, proposals, outstanding risks and approval evidence. Preserve the original story. Never repeat the invitation to discuss technology. |
| `fresh-code` report | Report reference, revision and selected finding IDs. Resolve the selection to IDs and ask only if missing. Recheck each affected product, dependency, regression and control case (a nearby case that should still work). Account for resolved, obsolete and uncertain findings. Exclude unselected work. |

Resolve facts from available evidence and make routine engineering choices yourself. Correct a proposed design that conflicts with the agreement. If binding sources conflict, cite both, identify affected IDs and record the smallest missing decision. Ask only for a material choice reserved to the user or an explicit approval when due. Respect deferrals, avoid repeat questions and continue independent work.

## 2. Preserve identity, meaning and authority

Map each source entry to the outcomes, constraints, design guidance or gaps it establishes. Keep existing IDs and project conventions. Otherwise number sources from `SRC-01`, independently checkable obligations from `REQ-01` and distinct unresolved questions from `GAP-01`. Keep source, finding, requirement and ticket identifiers separate and linked. Never invent ticket numbers.

Split compound promises into linked obligations. Allow several sources per ID. Keep requirement IDs stable through corrections and status changes. Give a correction its own source and replace only the affected terms. Assign a new requirement ID only for a new obligation. Retire removed IDs with the reason and authority. Never reuse them.

| Kind | What to record |
| --- | --- |
| Commitment | Agreed product result or compatibility promise, with observable proof at the promised interface. |
| Forbidden effect | Explicitly prohibited action, protected object, applicable paths and exceptions. Show how to detect the effect and prove its absence on each path. |
| Binding decision | Required technical choice or approval rule, exact limits and evidence of compliance. For a required method, show how to distinguish it from another method with identical output. |
| Preference or delegated choice | Record which it is, the selected approach, trade-offs and what may vary. An illustration contributes only the point it explains. |
| Open | Unresolved fact or decision, affected IDs, what it actually blocks, what can proceed and how to resolve it. |
| Deferred | Work explicitly moved outside this delivery. Cite the decision, reason and return condition when known. |

**Only commitments, forbidden effects and binding decisions bind acceptance.** For each, include a minimal check, source ID or location and decisive original words or precise rule in the file. Quote only contiguous original text. Paraphrase without quotes when combining passages. Preserve who, where, when, limits, exceptions and duration. Could a compliant alternative fail the check? Move unsupported details to adjustable design or verification.

Discussion, commands in proposals and option lists alone cannot mandate a method or exclude alternatives. Code, tests and notes repeating one assumption provide no independent authority. Require a source for mandatory safeguards, tools, layouts and thresholds. Preserve an existing capability without inventing bans on alternatives. Keep session restrictions in execution guidance. Check only promised failure behavior. Omit incidental response details from checks. Omission, uncertainty, exclusion or deferral alone forbids nothing.

A **test boundary** is the public interface where the result and a meaningful failure can be observed. Record the execution environment separately. Default to no user-confirmed boundaries unless you can quote the exact instruction or approval. A story approval or proposed check alone is insufficient. Cite project mandates under their own IDs. Choose remaining checks yourself and label their origin. Make checks repeatable after integration. For file scope, compare the integrated revision with its base. Working tree status alone cannot show committed changes.

## 3. Design for this delivery and the next change

Trace the actor's journey through actions, responses, state changes, handoffs and final results. Include relevant alternatives, permissions, failure, recovery and continuity. Describe independent capabilities and their integration. Keep checks valid if an unverified neighboring feature is absent.

Inspect available instructions, glossary, architecture decision records (ADRs), callers, tests and commands. Distinguish observed facts from proposals. Missing code leaves the baseline unknown. Give the smallest lookup that could establish it. Keep assumed components and interactions out of commitments and ticket scope.

### Find the owner before choosing an approach

A **path** runs from an entry point to an observable effect. Its **owner** is the module responsible for the rule or state. Trace each affected operation forward and work back from the effect to who can decide or write it. Check even paths that never mention the owner.

For each **architecture invariant** required across changes, give its binding ID, source, purpose, scope, owner and exceptions. Apply it to every relevant path including new ones. When one owner must decide, give each path a check that exposes copied logic or an ignored decision even if outputs match. Allow compliant indirect paths. Existing drift sets no precedent.

Choose the simplest complete design that keeps fixes local. Extend small stable interfaces around related rules. Where practical, restrict direct access or reuse dependency checks. Justify separate paths by reuse limits and upkeep. Avoid speculative layers.

For each changed area, identify the entry point, owner and focused test by verified path or symbol. Label proposed locations. Trace contracts to readers, writers and callers. Separate likely edits from regression checks. Explain necessary cross-module changes, the outcomes to preserve, their sources and how to detect breakage. Flag conflicting historical tests.

When responsibilities, dependencies or state ownership change, include a focused Mermaid diagram with a stable anchor, baseline revision, node roles and arrow meanings. Distinguish observed, proposed and unverified paths. Link relevant nodes to the existing overview and decisions. Reference unchanged views. For lasting changes, give the decision status, authority, alternatives, consequences and any superseded decision. Show how to find the view and decision after delivery from the architecture index or a proposed pointer in existing project guidance. Plan authorized documentation updates alongside the change.

### Compare reuse and assess delivery risks

For substantial capabilities or consequential decisions, inspect in-repo options first. Research relevant mature open-source frameworks, libraries and reference implementations before recommending custom work when access permits. Check upstream docs, source, maintenance, platform and version fit, security, performance, licensing, attribution and integration, upgrade and replacement costs. Explain the choice against credible alternatives. For selected external work include URL, version or commit, license and notices, actual API or source location, reuse mode and constraints. Mark unverified claims. Skip irrelevant research for trivial edits. Install nothing and copy no implementation during planning.

Check maintainability, performance, resource use, security, privacy, data integrity, compatibility, accessibility, observability and recovery. Record only material risks by ID. Quality targets need authority. Missing targets alone create no obligations or blockers.

Before adding or extending safeguards, identify the obligation, credible risk or failure existing controls leave uncovered. Weigh legitimate use and recovery. Keep optional safeguards and their checks outside binding criteria.

- For a material risk, name the failure, likely impact, evidence for likelihood or uncertainty, signal, mitigation and fallback. A **probe** is the smallest investigation that could change the design. Schedule it before the work that depends on its result. Preserve independent progress.
- For a migration, mixed versions or hard-to-reverse rollout, give the applicable sequence, compatibility in both directions, post-release signals, when to halt and how to roll back or recover forward. Include flags only when useful. Respect existing release permissions.

## 4. Determine what the plan can govern

Keep a stable plan ID across revisions and moves. Use the project convention or an unused `PLAN-01` style ID. Give each distinct plan its own ID and revision starting at `r1`, including inline previews. Keep the story revision separate. On a material change advance the plan revision, preserve the full agreement and record the prior revision, before and after, source, reason, affected tickets and stale evidence by ID. Recheck consumers even when their files stay unchanged.

Record two independent fields. A preview describes the output format. It grants no approval.

- **Lifecycle** describes the revision. Use `active` for the current working agreement, `draft` for a proposal awaiting adoption, `superseded` for a replaced revision and `delivered` for a fully delivered change. A draft never displaces the active plan automatically. Preserve existing approval rules without adding a new gate.
- **Readiness** describes remaining agreed work. Use `all` if every remaining outcome and interaction can be planned for delivery, `partial` if some stand alone and some are blocked, `none` if nothing remains actionable. Put each ID in exactly one group, ready, blocked with reason or satisfied with evidence. Keep checks for preserving satisfied behavior with the affected change. A known build dependency affects order. An unresolved decision can block readiness.

Omitting a promise from this ticket batch or postponing a decision leaves the promise in scope. Keep it blocked if unresolved. Only explicit scope changes move work to Deferred or retire it. Reconstruct this distinction from the original agreement even without a readiness label.

Read legacy `Status: active / partial / draft` as the old readiness signals `all / partial / none` respectively. Check which revision governs separately using scope, delivery and replacement evidence. Reconcile conflicting labels against the actual obligations. Historical revisions cannot authorize new tickets.

State the resulting scope for a list or tickets. Only ready outcomes of the active revision can advance. With partial readiness, identify the independent subset. Mark draft revisions for review only and delivered or superseded revisions as history, regardless of readiness. Honor existing approval rules and reuse applicable approvals.

## 5. Write the handoff

Use the project's document language, otherwise the user's. Write facts once. Include the substance of each obligation in the plan even when linking to originals. Both formats must let a fresh agent recover scope, authority, readiness, design, verification and ticket guidance.

**Local edit.** Use a title and four short lines for one ready change inside one known module. Use the longer format for shared impact, changes to contracts, dependencies or ownership, migrations or material release risks. Combine plan ID, revision, scope and states on line one, sourced IDs and observable change on line two, owner, edit and preserved behavior on line three, and check, ticket guidance and audit on line four. Include any mandated boundary and its source. Expand if material facts would be lost. Run the same audit.

**Other changes.** Adapt this outline, omitting irrelevant sections. Repeat the deliverable section for each independent product and agreed interaction. Define shared rules once and attach the ID and a local check to each affected path.

```md
# <change>
Plan ID: <stable ID> | Plan revision: <revision> | Scope: <original purpose, delivery and code base>
Related plans: <relationship, plan ID and revision, link, relevant output or decision>
Lifecycle: <draft / active / superseded / delivered> | Readiness: <all / partial / none>
Ready: <IDs> | Blocked: <IDs, reasons and resolution> | Satisfied: <IDs and evidence>
Sources and revisions: <references, corrections, prior decisions, approvals and changes>
Test boundaries: <user-confirmed with exact source or none, project rules, proposed checks>

## Shared
<terms, contracts, binding IDs, applicable paths, decisions and diagram pointers>

## <deliverable or interaction>
Product: <actor, journey, exceptions and outcome>
Current behavior: <observations, evidence limits and first lookup>
Requirements: <ID, binding kind, precise source basis, condition and action → result or absence, evidence>
Design by ID: <chosen approach, owner, interfaces, flow, adjustable details, reuse and trade-offs>
Impact and checks: <edits, consumers, preserved results, boundary, setup, commands and working directory or manual steps, failure signal and evidence>
Architecture, risks and rollout: <applicable diagram, probes, mitigations and recovery>

## Ticket guidance
<slice, binding IDs, direct prerequisite outputs, independent demonstration and regression checks>
<open questions, affected IDs, resolution conditions, deferrals, retirements and accepted work>

## Coverage
<index when needed and audit summary>
```

Keep blocked and deferred work out of ready ticket acceptance. Give the first viable end-to-end slice, remaining results, integrations and safe parallel work. Connect each to affected design, diagram and checks. Name existing tickets to revise or preserve. Only a required output creates a prerequisite. Suggested order, modules, verification techniques and regression checks alone create no tickets. Leave ticket count and size to the ticket writer. Distinguish proposed checks from observed results.

**Coverage index.** For multiple deliverables, shared obligations, partial readiness or revisions spanning tickets, include a compact index. Use references to existing sections. Map every obligation, including blocked items. Support multiple sources per ID and multiple IDs per source.

`Source(s) → stable ID → design section → check(s) by path → ticket guidance or disposition with reason`

## 6. Audit and report

Before returning either format, repair gaps and recheck the affected entries.

1. **Coverage.** Compare the original scope with the plan in both directions, including corrections, interactions, exceptions, exclusions and approvals. Account for each obligation and identify unsupported additions.
2. **Authority and meaning.** Verify quotes against originals, approval scope, ID continuity and every mandatory threshold. A compliant alternative must pass and a plausible violation must fail. Check public behavior directly in the proposed verification. A code diff alone cannot prove it.
3. **Engineering.** Revisit the original purpose, evidence for reuse and material risks. Trace a plausible correction in the owner. Which paths would keep the old rule? Address unintended duplication without scheduling hypothetical work.
4. **Plan alone.** Set the conversation aside. Recover the design, applicable constraints, deliverables, dependencies and independent proof from this file. Resolve contradictions between the header, index and actual work.

End with one visible **coverage audit**. Summarize ready, blocked and satisfied outcomes by ID or count, with deferred and retired items separate. Report unmapped obligations and unsupported acceptance clauses. Count each outcome once, even with several paths. For a local edit, append the covered ID and any gaps to the check line. Identify gaps by ID or source and explain their impact. Mark unverifiable coverage unknown. Never infer completeness from matching totals or claim unperformed checks.

## 7. Save and hand off

For a preview, inline output or read-only workspace, return the plan without writing. Otherwise save the plan first at the requested path, matching original, project convention or `.scratch/<change>/plan.md`, in that order. Read before writing. Protect active revisions from draft overwrites. Honor explicit file limits.

**Choose one handoff, first match wins.** Never migrate or duplicate live records.

1. Skip the list and execution offer for drafts, historical revisions, no ready work or an explicit limit to the plan alone.
2. Keep the ticket route for requested ticket workflows, mandatory ticket tracking or active tickets covering this change. A configured tracker alone does not select it.
3. Otherwise, invoke the "to-list" skill once with the complete saved plan, revision, independent ready IDs and matching list path. Use the existing or configured path, otherwise `feature_list.json` beside the plan. Preserve valid evidence by stable ID. Planned edits alone do not invalidate proof of unchanged behavior.

For the list route, verify the saved revision and ready scope against the actual JSON. If the skill is missing or the update fails, keep the plan, protect prior results and report both revisions or the missing file. Suggest `/to-list <plan path>` for recovery. Never offer execution of a stale list.

**Index.** No index is required. Creation, backfill and root pointers belong to `/setup-cat-skills`. With an existing index and write authority, re-read it and merge only this plan's changes by stable ID and verified path. Keep its format and human notes. Refresh purpose, revision, lifecycle, readiness and relative links to the story, diagram, ADRs and applicable list or tickets. Flag stale references. Record supported parent, required dependency output, extension, split or replacement. Append each transition once with before, after, reason and source. Adjust known counts, flag uncertain totals and skip unchanged writes.

Verify saved links. Report paths, revision, lifecycle, readiness and incomplete updates. A failed index update leaves the saved plan usable. For a verified current list, offer `/implement-spec <list path>`. For ticket work, offer `/to-tickets <plan path>` when ready tickets need preparation or correction. The user starts execution.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
