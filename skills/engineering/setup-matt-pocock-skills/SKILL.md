---
name: setup-matt-pocock-skills
description: "Use quick for local Markdown tickets and Git worktrees without a setup interview, or configure a tracker, triage labels and domain docs interactively."
argument-hint: "quick for local tickets, or leave blank for full setup"
disable-model-invocation: true
---

# Setup Matt Pocock's Skills

Choose the mode before exploring. Answer in the user's language. Write project documents in the existing docs language, otherwise the user's. Keep commands, paths, status values and markers exact.

- **Quick.** Use `/setup-matt-pocock-skills quick` for small local tasks. Accept `--quick` or an explicit request for quick local Markdown tickets with Git worktrees. Follow only the quick path and stop.
- **Full.** Otherwise follow the interactive process below. In the tracker question, offer `quick` as a one-answer shortcut to the quick path. A normal local tracker selection still supports full setup.

## Quick local setup

The explicit quick choice selects the defaults and requests one local configuration file. No routine questions, preview round or additional setup. Honor existing project approval rules and any request for a preview only.

1. Use the host's project root or `git rev-parse --show-toplevel` for this project. Otherwise use the working directory. Do not search parent or neighboring directories. Check project instructions, the tracker file and any configured equivalent. A Git remote alone does not select a tracker. Verify a usable Git worktree and base commit with `git rev-parse --is-inside-work-tree` and `git rev-parse --verify HEAD` when permitted. If checks are unavailable, report Git readiness as unverified. A `.git` file can identify a linked worktree.
2. **Reuse before writing.** Leave a compatible local tracker and existing work intact, including custom paths. If the tracker is different, ambiguous or conflicts with project rules, leave it untouched. Identify the conflict and ask one focused question only if a choice remains. A switch uses the full review path. Never silently replace a tracker, create a second one or migrate tickets.
3. With no tracker, create **only** `docs/agents/issue-tracker.md` from [quick-local.md](./quick-local.md). Make missing parents as needed. Read the template first and preserve its marker. Check the destination before writing. Do not follow links outside the project. Create only if absent. On a rerun, do not rewrite the file. Leave instruction files, label maps, glossary, ADRs, feedback loops and Git settings alone. Do not create a ticket, worktree, branch or commit during setup.
4. Read back the tracker and report its path. Distinguish tracker readiness from execution readiness. A missing Git repo or first commit affects worktrees only. Report the missing prerequisite without initializing Git or committing user files. If writing was unavailable or the user requested a preview, return the proposed file inline, state that nothing was written and stop.
5. End with one next command. For approved ready tickets give `/implement-spec` with the plan or ticket path. Otherwise give `/to-tickets` with the agreed task or plan reference, or `/to-tickets <task>` if none was supplied. Stop without a closing question. The user starts these commands. Setup never approves a breakdown, authorizes implementation or requests remote publication.

## Full setup

Configure the issue tracker, triage vocabulary when needed and domain documentation. Explore, present what you found, confirm with the user, then write.

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the repo root, and legacy `CONTEXT.md` / `CONTEXT-MAP.md` if present
- `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/agents/`: does this skill's prior output already exist?
- `.scratch/`: a sign that a local-markdown issue tracker convention is already in use
- Is the `triage` skill installed? (a `triage` skill folder alongside this one, or `triage` in your available skills.) This decides whether Section B runs at all.
- Monorepo signals: a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. These are present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.

### 2. Present findings and ask

Ask and explain in the user's language. Written project docs follow the project's existing docs language, otherwise the user's; preserve commands, paths, and identifiers.

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when `triage` isn't installed, Section C when there's no monorepo).

**Section A: Issue tracker.** Include `quick` for immediate local ticket setup. If selected, follow *Quick local setup* and stop before Section B.

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off and don't raise it: a user who wants external PRs in the triage queue can flip the flag in the file later.

**Section B: Triage label vocabulary.** Skip this section entirely if the `triage` skill isn't installed (exploration told you), since an uninstalled skill needs no labels.

If it is installed, ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

When an existing project uses legacy `CONTEXT.md` names, preserve that source unless the confirmed setup includes migration. In the generated Agent skills block, state that all skill references to `CONTEXT.md` / `CONTEXT-MAP.md` resolve to the configured glossary paths, including `GLOSSARY.md` / `GLOSSARY-MAP.md`.

**Section C: Domain docs.** Default to **single-context** (one `GLOSSARY.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files) only when exploration found monorepo signals. Then confirm which layout they want.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and `docs/agents/triage-labels.md` (the last only when `triage` is installed)

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.

<!-- cat-skills:project-conversation:start -->
### Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:project-conversation:end -->

### Language

The skills are written in English. Reply, ask questions, and report in the language the user writes in. Documents the skills write (specs, tickets, `GLOSSARY.md`, ADRs, review findings) follow the language the project's docs already use; if there are none yet, the user's language. Skill names, commands, code identifiers, and file paths stay as they are.
```

The `### Language` and `### Conversation style` sub-blocks are fixed text; write both as is, including the literal conversation marker. Update an existing generated block in place, without duplicating it or changing surrounding user instructions. It is what lets every skill answer a Chinese user in Chinese and a German user in German without each skill saying so.

Include the `### Triage labels` sub-block, and write `docs/agents/triage-labels.md`, only when `triage` is installed and Section B ran. When it isn't, both are omitted.

Then write the docs files using the seed templates in this skill folder as a starting point:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping (only if `triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

### 5. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `docs/agents/*.md` directly later; re-running this skill is only necessary if they want to switch issue trackers or restart from scratch.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
