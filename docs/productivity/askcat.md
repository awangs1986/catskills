## What it does

`askcat` builds **one offline HTML guide** to the skills available from this kit. A gentle cat guide explains each one in ordinary words, with a useful example, a tip, and signs of a good or bad run. Search, a "which skill do I need?" picker, and saved progress ticks make it a guide you can keep open while learning the workflow.

The page must match an inventory gathered from actual files, not a remembered list or count. Duplicate installations get one card. A checkout catalog is explicitly labelled as a catalog, not a claim that every command is installed. No skills are run just because the page recommends them.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/askcat`; the agent won't reach for it on its own. Pass a language, an output path, or a skill name to open on. It works before project setup.

| Situation | Reach for |
| --- | --- |
| First week with the kit, and the README feels like too much | `/askcat` |
| Showing the skills to someone you're onboarding | `/askcat`, in their language |
| You installed a new skill and the old guide is missing it | Regenerate with `/askcat` |
| You want just the next command, not the tour | [vibe](../engineering/vibe.md) |
| A message from the agent did not land | [wait-what](./wait-what.md) |
| You need to describe the product experience itself | [tell-a-story](../engineering/tell-a-story.md) |
| You want to check a story before planning, with the option to discuss the technical approach | [match-story](../engineering/match-story.md) |

## Prerequisites

The skill needs readable skill files and a place to save the HTML. It does not need an issue tracker or engineering setup. A bundled, dependency-free Node.js helper validates the inventory and builds the page when Node.js is available; otherwise the agent performs the same checks manually and says so. Existing output files are replaced only with your approval.

## A current guide, not a frozen list

Chapters follow the workflow: start here, picture the product when that route is available, build, fix, review, tidy, session care, and the rest. The calico storyteller explains `tell-a-story`, including user-only storytelling, verbatim preservation, and confirmation before saving story.md. Other inline cats have distinct coats and props, without needing external image files. A tiny embedded font covers the fixed conversation marker even on a machine without Chinese fonts.

The picker separates five easy-to-confuse requests: align the product experience, design acceptance cases, run those cases, audit the existing tests, and research an external fact. It never recommends an unavailable command. A partial installation produces a smaller guide rather than invented cards.

Story and planning cards use the command alone or a reference you supplied. You can copy a prompt without inheriting details from a fictional project.

When [fresh-code](../engineering/fresh-code.md) is installed, its picker path starts with an existing project and no known failure. The card shows how a report separates reproduced errors from improvements and open questions. A specific failure goes to Fix and a branch diff goes to Review.

When available, the [setup](../engineering/setup-cat-skills.md) card shows `/setup-cat-skills quick` for local Markdown tickets and isolated Git worktrees. The full command still supports shared trackers.

With the current planning skills installed, the guide shows how the active [to-plan](../engineering/to-plan.md) document governs the product and technical design. You can follow a promise to a [to-tickets](../engineering/to-tickets.md) check or see why it is blocked in the coverage audit. The plan card explains how to find related plans and history through the repository index, then locate owners, architecture decisions, diagrams, risks and regression checks. A complete plan works in a fresh session without tracker setup. The agent reviews dependencies and test boundaries before asking whether to publish at the proposed size.

A separate [to-list](../engineering/to-list.md) result leads to a persistent JSON checklist when installed. This works without setting up a tracker or starting a build. The guide distinguishes preparing a list from running it with [implement-spec](../engineering/implement-spec.md) when the installed versions support that route.

When [refocus](../engineering/refocus.md) is installed, the picker can help you find where a live session went off course. The card explains how to trace a confirmed story through the plan, tickets and actual behavior, even when all the tickets pass.

For a move between sessions, [handoff](./handoff.md) preserves decisions and references while [takeover](./takeover.md) checks them before proceeding. Either can work from the conversation alone when installed.

The selected current files also determine these three routes when installed. Each must have a card and a reachable picker result, with a usable example and the right invocation label:

| Your need | What the guide explains |
| --- | --- |
| Run all approved tickets | [implement-spec](../engineering/implement-spec.md) finds the active plan or spec. The card explains checks before integration, per-ticket progress, stalls and final verification, audit and review |
| Check a branch for architecture drift | [code-review](../engineering/code-review.md) traces the actual outcomes against earlier decisions and authorized changes |
| Write the PR body | [pr](../engineering/pr.md) is model- or user-reachable. It writes a visual summary, before/after evidence, reversibility, and the scope of impact. Writing it does not itself create, publish, or merge the PR |
| Learn from a coding session | [retro](../engineering/retro.md) is user-invoked. It reads the current or specified session and ranks environment-improvement candidates for you to choose; live bug repair has its own Fix route |

The examples retain a supplied plan or spec path or session record. Working and broken tells let you recognize completed integration work, evidence that was actually collected, and a retrospective that leaves changes for your choice. Archived commands are excluded; differing installed copies are reported with the source selected for the guide.

An installed older implementation entry gets a compatibility card rather than the default build recommendation. If the preferred command is absent, the guide reports that accurately and describes only available choices. An explicitly chosen starting card remains yours to select.

The guide's paragraphs use the same warm conversational voice as the chat. The renderer adds `喵！` at paragraph boundaries; headings, buttons, file paths, and copyable example prompts remain undecorated. Progress ticks live in that browser, not in the project or on a server. If browser storage is blocked, they still work for the open page but do not survive a reload.

The picker separates checking readiness with [match-story](../engineering/match-story.md), checking the result with [story-verify](../engineering/story-verify.md) and recovering the current task with [refocus](../engineering/refocus.md) when installed.

## Common questions

**Will a newly added skill be left out?**

The inventory is rebuilt on each run. The page builder compares card names, invocation modes, and beta flags against that separate inventory, so an omitted or duplicated card fails validation. It still depends on the agent finding the right installation roots and reading the right versions; the visible source and scope let you check that.

**Why does it say "repository catalog" instead of "installed skills"?**

A checked-out `SKILL.md` is not proof that your current agent has installed it. The guide can explain the repository before installation, but it keeps that distinction visible. Conversely, a user-invoked skill missing from the model's implicit list is not automatically uninstalled.

**Can it open on one skill?**

Yes. `/askcat tell-a-story` builds the guide and links directly to that card when it is in the inventory. If it is not found, the agent explains that instead of making up a card or returning a broken anchor.

**Can source text accidentally turn into executable HTML?**

The builder escapes script delimiters during JSON insertion, and the renderer escapes content and rejects unsafe link schemes. These are safeguards against accidental markup and untrusted text, not permission to skip reviewing the generated file.

**Do I need to regenerate after updates?**

Yes. The guide is a snapshot of the files read for that run. Rebuilding refreshes the cards and picker; progress ticks survive while the source identity, skill names, and browser storage remain the same.

## It's working if

- You can recognize the right skill without learning software jargon first.
- The visible count matches unique skills in the chosen installation or catalog, including newly added ones.
- The story picker reaches the calico storyteller, and proof cases are not confused with test audits.
- Examples remain clean to copy while the explanations sound warm rather than like a system log.
- Search, picker, deep links, and progress ticks work offline, without loading outside assets.
- Installed planning, ticketing, build, PR-body, and retrospective routes have copyable examples and clearly explain their different outputs and boundaries.

## Where it fits

A **standalone onboarding guide** over the available kit. [vibe](../engineering/vibe.md) gives the next command, [ask-matt](../engineering/ask-matt.md) maps the broader flows, and [tell-a-story](../engineering/tell-a-story.md) records the product itself and [match-story](../engineering/match-story.md) checks planning readiness. Regenerate this guide when the installed files change; it explains those skills without invoking them.
