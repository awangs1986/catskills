## What it does

Use `/setup-matt-pocock-skills quick` to start a small local task. On an unconfigured project, the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) writes just `docs/agents/issue-tracker.md`. It skips the questionnaire and leaves project instructions, triage labels, domain docs and Git settings alone.

The same command without arguments opens the full setup. You can choose local Markdown, GitHub, GitLab or a custom tracker and review the proposed configuration before it is written.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You start this skill yourself. Choose the mode that fits the project.

| What you need | Command |
| --- | --- |
| Local Markdown tickets and isolated Git worktrees | `/setup-matt-pocock-skills quick` |
| Shared tracker, triage, domain docs or custom conventions | `/setup-matt-pocock-skills` |
| A plan or ticket preview only | [to-plan](./to-plan.md) or [to-tickets](./to-tickets.md) directly |

## Quick local workflow

1. Run `/setup-matt-pocock-skills quick` once. A compatible local tracker is reused. A conflicting tracker stays untouched.
2. Use `/to-tickets` with your agreed request or existing plan. Approve the proposed ticket size and local publication. Each ticket goes into `.scratch/<change>/issues/<NN>-<slug>.md` by default. A single well-defined task can keep its inline plan in the same file.
3. Start [implement-spec](./implement-spec.md) with the returned reference. If the tickets are already approved, skip step 2. The coordinator records progress in the original checkout while each active ticket gets its own Git branch and worktree. Accepted tickets get the integration commit and check results.

You need a Git repository with a base commit to start worktrees. You can prepare local tickets before that. The skill leaves initialization, commits and remote publication to separately authorized work.

## Full setup files

| It writes | Where |
| --- | --- |
| `issue-tracker.md` | `docs/agents/` |
| `domain.md` | `docs/agents/` |
| `triage-labels.md` | `docs/agents/`, only when the `triage` skill is installed |
| An `## Agent skills` block | The chosen `CLAUDE.md` or `AGENTS.md` |

Full setup lets you review the proposed files before writing. The tracker choice also offers `quick` if you want to skip the remaining questions.

## Full setup decisions

It starts each section with the recommended answer, and skips any question its exploration already answered. Most runs need only two confirmations.

| Decision | What it proposes | When it asks |
| --- | --- | --- |
| **Issue tracker** | the one matching your `git remote` | always, because this is the one real choice |
| **Triage labels** | keep the five canonical names (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) | only if the `triage` skill is installed |
| **Domain docs** | single-context: one `GLOSSARY.md` plus `docs/adr/` at the root | only if it spots monorepo signals, and then it offers a multi-context `GLOSSARY-MAP.md` |

The tracker options:

| Option | Where issues live | Needs |
| --- | --- | --- |
| **GitHub** | the repo's GitHub Issues | the `gh` CLI |
| **GitLab** | the repo's GitLab Issues | the `glab` CLI |
| **Local markdown** | files under `.scratch/<feature>/` in this repo | nothing, not even a remote |
| **Other** | wherever you say | one paragraph from you describing the workflow |

The first three ship as templates. A Git remote can host the code while you keep tickets entirely local.

