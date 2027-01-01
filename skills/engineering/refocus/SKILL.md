---
name: refocus
description: "Recover the current task after interruptions or compaction. Check progress, surface drift and confirm the return point."
disable-model-invocation: true
argument-hint: "Optional goal, story, plan, spec or ticket reference"
---

# Refocus

Recover the last authorized task and where work actually stopped. Return one screen and wait. A review or discussion stays in that phase.

## 1. Recover the thread

- Start with the user's goal, explicit references and latest applicable decisions. A status question, example or future idea can be answered or parked without changing the task. Apply corrections only to their target. On a switch, park the prior return point. Honor pauses and cancellations even after brief confirmation.
- **Read in order.** Root instructions → project index if available → relevant originals only. Use the index to select the matching change, revision, dependencies and current ticket before opening files. Park an aside by name from the conversation or index alone. Do not open its files unless the user switches to it or the active task depends on it. Leave unrelated siblings closed. Verify the originals. A stale row, latest file or checkout alone cannot select or approve work.
- Without a usable index, follow explicit references, project conventions, matching `.scratch/<change>/` files (including ignored ones), or the conversation alone. Stay within the project and expressly authorized sources. Require no setup or particular document.

## 2. Check the stopping point

Read the active plan or current spec, relevant decisions, diagram, approvals and tickets where used. Match the release and ready scope. Delivered and superseded plans are history. Check current claims, branch, worktree, integration commits, local changes and relevant observations. Distinguish attempted, integrated, verified, accepted and blocked work. Give `integrated/total` when supported. A ticket status alone proves no result.

For code, inspect the relevant base diff, staged, unstaged and untracked changes, stray debug tags, TODOs and scratch files. Use permitted focused checks where needed. Distinguish actual runs from supplied evidence and inspection. Report missing evidence honestly.

## 3. Locate drift

Look for the confirmed original story even if the plan omits it. Check its revision, entry IDs, answer context and passage-level corrections. An inline original works. Mark an inaccessible, ambiguous or unconfirmed reference unverified. If no story was used, compare the original decisions directly.

Trace each promised experience, independent outcome, handoff, limit and forbidden effect through the stages in use. Compare actual behavior directly with intent even when checks pass. Trace added constraints back to their authority. Respect approved evolution, adjustable methods and scoped exceptions. Separate scheduled or deferred work from lost, contradicted or invented requirements.

Report each break once at its earliest supported point. Cite the decisive entry or short exact words, affected IDs, evidence and consequence. For omissions name the scope checked. A missing observation alone cannot establish drift.

## 4. Confirm the return point

Give one short brief in the user's language. Omit empty sections.

- **Focus.** Current goal, phase and relevant sources with paths or message references, revisions and IDs.
- **Progress.** Last proven result, current ticket or decision, blockers and evidence gaps.
- **Drift and detours.** What changed for the user, if anything, and what stays parked.
- **Next.** One authorized action or the condition for resuming. For paused or cancelled work, stop there.

Save the same brief as `refocus-<timestamp>.md` in the OS temp directory for `/compact` or `/handoff`. Give the path, or provide it inline if requested or unable to save. Ask for confirmation or correction of the brief as a whole. Include only material unresolved choices in the same round, up to five with recommendations. Wait before resuming.

Confirmation settles only the brief. Preserve earlier approvals and the actual scope of each answer. If unresolved, pause the affected decision instead of repeating the interview. A changed story needs confirmation. Direct a missing plan promise to `/to-plan` before `/to-tickets`, a missing ticket criterion to `/to-tickets`, and a behavior defect to the existing implementation task. Leave corrections and reversions as remaining work.

Never rewrite governing documents or ticket bodies here. For an existing criterion, show the clarification before appending an authorized ticket comment. Respect glossary and ADR approval rules. Continue only within the original authorization.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
