---
name: handoff
description: "Pass a live task to another session with its decisions, source references, verified progress and next step. Works with conversation alone."
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

# Handoff

Write a short Markdown document for a fresh agent to continue this task. Respect the user's requested focus. Keep unrelated unfinished work parked. Save to a new file in the OS temporary directory and give the path. If you cannot write there, return the portable text inline and say it was not saved. Redact credentials and personal information, including in links.

Aim for one screen. Inspect existing evidence only. Leave product checks to the receiving session. State each fact once, beside the source or decision it explains. Keep only gaps that affect the requested work. Preserve active constraints without inventing a new acceptance check or reopening a settled choice.

## Find the sources before drafting

If the discussion mentions project files, planning, a list, tickets or completed edits, inspect the current project with available read tools first. A read-only workspace still allows discovery. Follow the project index and conventions. Check beside the plan and in the matching `.scratch/<change>/` including ignored files. Open the relevant originals and check claimed outputs. A missing link in chat says nothing about whether the file exists. Search only this project and authorized references. Before calling a source missing or asking the user for it, state where you looked or why you could not check.

For a task contained entirely in conversation, work directly from those messages. Use any subset of sources. No new document, tracker, repository or interview is required.

## What to carry

1. **Goal and agreement.** State who needs what outcome, how to recognize it, key constraints, explicit approvals still needed and why consequential choices changed. Preserve every independent deliverable and interaction, even if the last messages focused on one.
2. **Where to look and why.** Use only the sources that apply. Give a project-relative path, safe URL or conversation locator for each. Distinguish references you checked from those only mentioned. Include its role, scope, revision or status when known and relevant IDs. Link to existing material without copying whole documents.
3. **Where work stopped.** Separate observed results, attempts and unknowns. For code give the root, last verified integration branch and commit, and local changes. Retain rejected approaches that matter. Flag local-only or temporary files the destination may lack. Give pending IDs, blocker causes and stalled attempts. End with one next action and why it comes first. Preserve unresolved receipts to check before any retry.
4. **Suggested skills.** Name relevant available skills and why, or describe the next action directly. This note grants no permissions.

## Which source answers which question?

- A confirmed **story** defines the intended experience. Point to original entries, confirmation and relevant corrections. Keep drafts and proposals separate.
- The current **plan** governs product and technical design, binding constraints, scope and acceptance. Give its ID and revision, the story revision it uses if any, ready work and blocked IDs. For related plans, include the repository index pointer when available and verify the relevant links. A current spec can serve an existing spec workflow.
- **Execution.** Link the active tickets with approvals and dependencies, or the `feature_list.json` in use. Flag overlapping active records. For a list, resolve `source.path` from that file and compare `source.revision` with the original, or carry the standalone `source.agreement`. Mark ignored paths. A mismatched source needs reconciliation before execution. Only the execution coordinator records results.
- **Progress.** Separate Integrated x/y from Verified n/y when supported. Check item IDs, tested builds, observations and evidence files before citing them. Flag changed entry points needing a fresh check. Integrated but untested work needs verification first.
- **Current artifacts and checks** establish what exists and what was observed. Report a disagreement with the intended result at the earliest known point. Keep the source and consequence visible.

Before handing back the note, check it against the sources. Every governing document you found needs a role and a usable pointer. Keep inaccessible references marked unverified. For decisions held only in chat, include the decisive words, corrections and message locations so the recipient can resume without that chat. Omit unused categories. End at the requested outcome and preserve the original limits on further actions.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
