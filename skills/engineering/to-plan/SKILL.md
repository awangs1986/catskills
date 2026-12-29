---
name: to-plan
description: "Write or revise the authoritative development plan. Connect agreed outcomes to architecture decisions, regression checks and ticket guidance a fresh agent can use."
disable-model-invocation: true
---

# To Plan

Write **one self-contained Markdown plan**. Its active revision governs product design, engineering, ticket scope and technical acceptance for this change. A fresh agent must be able to draft faithful tickets from the file alone, without the chat, repository, story or any intermediate spec.

## 1. Establish what governs

Read the original request, decisions, corrections, applicable project rules and relevant current code. Include every promised deliverable and interaction, even if the last exchange focused on just one. Use summaries to locate decisions. When an original is unavailable, preserve what the supplied material actually establishes and label the gap.

- **Story-led work.** Use the confirmed original entries, revision, contextual answers and passage-level corrections as the authority on product intent. Record the reference. Compare the entire intended journey with the design. Current behavior, older narratives and implementation choices cannot change that intent. Keep a missing or unconfirmed revision open only for affected work. Planning without a story remains valid.
- **Technical discussion.** Use `match-story` results when supplied. Carry every ready and blocked ID and reason forward. Do not repeat the invitation. Discussing, preferring or delegating a method does not mandate it. Check approval claims against the available sources. Only a confirmed product revision changes the story. Leave the original intact.
- **Review findings.** From a `fresh-code` report resolve the user's selection to IDs. Ask which to plan only if missing. Recheck each selected finding, affected product, dependency, regression and control against current behavior. Account explicitly for resolved, obsolete or uncertain findings. Other findings remain outside scope.

Use the current agreement and applicable rules to resolve conflicts. Correct an incompatible proposed route. If two binding decisions genuinely conflict, show both sources, the affected IDs and the smallest decision needed in Open. Plan independent work. No new approval ceremony, tracker setup, ticket publication or implementation.

## 2. Preserve meaning before designing

Before choosing a route, map every source entry to the outcome, constraint or gap it actually establishes. Give each independently checkable promise, prohibition, binding decision and gap a stable ID. On revision, **keep each existing requirement ID when its terms change**. The correcting message is the new source for that ID. Keep source, requirement and ticket IDs distinct wherever those roles already exist. Assign a new requirement ID only to a new obligation. Record a removed ID as retired with its reason. Never reuse it. Split compound entries into linked parts. Preserve who, when, where, exceptions, limits and duration. A correction replaces only its target. A later omission never cancels a promise.

Keep the following distinctions visible in the plan. Use the project's language. Write each fact once, beside the work it governs or in Shared with links to affected IDs.

| Kind | Effect on the plan and tickets |
| --- | --- |
| Commitment | Agreed product result or compatibility promise. Give it an observable acceptance check. |
| Forbidden effect | An explicit rule that something must not occur. Specify the evidence of absence on every applicable path. |
| Binding decision | A required technical choice or approval rule. Cite exactly what makes it mandatory and its limits. |
| Preference | Record the user's preference and its trade-off in the design. Alternatives remain valid. |
| Illustration | Keep only the point it explains. Incidental details create no work, constraints or checks. |
| Delegated choice | Make a concrete engineering choice, explain why and label it adjustable within the delegation. |
| Deferred | Explicitly postponed work. Preserve its reason and return condition when known. |
| Open | An unresolved fact or decision. Name affected IDs, what would resolve it and what can proceed. |

**Give each binding clause a source and a minimal check.** Include the source ID or location and the decisive original words or precise rule in this file. Quote only contiguous original text. Cite a correction separately. Paraphrase without quotes if a decision spans passages. Could the source still be true while any part of the check fails? Move that part to design verification. Never attach extra behavior to a valid requirement ID.

For a prohibition preserve the exact action, protected object, affected paths and exceptions. Require absence of that effect only. A stricter technical safeguard can be a good implementation, but it stays adjustable. For a positive outcome, separate the required result from proposed controls, layout details and failure responses.

Read statements in context. Even imperative wording inside a suggested implementation stays a suggestion. Permission to choose among methods does not make the list exhaustive unless explicitly restricted. A suggested check cannot establish a missing product rule. Record the chosen design and its rationale separately, clearly marked adjustable.

