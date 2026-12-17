---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

Capture the agreed scope so a fresh session can recover every deliverable. Synthesize the decisions already made without restarting the interview.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

1. Read the full available agreement, including early requests, corrections and referenced plans, issue bodies and relevant comments. Reconcile any recap with those sources. A later focus on one product leaves the others in scope unless the user explicitly changed that. Keep proposals separate from decisions. Recover missing sections from the original sources when available.

2. List the agreed outcomes by product **before drafting**. Keep a reusable product, its first consumer and their integration distinct when all three were agreed. Include constraints, failure behavior, numeric limits and behavior that must survive the change. Reuse source IDs, add stable local IDs where absent, and split compound requirements into checkable clauses (`R6.1`, `R6.2`) preserving the parent reference.

3. Explore the repo if needed. Use the project's domain glossary vocabulary and respect relevant ADRs. Distinguish existing behavior from work still required.

4. Sketch the public boundaries (seams) where each outcome can be tested. Prefer the smallest set of existing high-level boundaries that demonstrate all the promises. If needed, propose a new seam at the highest practical level. A consumer demo alone may leave an underlying product untested.

   Check with the user that these seams match their expectations. Carry forward explicit confirmation of unchanged seams.

5. Draft the spec below. Compare the original agreement to the draft item by item, then check that every requirement has a source. Restore omissions and weakened conditions. Show the compact list of products and requirement IDs with the result. If a missing source or conflicting decision still leaves scope uncertain, identify the specific gap and keep a draft until resolved. Otherwise publish the spec to the configured tracker with the `ready-for-agent` triage label.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## Requirements and acceptance criteria

Group by deliverable. For each ID give the agreed condition, action and observable result, with a short source anchor (decision, section or user correction). Preserve prohibitions and exact thresholds. Mark any existing behavior with its evidence and what must still be verified. State how each independently promised product can be checked on its own.

## User Stories

Describe the agreed journeys in the actor's words and reference their requirement IDs. Keep the list proportional to the work. Technical contracts can stand on their acceptance criteria alone. Refer back to the IDs in later sections instead of repeating the list.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

Record explicit exclusions and deferrals with the decision behind them. Keep unresolved items separate in Further Notes.

## Further Notes

Any further notes about the feature.

</spec-template>

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
