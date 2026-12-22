---
name: to-plan
description: "Turn an agreed change and current code into one technical execution plan with acceptance checks for direct ticket creation."
disable-model-invocation: true
---

# To Plan

Write one self-contained Markdown execution plan for this change. **A fresh agent must be able to draft tickets from this file alone**, without the chat, repository or external documents. Go directly from the discussion and code to the plan. Skip intermediate specs, tracker setup, ticket creation and implementation.

## 1. Account for the agreement before designing

Read the original request, decisions, corrections and relevant linked material. Treat summaries as indexes. A later focus on one product leaves the others in scope unless the user changed that decision.

For story-led work, read the original user entries, their context and passage-level corrections. Check the supplied revision against its confirmation. Keep an unconfirmed change or missing source open for the affected scope. An earlier narrative about the current product cannot establish intended behavior. Preserve the confirmed story reference and revision in the header. Leave the story unchanged.

Honor a `match-story` handoff. Plan each ready outcome and retain every blocked product and interaction under Open with its IDs, reason and affected scope. Check the source for omissions, even when the handoff mentions only one product. Include the accepted facts and checks in the plan itself.

Use any optional technical discussion supplied with the handoff. Carry explicitly binding technical decisions into Commitments with their sources and affected story IDs. Keep preferences and proposals adjustable. Choose delegated or unspecified details yourself. Do not repeat the invitation or require that discussion. Check the route for coherence, feasibility, verifiability and consistency with the confirmed story. Resolve conflicts by revising the route. If binding requirements conflict, name the affected IDs in Open and keep independent work moving. Only an explicitly confirmed product revision changes the story.

For a `fresh-code` report, carry only the user-selected findings into scope. Resolve an explicit filter to IDs. If selection is missing, ask which outcomes to plan. Recheck each selected ID against current behavior and preserve its evidence, affected products, regression and control cases. Keep unresolved claims in Open and proposed fixes adjustable. Account for stale or already resolved IDs explicitly.

Privately list each promised product, capability and interaction. Record the source, duration, affected paths and any consequential reason for each decision. Classify each once. Only agreed decisions and applicable rules create requirements. Use an illustration only to interpret the point it supports. Trace each binding detail to the current agreement. Never import incidental details from an analogy, sample plan, prior project or unaccepted suggestion.

- **Commitments** include required results, compatibility, limits and binding technical choices.
- **Forbidden effects** are outcomes that must never occur during use. They need evidence on every affected path.
- **Deferred work** names features explicitly postponed and why.
- **Open** identifies undecided behavior and exactly what it blocks.

Assign an ID to every independently testable promise, even when the source has no number. Preserve existing IDs across revisions. Split compound clauses into distinct IDs under their parent and merge duplicates. Preserve exact qualifiers when safe. Use quotation marks only for contiguous source text. Cite corrections separately or paraphrase the final decision.

**Ready to design when** each deliverable and interaction has a section assigned and every decision, rejection, exception and approval is accounted for. Check earlier turns for omissions. Recover missing sources when available. Mark unresolved gaps against the affected work and continue with independent parts. Keep this inventory private.

## 2. Ground each outcome in the code

Read the relevant project instructions, glossary, ADRs, implementation, tests and check commands. Trace actual callers through state changes to observable results. Record what works now, what must change and what proves the difference. Mark proposed starting points in a new project and unknowns in partial excerpts.

Compare the change with earlier plans and tests. Shipped or superseded plans are historical even if still labelled active. Explain conflicts with old tests, preserve continuing guarantees and respect explicit approvals. Surface uncertain rules before relying on them.

**Ready to write when** each outcome has a current or proposed starting point, an observable check and the facts needed to interpret it. Choose a concrete route and explain the main trade-off. Resolve reversible details yourself. If plausible alternatives change visible behavior beyond the agreement, record the difference in Open. A constraint alone does not specify how to handle every case outside it.

## 3. Write one section per deliverable

