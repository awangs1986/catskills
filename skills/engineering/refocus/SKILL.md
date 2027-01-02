---
name: refocus
description: "Recover the current task after interruptions or compaction. Check progress, surface drift and confirm the return point."
disable-model-invocation: true
argument-hint: "Optional goal, story, plan, spec, feature list or ticket reference"
---

# Refocus

Recover the last authorized task and where work actually stopped. Return one screen and wait. A review or discussion stays in that phase.

## 1. Recover the thread

- Start with the user's goal, explicit references and latest applicable decisions. A status question, example or future idea can be answered or parked without changing the task. Apply corrections only to their target. On a switch, park the prior return point. Honor pauses and cancellations even after brief confirmation.
- **Read in order.** Root instructions → project index if available → relevant originals only. Use the index to select the matching change, revision, dependencies and execution record before opening files. Park an aside by name from the conversation or index alone. Do not open its files unless the user switches to it or the active task depends on it. Leave unrelated siblings closed. Verify the originals. A stale row, latest file or checkout alone cannot select or approve work.
- Without a usable index, follow explicit references, project conventions, matching `.scratch/<change>/` files (including ignored ones), or the conversation alone. Stay within the project and expressly authorized sources. Require no setup or particular document.

## 2. Check the stopping point

Read the active plan or current spec, relevant decisions, diagram and approvals. Match release and ready scope. Delivered and superseded plans are history. Follow the matching feature list or tickets. Flag overlapping active records or a missing named source before resuming affected work.

Open the linked list or matching `feature_list.json` beside the plan or in the change directory.

- **Standalone.** Use `source.agreement` directly. No document or revision is needed. Check the agreed behavior below.
- **File-backed.** Resolve `source.path` from the list. Compare `source.revision` with the original. Only a conflict here requires reconciliation via `/to-list` before affected checks. In that case use existing evidence only, with no product or test runs for this change.

Check claims, worktrees, the integration branch, last landing and actual outputs. Separate Integrated x/y from Verified n/y when known. For lists count only recorded PASS items backed by applicable build evidence. Report fresh observations separately. Neither count proves acceptance. Unverified landings need checks before reimplementation. Recover uncertain receipts without replay.

Inspect the base diff, staged, unstaged and untracked changes, debug tags, TODOs and scratch files.

**Spot check.** For a current source, including a standalone agreement, run the smallest permitted, repeatable check for each changed core path in scope or explain why it cannot run. An outdated index alone cannot block it. Never exercise excluded paths. Keep unaffected proof. Separate observed regressions, inspection and missing observations.

## 3. Locate drift

Look for the confirmed original story even if the plan omits it. Check its revision, entry IDs, answer context and passage-level corrections. An inline original works. Mark an inaccessible, ambiguous or unconfirmed reference unverified. If no story was used, compare the original decisions directly.

Trace each promised experience, independent outcome, handoff, limit and forbidden effect through the stages in use. Compare actual behavior directly with intent even when checks pass. Trace added constraints back to their authority. Respect approved evolution, adjustable methods and scoped exceptions. Separate scheduled or deferred work from lost, contradicted or invented requirements.

Report each break once at its earliest supported point. Cite the decisive entry or short exact words, affected IDs, evidence and consequence. For omissions name the scope checked. A missing observation alone cannot establish drift.

## 4. Confirm the return point

Give one short brief in the user's language. Omit empty sections.

- **Focus.** Current goal, phase and relevant sources with paths or message references, revisions and IDs.
- **Progress.** Last integration and verified result, pending IDs, blockers with causes, stalled attempts and missing proof.
- **Drift and detours.** What changed for the user, if anything, and what stays parked.
- **Next.** One authorized action or the condition for resuming, and why. Only the `/implement-spec` coordinator records results. Reserve `/to-list` for source or coverage changes. Respect pauses and cancellations.

Save the same brief as `refocus-<timestamp>.md` in the OS temp directory for `/compact` or `/handoff`. Give the path, or provide it inline if requested or unable to save. Ask to confirm or correct the brief alone, never to approve execution or edits. Include only material unresolved choices in the same round, up to five with recommendations. Wait before resuming.

Confirmation settles only the brief. Preserve earlier approvals and the scope of each answer. Pause unresolved decisions without repeating the interview. A changed story needs confirmation. Route a lost plan promise to `/to-plan` first, a missing check to `/to-list` or `/to-tickets` for the active record, and an observed defect to implementation and a fresh check.

Never rewrite governing documents, lists or ticket bodies here. For an existing criterion, show the clarification before appending an authorized ticket comment. Respect glossary and ADR approval rules. Continue only within the original authorization.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