An open, postponed or excluded capability is **never by itself a prohibition**. A prohibition needs independent evidence. Keep product obligations separate from proposed engineering safeguards and experimental targets. Proposed test procedures, values, formats, thresholds and tools cannot become acceptance requirements without their own authority.

**Default to no user-confirmed test boundaries.** Override this only when you can quote the user's instruction or approval specifying where to test. A confirmed story or a list of verification steps alone cannot establish approval of a test boundary. Preserve supplied checks and their origin. Select suitable methods yourself without asking the user. Honor project-mandated checks under their own rule IDs.

## 3. Design the product and the implementation together

Trace the entire experience from the actor's starting situation through each action, system response, state change and handoff to the final observable result. Account for relevant alternatives, interruptions, failure and recovery, permissions, continuity and constraints. Place each promise at the interface where it was made. Do not infer behavior at another interface. Describe the integrated result as well as each independent outcome.

Inspect accessible instructions, glossary, ADRs, actual callers, code, existing checks and test commands. Identify current behavior, relevant locations, gaps, prior guarantees and conflicts with historical tests. Distinguish observed facts from proposals. When code is unavailable, keep the baseline unknown. An empty workspace does not establish an empty product. Treat unverified adjacent features and coupling as hypotheses only. Describe the smallest lookup that would settle each consequential uncertainty. Leave assumptions out of agreed behavior, ticket scope and acceptance.

### Find the owner before choosing a route

Start from each operation the change introduces or alters. Follow its entry points to the result, then trace who can authorize that result or write the state. Find the governing decisions by responsibility, even when the owner's files stay untouched. Searching only for callers of the owner misses paths that bypass it.

For each **architecture invariant** (a property the project requires across changes), record its source, purpose, scope, owner and exceptions under its binding ID. Apply it to every path performing the governed operation, including new entry points. When a rule reserves a decision to one owner, give each path a check that would expose a copy or an ignored decision even if today's outputs match. Allow indirect routes that preserve the obligation. Treat existing deviations as findings and keep exceptions within their stated scope.

Prefer extending a suitable public interface over copying its rule. Where practical, keep the underlying operation private or use existing dependency checks. For a separate path explain where reuse falls short, what would have to stay in sync and why the trade-off is justified. Past implementation choices alone cannot bind future work. Apply the project's existing approval rules to replacements and preserve the link to the original decision.

When responsibilities, dependencies or state ownership change, include a focused Mermaid diagram in the plan. Give the view a stable anchor, label the baseline revision, node responsibilities and arrow meanings, and distinguish observed, proposed and unverified paths. Link the affected nodes to the project's architecture overview and effective decisions where available. Reuse an unchanged view by reference.

For a lasting change, specify how the project's existing architecture index will lead from that responsibility to the current diagram and accepted decision after delivery. If no index exists, propose a minimal pointer where future agents already look. Carry authorized documentation updates with the affected work. Planning writes only the plan.

### Prefer proven implementations over reinventing them

For substantial new capabilities or consequential technical decisions, investigate relevant mature open-source frameworks, libraries, projects and reference implementations before proposing a custom implementation. Start with reusable code and dependencies already in the repository. Research external options independently when access is available. Read upstream documentation, source, licenses and relevant release or maintenance evidence, not just project names, popularity, generated summaries or memory. Compare credible options against the actual story and project: platform and version compatibility, maturity and maintenance, security, performance, licensing and attribution, integration cost, dependency footprint and future upgrade or replacement cost.

Prefer an established supported API, library or framework when it fits. Reuse a compatible implementation with its required notices, or cite a proven project as a design reference when direct reuse is unsuitable. Explain why the chosen route is better than material alternatives, including a small in-repo implementation if appropriate. Do not add a dependency merely to satisfy this preference. For selected external work, record the upstream URL, relevant version or commit, applicable license, the specific API/module or reference path, intended mode of reuse and known integration constraints. Separate verified facts from assumptions. If verification is unavailable, name the gap and a targeted probe; never invent a library capability, license or tested integration. Do not require unrelated research for a trivial change or install dependencies or copy code as part of planning.

### Design for the next iteration

Group logic that changes together under a clear owner. Separate independently changing responsibilities behind small stable interfaces. Keep state ownership and dependency direction explicit. Weigh the benefit of local fixes against complexity, performance, delivery risk and maintenance cost.

