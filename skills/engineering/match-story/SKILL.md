---
name: match-story
description: "Check a user-authored story against to-plan's readiness criteria. Ask only consequential unresolved questions, preserve the original story, and hand off the confirmed revision; a complete story needs zero questions."
disable-model-invocation: true
argument-hint: "A confirmed story.md, product scope, or the original story conversation"
---

# Match Story

This is a planning-readiness check, not a broad discovery interview or a second storytelling session. The user already described the product. Read the source and ask only for decisions that prevent a faithful execution plan. Zero questions is a successful run.

Do not invoke grilling by default. Never manufacture questions to satisfy a checklist, force the user to decide reversible implementation details, create a duplicate spec, or turn a preference into a requirement.

## 1. Match the source and the next step

Read the current [to-plan](../to-plan/SKILL.md), especially its readiness gates and output structure. If that skill is not readable, say the version could not be checked and use the readiness criteria below; do not invent a mandatory prerequisite. Honor the named story and scope. Otherwise locate the matching `story.md` or original user-authored conversation. A confirmed story revision takes precedence over old plans, summaries and inferred intent; later explicit corrections still apply. If multiple stories fit, identify them and ask only which one governs. If no original story is available, recommend `/tell-a-story` rather than writing one for the user. Do not require a file when the complete original story is accessible inline.

Read relevant project instructions, code, tests, existing decisions and linked primary sources where they can answer facts. Treat current implementation as the baseline, not authority over the user's desired product. No repository, setup, tracker or full test suite is a prerequisite just to check a new product story.

## 2. Find only load-bearing gaps

Privately map each agreed product, actor, complete journey, observable ending, binding constraint, prohibited effect, compatibility promise, version boundary, exclusion and integration to the eventual plan section. Preserve exact qualifiers, correction precedence and source entry IDs. A reusable capability and its first consumer are distinct outcomes if both are promised.

Evaluate each candidate gap against this test:

1. Which specific source entry or promise is ambiguous, missing or contradictory?
2. What two or more plausible interpretations would cause a materially different observable outcome, product scope, compatibility, approval or acceptance check?
3. Can the question be answered from current code, existing decisions, primary sources, or a reversible technical choice the planning agent can make?
4. Which deliverable or first end-to-end path actually cannot be planned faithfully without the answer? What independent work remains possible?

Only ask the user if question 2 has a concrete consequence, question 3 cannot resolve it, and question 4 identifies affected scope. A vague word is not a blocker by itself. Do not ask about languages, frameworks, storage, architecture or tooling simply because they were not specified. If a technology is explicitly required, or alternatives change the product, compatibility or an approval boundary, treat that as a substantive decision.

| Candidate | Treatment |
| --- | --- |
| Already settled or unambiguous in source | Carry it forward without asking again. |
| Factual or repository uncertainty | Investigate independently if possible; otherwise report the evidence gap and affected scope. |
| Reversible engineering choice | Leave it to `to-plan`, with relevant evidence or suggested experiment. Do not turn it into a user question. |
| Explicitly deferred or nonessential unknown | Preserve it as Open/deferred as applicable; do not block independent work. |
| Genuine user decision affecting the product | Ask the single smallest consequential question. |

Example: "up to three pinned notes" is a clear maximum. If a fourth attempt could replace an old note or be rejected and the behavior matters to the promised experience, ask which result the user wants. Do not ask about database representation, helper names or how to implement the cap.

## 3. Ask only when the check fails

If there is no material gap, return READY immediately, no confirmation ritual or additional interview. A question is not required just because a lens from `tell-a-story` is empty.

For a true gap, cite the exact source passage or ID, name the visible difference, and ask one focused question. Offer two or three concrete possibilities only when they help; clearly distinguish suggestions from decisions. Prefer one turn for one consequential issue, with questions grouped only when their answers actually depend on each other. Do not repeat answers already given. An unambiguous contextual "yes" or "the second one" is enough: preserve that exact user answer and label the original question/option as provenance outside the user's story body. Ask again only if the context is unavailable or materially ambiguous.

Capture responses as new verbatim entries using [the story record format](../tell-a-story/OUTPUTS.md); never rewrite original text, translate, normalize or replace old entries. Preserve source context separately. Show only the consequential revision delta for confirmation, not a second complete interview; an explicit confirmation of that revision is sufficient. Save changes to the matching story only when confirmed, or return the proposed additions inline if read-only. Do not turn a suggested option or unresolved assumption into a story commitment.

Re-evaluate only affected scope after an answer. Stop immediately when the next plan is actionable. If the user leaves a material question open, identify which IDs are blocked and what can proceed independently. Do not hold unrelated deliverables hostage or require a definitive answer to all design choices.

## 4. Hand off

Return a short verdict:

- **READY:** confirmed story path/revision (or exact inline source), no unresolved material decision blocks the first path. Recommend `/to-plan <story reference>`.
- **PARTIAL:** named IDs or outcomes are blocked, independent scope can be planned. Include the smallest pending question and recommend `/to-plan <story reference>` only for ready scope, with open IDs carried as open.
- **BLOCKED:** no faithful first path or source available. State exactly why and what one decision or source would unblock it.

Keep one story, not another planning document. Do not produce a new spec, ticket list, implementation plan, test result or claim of product acceptance. The user starts the next command. A complete story needs zero questions even if a later implementation strategy is still undecided; `to-plan` owns that strategy.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
