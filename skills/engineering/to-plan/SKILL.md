---
name: to-plan
description: "Write the authoritative plan for this change. Align the product and technical design with the agreement and give a fresh agent everything needed to draft verifiable tickets."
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

Before choosing a route, map every source entry to the outcome, constraint or gap it actually establishes. Give each independently checkable promise, prohibition, binding decision and gap a stable ID. Reuse source IDs where possible. Split compound entries into linked parts. Preserve who, when, where, exceptions, limits and duration. A correction replaces only its target. A later omission never cancels a promise.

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

Inspect accessible instructions, glossary, ADRs, actual callers, code, existing checks and test commands. Identify current behavior, relevant locations, gaps, prior guarantees and conflicts with historical tests. Unavailable code means the baseline is unknown. Claim an empty project only with evidence. Distinguish proposed locations from observed facts.

### Prefer proven implementations over reinventing them

For substantial new capabilities or consequential technical decisions, investigate relevant mature open-source frameworks, libraries, projects and reference implementations before proposing a custom implementation. Start with reusable code and dependencies already in the repository. Research external options independently when access is available. Read upstream documentation, source, licenses and relevant release or maintenance evidence, not just project names, popularity, generated summaries or memory. Compare credible options against the actual story and project: platform and version compatibility, maturity and maintenance, security, performance, licensing and attribution, integration cost, dependency footprint and future upgrade or replacement cost.

Prefer an established supported API, library or framework when it fits. Reuse a compatible implementation with its required notices, or cite a proven project as a design reference when direct reuse is unsuitable. Explain why the chosen route is better than material alternatives, including a small in-repo implementation if appropriate. Do not add a dependency merely to satisfy this preference. For selected external work, record the upstream URL, relevant version or commit, applicable license, the specific API/module or reference path, intended mode of reuse and known integration constraints. Separate verified facts from assumptions. If verification is unavailable, name the gap and a targeted probe; never invent a library capability, license or tested integration. Do not require unrelated research for a trivial change or install dependencies or copy code as part of planning.

### Design for maintainability and evolution

Choose a buildable architecture that satisfies the whole story and remains understandable and changeable. Do not choose a brittle shortcut solely because it makes the current visible story or tests pass. Prefer cohesive, loosely coupled modules with clear responsibilities, small stable interfaces, explicit state and data ownership, controlled dependency direction, and testable seams. Preserve existing effective boundaries; isolate platform or third-party differences where that makes them easier to change, test or replace. Consider failure handling, compatibility, migration and rollout where relevant. Identify which likely future changes would affect which modules, how the design contains their impact, and how it prevents duplicated logic or unnecessary cross-module changes.

Keep the design proportional to the change. Plan only the seams and flexibility justified by current requirements, known constraints or plausibly related iteration; do not implement hypothetical features, speculative abstractions, or a wholesale rewrite in the name of future-proofing. A small direct change with a good existing boundary is valid. Trade off complexity, delivery risk, performance and long-term maintenance explicitly where they matter. Document the chosen architecture, responsibilities, interfaces and contracts, data and control flow, assumptions, probes, fallbacks and the reasons behind significant decisions. Include enough detail for another agent to implement the design without rediscovering major decisions.

These are engineering design preferences, not new product behavior or unconditional binding methods. Keep the selected dependencies, module layout and other delegated choices adjustable unless the user's words or applicable project rules require them. Assess their suitability with design verification rather than adding unsupported acceptance criteria. Keep a small change concise. Never truncate a material design decision to meet a length target.

## 4. Produce the execution plan

Use the project's document language, otherwise the user's. Every plan, including an inline preview, needs its own revision distinct from the story revision. Start at `r1` unless the project uses another convention. Advance the revision on a material change. Keep status, ready IDs and blockers explicit.

Adapt headings and omit empty optional fields. Repeat the deliverable section for each independent product or interaction. Use Shared only for facts that apply across sections. Put the scope and binding requirements before implementation details. Write each acceptance check once and refer to its ID elsewhere.