For each distinct area of change, group related requirement IDs and give the next agent a short route through the code:

- **Start here.** Identify the entry point, the module that owns the behavior or state, and the relevant test. Give verified paths or symbols and explain what each contributes. Label proposed locations. If the code is unavailable, give a targeted lookup and say what would confirm the owner.
- **Change and preserve.** State what changes locally. Name the relevant existing result to protect and cite its source. Preserve the behavior without freezing its implementation. Trace shared contracts to affected callers, state readers and writers. Separate expected edits from consumers that only need checking. Explain unavoidable cross-module changes, including compatibility, migration, failure handling and rollout where relevant.
- **Check both sides.** Pair the changed result with a focused check. For each relevant regression risk, cite the agreed outcome or observed baseline and a check that would expose breakage. Include integration checks for changed contracts. Put an unknown baseline in a conditional probe with a way to establish it.

Keep this proportional. For a small edit inside a sound existing boundary, combine the owner, edit, check and ticket guidance in one line. Avoid brittle shortcuts, speculative features, unnecessary layers, blanket rewrites and repository inventories. Describe the essential contract and data flow in the plan so a fresh agent can reason without the old chat. Describe likely edits and check-only areas as expectations. Only a binding source can forbid touching a file, require a particular diff or mandate a specific implementation.

Module layout, dependencies, likely follow-ups and agent-selected checks remain design guidance unless independently required by the agreement or project rules. Keep them out of binding acceptance. Never truncate a material decision to meet a length target.

## 4. Produce the execution plan

Use the project's document language, otherwise the user's. Every plan, including an inline preview, needs its own revision distinct from the story revision. Start at `r1` unless the project uses another convention. Advance the revision on a material change. Keep status, ready IDs and blockers explicit.

Write each fact once. Use the smallest format that preserves all material decisions.

**One small change with a known owner and no shared impact:** skip the full template. Use a title and four short lines for revision and readiness, sourced requirement IDs with the observable change and preserved result, the local edit and its owner, and verification with ticket guidance. Combine related facts. Include the source of any required test boundary. Proceed to the audit.

**Other changes:** adapt the template below and omit empty fields. When only the request is available, scope binding checks to the stated inputs, actions and results. A check must still make sense if a hypothetical neighboring feature is absent. Put unverified interactions only in conditional probes. Repeat the deliverable section for each independent product or interaction. Use Shared only for facts that apply across sections. Put the scope and binding requirements before implementation details. Write each acceptance check once and refer to its ID elsewhere.

```md
# <change>
Plan revision: <r1 or next revision> | Scope: <change, base and observed state>
Status: <active, partial or draft> | Ready: <IDs> | Blocked: <IDs and reason> | Expires: <delivery or supersession>
Supersedes: <prior revision | existing requirement ID | before → after and source of correction | affected tickets and evidence, if applicable>
Sources: <confirmed story reference and revision when present, decisions, rules and pending changes>
Product design: <agreed purpose, people, end-to-end journey, interactions and success>
Technical design: <binding decision IDs, then adjustable route, responsibilities, interfaces, data ownership and flow, trade-offs>
Reuse and architecture rationale: <relevant alternatives, selected source/version/license/use and reasons for key boundaries>
Architecture changes: <decision IDs, overview and decision links, focused diagram with anchor and affected nodes when structure changes>
User-confirmed test boundaries: <none recorded unless each has the user's exact approval, source and boundary>
Proposed verification: <supplied ideas and agent-selected methods, attributed separately>

## Shared
<definitions, common contracts and verification commands with their status>
- <ID, binding kind, source and precise obligation> | Applies to <IDs and paths> | <minimal observable check per path>

## <deliverable or interaction>
Agreed behavior: <actor, starting state, actions, observable responses, outcomes and relevant exceptions>
Current code: <existing behavior, locations, tests, gaps and evidence limits>

### Binding requirements
- <stable requirement ID, Commitment / Forbidden effect / Binding decision> | <source ID and decisive text> | <minimal acceptance check, condition and action → required result or absence>

### Design within those requirements
<by ID, selected approach, components, contracts, state transitions, errors and compatibility>
Change impact: <IDs | entry point and owner | expected edits and why | callers or contracts to check | behavior to preserve and regression evidence>
Adjustable: <preferences, delegated decisions and proposed details, why selected and what can vary>
Dependencies: <ID needs another ID's specific output, or independent>
Verification methods: <by ID, origin, boundary, setup, command and working directory or manual steps, failure signal and evidence to collect>
Fallback: <uncertain assumption, first probe, alternative and rollback when relevant>

## Ticket guidance
- <ready outcome or interaction> | <binding IDs and shared rules> | <direct prerequisites and why> | <independent demonstration, applicable path checks and diagram references>
- <blocked IDs> | <specific unresolved condition and independent scope still ready>

## Open and deferred
- <ID, Open or Deferred, source, affected scope, reason and resolution condition>
```