Group by the result a user or caller can verify. Give each independently promised result and interaction its own section. Preserve the actual scope even when it differs from the structure of earlier plans. A small change may need just one section. Ticket count is decided later.

Keep each outcome beside its code context, contracts, proposed route, dependencies and proof. Define each cross-cutting rule once in Shared. List exactly which commitment IDs it governs. Attach the local check to those IDs only.

Keep each promise at the interface where it was made. Apply it elsewhere only when the agreement supports that extension. Record any unresolved product decision in Open.

Keep every essential definition and decision in this file. A path or external reference helps later verification but cannot replace the underlying facts.

Use the following shape in the project's document language, otherwise the user's. Repeat the deliverable section as needed. Omit empty optional fields. Aim for one short line per fact, around 40 words per check and 100 words of surrounding context per section. Expand only to preserve decisive details.

```md
# <change>
Scope: <release or change> | Base: <branch, revision or observed state>
Status: <active or draft> | Expires: <delivery or supersession, then historical>
Story: <path or original inline reference, confirmed revision and any pending scope, omit if absent>
Outcome: <who benefits from each deliverable and how they interact>
Confirmed test boundaries: <explicit approvals and sources, or none recorded>
Proposed test boundaries: <additional public interfaces only if needed for proof>

## Shared
<common terms and commands>
- <ID> <shared commitment or forbidden effect> | <source and duration> | Applies to <commitment IDs>

## <deliverable or interaction>
Outcome: <IDs, actor and result in one line>
Current code: <entry point, present behavior, relevant tests and gaps>

**Commitments**

- <ID> <binding result and source, or shared ID> | <caller and setup → expected observation, failure signal and evidence>

**Forbidden effects**

- <ID> <prohibition and source, or shared ID> | <local path → observation that proves absence, failure signal>

Proposed implementation: <first end-to-end path, then stages by ID, contracts, state changes, errors and key trade-off>
Dependencies: <ID needs ID for a named output, or independent>
Verification: <group IDs by public boundary, fixture, command and working directory or manual steps>
Fallback: <assumption → first probe → alternative, safe retry or rollback when relevant>
Deferred work: <omitted feature and source>
Open: <decision → IDs blocked and what can proceed>
```

Write each check once beside its ID. Keep prohibitions under Forbidden effects only. Verification adds only how to run the checks. State any duration that differs from the plan's scope. Identify missing evidence and separate planned checks from actual results.

When independent use is promised, give it its own ID and a check that exercises it independently. For a shared restriction, cite its ID on every affected path and specify how to observe compliance and detect a violation there.

**A section is complete when** each promised actor in its outcome has a numbered check, and the section plus Shared identifies direct prerequisites, adjustable choices and what needs renewed agreement. Distinguish convenient order from real dependencies. Mark unknown commands, evidence and approvals as unknown.

## 4. Check the handoff

Compare the plan with the original agreement in both directions. Check every quote verbatim. Revisit every limit, "only", "never", "keep" and approval. Account for each in the right section. Could a different implementation satisfy the agreement but fail a check? Narrow that check. Keep optional mechanisms in the proposed route. Remove any acceptance condition supported only by incidental details in an illustration.

Then use only the draft. Recover each deliverable, integration, restriction, open decision and real blocker. Match each shared rule's declared paths to its local checks in both directions. Check that a plausible violation of each promise would fail its acceptance check. Repair any gaps. Finally, trim repeated facts, commands and explanations. Preserve every ID, qualifier and path-specific observation. Keep this review private.

**Ready to hand off when** all in-scope outcomes have evidence criteria and the first path is actionable. Mark a draft if scope or the first viable path is blocked. The plan expires with this change and stays out of standing project rules.

Use the requested destination, the project's plan convention or `.scratch/<change>/plan.md`, in that order. Read existing content first. Preserve unrelated work and prior releases with a distinct change slug if needed. For a saved plan, report its path and suggest `/to-tickets <plan reference>` when ready. Leave invocation to the user. For a preview or read-only workspace, return just the Markdown document, with no conversational text or closing marker.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