"Other" is a full option too. It is how Jira, Linear, Azure DevOps and Beads all work. You describe the workflow, the skill records your prose in `docs/agents/issue-tracker.md`, and the downstream skills follow the prose. Users have already built this: a Jira-over-[MCP](https://www.aihero.dev/ai-coding-dictionary/mcp) variant, a Gitea CLI shaped like `gh`, a hand-built local dashboard.

## Common questions

**Will quick setup change my existing tracker?**

It leaves a compatible local file and any custom paths intact. A conflicting setup needs an explicit decision. Rerunning quick setup never resets ticket status.

**Do I have to set up feedback loops first?**

Quick mode uses the checks already available in the project. It preserves verification and approval rules. [setup-feedback-loops](./setup-feedback-loops.md) can help if checks are missing.

**Do I have to use GitHub?**

No. GitHub, GitLab and local markdown under `.scratch/` all ship as ready-made templates, and anything else works through the "other" path. This is the most-repeated question, in roughly these words: *"hard locked to github"*, *"can I use GitLab / Jira"*, *"what about Azure DevOps"*. The answer is always the same: setup chooses the tracker, not the skill.

**Do I need to re-run it after updating the skills?**

Only revisit setup to change the configuration or refresh an outdated template. Use full setup for changes to existing conventions.

**It wrote to `CLAUDE.md`, but I'm on Codex.**

This is a known gap, and still open. The file-selection rule is "edit `CLAUDE.md` if it exists, else `AGENTS.md`". It checks which file exists, not which [harness](https://www.aihero.dev/ai-coding-dictionary/harness) is running. In a repo with a `CLAUDE.md` left over from Claude Code, the skill writes its `## Agent skills` block to a file Codex never reads. Users have two workarounds: move the block to `AGENTS.md` by hand, or keep `AGENTS.md` canonical and make `CLAUDE.md` a one-line pointer at it. If neither file exists, the skill asks you which to create instead of picking one. This has confused people who expected it to decide.

**It didn't create my triage labels.**

It doesn't. `docs/agents/triage-labels.md` is a *mapping*: it tells `/triage` which strings in your tracker correspond to the five canonical roles. It does not run `gh label create`. On a fresh GitHub repo the labels do not exist yet, and users have filed this as a bug more than once. Two consequences:

- If your tracker already uses the canonical names, the mapping is an identity table and there is nothing to configure. That is the intended common case, not a missing step.
- This skill does not create [wayfinder](./wayfinder.md)'s `wayfinder:map` and `wayfinder:<type>` labels either, and `gh issue create --label <missing>` fails instead of creating the label. Create them by hand before the first wayfinder run on a GitHub repo.

**Can I configure the other skills' behaviour here ([grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) cadence, question format, tone)?**

No. It configures three things: tracker, labels, doc layout. Users have asked to make it the place for per-user preferences. The answer is that skills stay opinionated and take no per-user config. Preferences belong in your `CLAUDE.md` as plain instructions, which every skill already reads.

**Can I keep the config in `~/.claude` instead of committing it to every repo?**

Not today. A user who runs the skills across many repos has an open request for this, but no user-level mode exists. Every repo carries its own `docs/agents/`.

**Isn't it strange to have a skill that configures the other skills?**

One long-standing complaint says yes, in these words: *"having a skill to set up the other skill does not feel right to me: that means the LLM is configuring its own skills."* The trade-off is real. Without a setup step, every skill that touches issues would need its own copy of the tracker instructions. The output is markdown you can read and edit, and that limits the risk. You can read every file it wrote and change it by hand. Make day-to-day changes that way, not with another run.

## It's working if

- Quick setup leaves a single tracker file and gives the next command. Running it again preserves the file and existing work.
- Full setup creates `docs/agents/issue-tracker.md` and `docs/agents/domain.md`, plus `triage-labels.md` when applicable.
- Full setup adds one `## Agent skills` section linking to the configured files.
- The tracker matches the way you want to manage this project.
- Afterwards, `/to-tickets` publishes without asking you where issues live, and `/triage` applies labels rather than inventing them.
- Nothing in the skill files themselves changed. If setup edited a `SKILL.md`, something went wrong.

## Fork integration

Existing projects may still use `CONTEXT.md` and `CONTEXT-MAP.md`. The fork keeps compatibility with those configured sources; new projects use the upstream `GLOSSARY.md` names. Setup records how older skill references resolve to the configured glossary instead of creating competing files.

## Where it fits

`setup-matt-pocock-skills` is the **run-once setup** for the engineering flow, used when a task needs project configuration. Its neighbours are its readers: [triage](./triage.md), which applies the label vocabulary written here; [to-spec](./to-spec.md) and [to-tickets](./to-tickets.md), which publish into the tracker named here; and [wayfinder](./wayfinder.md), which reads the "Wayfinding operations" section of the same tracker file to learn how to store maps and child [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket). [domain-modeling](./domain-modeling.md) later fills in the domain-doc layout that setup records. It creates `GLOSSARY.md` and ADRs only when you resolve a term or decision, so a repo with no domain docs after setup is normal. For which skill to reach for next, [ask-matt](./ask-matt.md) routes the whole set.