Keep essential facts in the file. A link cannot substitute for an obligation. Specify independent proof for every independently promised capability. Define a shared rule once and attach its ID and a local check on each affected path. Verification describes how to collect evidence. Distinguish proposed checks from results already observed.

Guide `/to-tickets` to the first viable end-to-end slice, remaining outcomes, agreed integrations and safe parallel work. Link each slice by ID to its change impact and checks. Identify existing tickets to update or keep accepted. Carry regression checks alongside the work that could cause the regression. Rechecking accepted behavior alone creates no new development scope. Module boundaries alone create neither tickets nor blockers. Each ready line cites only binding IDs for acceptance. Optional checks and adjustable designs cannot create a new deliverable. Distinguish suggested order from true dependencies. A prerequisite must supply a named output. Leave ticket count and granularity to the ticket writer. Keep blocked and deferred work visible outside ready acceptance criteria.

## 5. Audit and maintain the handoff

Privately check and repair the plan before returning it.

1. **Coverage.** From the original agreement, locate every product, journey, interaction, correction, exception, shared rule, exclusion and approval. Follow each to a design section and a check or a named non-ready disposition.
2. **Authority.** Trace every mandatory detail, prohibition, test boundary and pass/fail threshold back to its specific evidence. Move unsupported restrictions, assumed error responses and proposed tests out of acceptance. Keep useful choices in the design with their actual status. Remove any approval attribution lacking the relevant words.
3. **Meaning.** Verify that each authority quote is an exact passage, without omissions or invented wording. Check qualifiers and each affected path. Trace changed IDs back to their previous definitions. Remove assumptions from acceptance, including requirements inferred from missing code. For a behavior guarantee, verify the public result. A diff review can support the check but cannot replace it. A compliant alternative must pass. A plausible violation must fail. Check that the same unresolved decision has not been silently settled elsewhere. Verify quotes against the original text.
4. **Engineering quality.** Check that consequential reuse decisions have trustworthy evidence and a clear reason to adopt, adapt, reference or build. Check that the design's boundaries and contracts support the whole journey without brittle shortcuts or speculative complexity. If an alternative meets the agreement with a simpler, more maintainable design, prefer it. Keep delegated design choices and their checks separate from binding acceptance.
5. **Plan alone.** Set the conversation aside. Recover the build path, product behavior, design, dependencies and acceptance checks from this file. Reconstruct the ticket coverage by ID, including independent outcomes and their integration.
6. **Next iteration.** Trace one plausible correction in the owning module. Which entry points would still use the old rule? Repair unintended duplication in the design. Make sure a fresh agent can locate the owner, affected contracts and focused regression checks from the plan. Do not schedule the hypothetical change.

Set status against the full requested scope before filtering for tickets. Any unresolved promised outcome or interaction with other work ready means **partial**, even when explicitly omitted from this round of ticketing. Use **draft** when none can proceed and **active** when all current scope is actionable. Separately agreed future work does not block this release. Recommend `/to-tickets <plan reference>` only for ready scope. The user starts that command. Authority over design grants no permission to publish or build.

On revision, reread the prior plan and the latest decisions. Preserve stable IDs and the full current agreement. Update the affected sections in place so the new revision stands alone. Record the previous and new behavior, reason, affected modules, tickets and checks by ID. Identify which accepted behavior remains valid, which evidence needs refreshing and why. Recheck affected consumers of shared contracts even when their files stay unchanged. Leave unrelated work intact. Delivery or supersession makes a plan historical. New product decisions require corresponding plan updates before affected tickets can govern work.

Use the requested path, project convention or `.scratch/<change>/plan.md`, in that order. Read existing content first. For a saved plan, report the path, revision and readiness. For a preview or read-only workspace, return only the Markdown plan without conversational text or closing marker.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