```md
# <change>
Plan revision: <r1 or next revision> | Scope: <change, base and observed state>
Status: <active, partial or draft> | Ready: <IDs> | Blocked: <IDs and reason> | Expires: <delivery or supersession>
Supersedes: <prior revision and affected IDs if any>
Sources: <confirmed story reference and revision when present, decisions, rules and pending changes>
Product design: <agreed purpose, people, end-to-end journey, interactions and success>
Technical design: <binding decision IDs, then adjustable route, responsibilities, interfaces, data ownership and flow, trade-offs>
Reuse and architecture rationale: <relevant researched alternatives, selected source/version/license/use, module boundaries, likely change impact, verification and fallback; omit inapplicable fields>
User-confirmed test boundaries: <none recorded unless each has the user's exact approval, source and boundary>
Proposed verification: <supplied ideas and agent-selected methods, attributed separately>

## Shared
<definitions, common contracts and verification commands with their status>
- <ID, binding kind, source and precise obligation> | Applies to <IDs and paths> | <minimal observable check per path>

## <deliverable or interaction>
Agreed behavior: <actor, starting state, actions, observable responses, outcomes and relevant exceptions>
Current code: <existing behavior, locations, tests, gaps and evidence limits>

### Binding requirements
- <ID, Commitment / Forbidden effect / Binding decision> | <source and decisive text> | <minimal acceptance check, condition and action → required result or absence>

### Design within those requirements
<by ID, selected approach, components, contracts, state transitions, errors and compatibility>
Adjustable: <preferences, delegated decisions and proposed details, why selected and what can vary>
Dependencies: <ID needs another ID's specific output, or independent>
Verification methods: <by ID, origin, boundary, setup, command and working directory or manual steps, failure signal and evidence to collect>
Fallback: <uncertain assumption, first probe, alternative and rollback when relevant>

## Ticket guidance
- <ready outcome or interaction> | <binding IDs and shared rules> | <direct prerequisites and why> | <independent demonstration and proof>
- <blocked IDs> | <specific unresolved condition and independent scope still ready>

## Open and deferred
- <ID, Open or Deferred, source, affected scope, reason and resolution condition>
```

Keep essential facts in the file. A link cannot substitute for an obligation. Specify independent proof for every independently promised capability. Define a shared rule once and attach its ID and a local check on each affected path. Verification describes how to collect evidence. Distinguish proposed checks from results already observed.

Guide `/to-tickets` to the first viable end-to-end slice, remaining outcomes, agreed integrations and safe parallel work. Each ready line cites only binding IDs for acceptance. Optional checks and adjustable designs cannot create a new deliverable. Distinguish suggested order from true dependencies. A prerequisite must supply a named output. Leave ticket count and granularity to the ticket writer. Keep blocked and deferred work visible outside ready acceptance criteria.

## 5. Audit and maintain the handoff

Privately check and repair the plan before returning it.

1. **Coverage.** From the original agreement, locate every product, journey, interaction, correction, exception, shared rule, exclusion and approval. Follow each to a design section and a check or a named non-ready disposition.
2. **Authority.** Trace every mandatory detail, prohibition, test boundary and pass/fail threshold back to its specific evidence. Move unsupported restrictions, assumed error responses and proposed tests out of acceptance. Keep useful choices in the design with their actual status. Remove any approval attribution lacking the relevant words.
3. **Meaning.** Check qualifiers and each affected path. A compliant alternative must pass. A plausible violation must fail. Check that the same unresolved decision has not been silently settled elsewhere. Verify quotes against the original text.
4. **Engineering quality.** Check that consequential reuse decisions have trustworthy evidence and a clear reason to adopt, adapt, reference or build. Check that the design's boundaries and contracts support the whole journey without brittle shortcuts or speculative complexity. If an alternative meets the agreement with a simpler, more maintainable design, prefer it. Keep delegated design choices and their checks separate from binding acceptance.
5. **Plan alone.** Set the conversation aside. Recover the build path, product behavior, design, dependencies and acceptance checks from this file. Reconstruct the ticket coverage by ID, including independent outcomes and their integration. Repair omissions without inventing requirements.

Set status against the full requested scope before filtering for tickets. Any unresolved promised outcome or interaction with other work ready means **partial**, even when explicitly omitted from this round of ticketing. Use **draft** when none can proceed and **active** when all current scope is actionable. Separately agreed future work does not block this release. Recommend `/to-tickets <plan reference>` only for ready scope. The user starts that command. Authority over design grants no permission to publish or build.

On revision, preserve IDs, record what changed and why, and identify affected tickets and checks to reconcile. Keep older releases and unrelated work intact. Delivery or supersession makes a plan historical. New product decisions require corresponding plan updates before affected tickets can govern work.

Use the requested path, project convention or `.scratch/<change>/plan.md`, in that order. Read existing content first. For a saved plan, report the path, revision and readiness. For a preview or read-only workspace, return only the Markdown plan without conversational text or closing marker.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
