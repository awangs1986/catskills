---
name: fresh-code
description: "Reassess existing code, including unchanged and older AI-written modules, for hidden functional bugs and worthwhile improvements. Use for a proactive codebase checkup or a fresh review after a model upgrade. For a PR diff use code-review. For a reported failure use diagnosing-bugs."
---

# Fresh Code

Review the current product from a fresh perspective. Deliver a ranked, evidence-backed report another agent can use without this conversation. Use the current model. Code age, apparent authorship and model version prove nothing about correctness.

Keep product code, tests, dependencies, tracker and branches unchanged. Write only the requested review output and disposable probes in an isolated location. Respect project approvals and testing targets. Never exercise real user data, external writes or irreversible effects to prove a finding. Redact sensitive data.

## 1. Choose coverage

Honor a named path, product or journey. With no target, map the repository and prioritize high-impact behavior across products, including quiet code outside recent diffs. No tracker, plan, Git history or model history is required.

| Optional focus | Coverage |
| --- | --- |
| `quick` | Sample the highest-impact paths and name the omissions. |
| `deep` | Inventory every in-scope module, work through them in batches and check their interactions. Record examined, pending and blocked areas so a partial review can resume. |
| `bugs` | Focus on observable incorrect results and failure handling. |
| `revisit` | Recheck an earlier report against current code. Keep its finding IDs and record what changed. |

Combine a focus with a path or goal. Use a supplied report for a revisit, otherwise the latest matching review for this scope. If absent, start a baseline. Read today's contracts and trace the paths independently before consulting old verdicts.

## 2. Follow behavior across the system

Map entry points to outcomes using current agreements, public contracts, examples, glossary and design decisions. Separate enduring requirements from historical plans. Treat existing tests as claims to examine. A green test and its implementation may share the same mistaken assumption.

For each product, follow a real input through callers, state changes and downstream consumers. Compare what each side promises and observes. Check at least one plausible failure or boundary case per reviewed journey. Follow shared obligations through every affected route. Account for every named target, including integration between them.

Use [REVIEW.md](REVIEW.md) to select relevant checks. Prioritize consequences over stylistic differences. Before ranking anything, independently reread each cited location, look for a guard or intentional exception elsewhere, and merge symptoms with the same cause. Discard disproved claims and preference-only rewrites. A clean report is valid.

## 3. Try to disprove each candidate

State the expected result and its independent basis. Choose a minimal counterexample and a nearby case that should still succeed. Use the narrowest authorized test, isolated harness or real product flow that can observe the outcome. Record the actual command or steps, environment and observations. Confirm that a failure comes from the product rather than setup, fixtures or an unrelated failing check.

Judge each promised effect separately. "Only eligible requests may proceed" forbids ineligible requests. It does not require every eligible request to proceed. A proven upstream error can have downstream consequences whose intended behavior is still unknown. Keep those consequences out of mandatory acceptance checks.

| Verdict | Evidence required |
| --- | --- |
| Confirmed bug | A current obligation, reachable path and observed violation reproduced on the reviewed version. An existing reproducible trace tied to that version also counts. Distinguish supplied evidence from your own run. |
| Improvement | A concrete maintenance cost, test gap or measured inefficiency. Show the behavior to preserve and how to compare before and after. Label estimates. |
| Unconfirmed | Missing intent, disputed contract, static suspicion, blocked execution or inconclusive result. Name the smallest check or decision that would settle it. Keep it out of the repair queue. |

### Revisit prior IDs

Keep the evidence verdict separate from the planning decision. For each prior ID, answer two questions in order.

1. What happened on the current revision? Use the three verdicts above. Mark a prior failure **fixed** only when its original case passes for the right reason. Mark a claim **disproved** only with contrary evidence, such as a guard that prevents the alleged result.
2. Should this go into a plan? Exclude unconfirmed claims and record why. Rejecting an unsupported remedy leaves the observation open.

Example: a previous report suspects out-of-order delivery and proposes synchronous sends. There is no order guarantee and the worker cannot be observed. Record `Unconfirmed | excluded from planning | check worker delivery order and intended guarantee`. The synchronous rewrite can be rejected now.

A failed setup is a coverage gap. Continue independent checks. Never claim a run from reading code. Include previously missed or unchanged paths on revisit.

## 4. Leave a useful handoff

Save one new Markdown report under the project's review convention or `.scratch/fresh-code/<timestamp>.md` without overwriting earlier reports. Honor a requested destination or chat-only review. If writing is unavailable, return the report inline. Use the project's documentation language, otherwise the user's.

- Record scope, date, revision and local changes, reviewer model if known, checked paths, evidence, gaps and the next unexamined area. Keep a short reason for any important rejected or retired finding.
- Start the findings with an index of `ID | verdict | impact | confidence | effort`. Give new findings, including improvements, unused IDs such as `FC-01`. Rank by consequence and confidence, then cost. Keep uncertainties separate.
- For each ID, lead with what a person or caller experiences. Include location and symbol, requirement source, expected and actual results, reproduction or measurement.
- For each actionable ID, include the smallest credible change, affected contracts, dependencies, behavior to preserve, and concrete regression and control checks with expected outcomes. Include enough facts to interpret them without the chat. Keep proposals distinct from requirements.
- End with coverage gaps and the planning selection. Resolve a selection such as "all confirmed bugs" to specific IDs. For selected work, suggest `/to-plan <report path> <selected IDs>` when available, or reference the inline report and IDs. Account for each selected ID across all products. The user starts planning, ticket approval and implementation separately. An audit alone authorizes none of them.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
