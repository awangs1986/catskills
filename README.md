<p align="center">
  <strong>BASED ON <a href="https://github.com/mattpocock/skills">MATT POCOCK'S SKILLS</a></strong>
  <a href="https://github.com/mattpocock/skills/commit/4588b32ecab9ecc9fc8cc6b6c5e7d675b6004b0d">v1.3.1</a> ·
  <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="#quick-start">Quick start</a>
</p>

<h1 align="center">
  <a href="./docs/engineering/cat-skills-full.png">
    <img src="./docs/engineering/cat-skills-full.png" width="900" alt="Cat Skills, from story to delivery. Three cats guide the FULL workflow from setup and story through planning, approved tickets, technical checks, story acceptance and the next iteration.">
  </a>
</h1>

<p align="center">
  <strong>Did the code work? Did you get the experience you described?</strong><br>
  The cats check both before closing the tickets. <a href="./docs/engineering/cat-skills-full.png">Open the full-size guide</a>
</p>

<details>
<summary><strong>Follow the FULL workflow in text and copy the commands</strong></summary>

| Step | Command or action | What happens |
| --- | --- | --- |
| 01 | [`/setup-cat-skills`](./skills/engineering/setup-cat-skills/SKILL.md) → **A. FULL** | Set up the tracker and project index once. |
| 02 | [`/tell-a-story`](./skills/engineering/tell-a-story/SKILL.md) | Describe what a person should be able to do. Confirm the original words saved in `story.md`. |
| 03 | [`/match-story`](./skills/engineering/match-story/SKILL.md) | Check that the journey makes sense, can be built and has an observable result. |
| 04 | Technical discussion **(optional)** | Discuss the approach inside `/match-story` or go straight to planning. |
| 05 | [`/to-plan`](./skills/engineering/to-plan/SKILL.md) | Capture product design, architecture and acceptance checks in `plan.md`. |
| 06 | [`/to-tickets`](./skills/engineering/to-tickets/SKILL.md) | Review the proposed work and approve the breakdown before publication. |
| 07 | [`/implement-spec`](./skills/engineering/implement-spec/SKILL.md) | Start once. The agent runs approved tickets as their dependencies clear. |
| 08 | Technical checks | Run tests, use [`verify`](./skills/engineering/verify/SKILL.md) to observe behavior, audit coverage and review the code. |
| 09 | Original story check · [`/story-verify`](./skills/engineering/story-verify/SKILL.md) | Compare the evidence with the confirmed story. You can also run this read-only check at any time. |
| 10 | Update delivery status | Close only accepted tickets. Keep missing outcomes and evidence visible. |
| 11 | Next iteration | If the intended experience changes, revisit the story. Update the plan before revising tickets. |

</details>

This workflow pairs one developer with one agent. It works in Claude Code, Codex, Pi and other tools that read `SKILL.md` folders.

<p align="center">
  <a href="#the-workflow-at-a-glance">All four workflow lanes</a> ·
  <a href="#what-cat-skills-does">What it does</a> ·
  <a href="#meet-the-cats">Meet the cats</a> ·
  <a href="#reference">All skills</a>
</p>

---

> **This is a fork of [mattpocock/skills](https://github.com/mattpocock/skills).** The engineering discipline in this repo, and most of the skills in it, are [Matt Pocock's](https://www.aihero.dev) work: the grilling interview, the spec and ticket flow, `tdd`, `code-review`, domain modelling, the deep-module architecture survey, and the conventions that keep a skill small enough to trust. Cat Skills would not exist without them. Thank you, Matt. If you want the original set, his reasoning behind each skill, and updates as he ships them, go to [mattpocock/skills](https://github.com/mattpocock/skills) and [his newsletter](https://www.aihero.dev/s/skills-newsletter).

Cat Skills takes that set and curates and extends it for **solo vibe coding**: you describe what you want, the agent builds it, and the workflow makes sure the agent built the right thing and the codebase is still worth having afterwards.

Vibe coding has two failure modes. The agent builds the wrong thing because it never understood you, and the codebase turns to mud before you notice. Matt's skills fix both, but there are twenty-seven of them and you have to know which one to type. Cat Skills adds the missing pieces for one person working alone:

- **`/vibe`**: one command that looks at your repo, puts you on the right lane, and names the exact next thing to type. You never have to remember the map.
- **`/tell-a-story`**: tell the agent what the finished product should do and feel like. It asks only about consequential gaps and saves your verbatim story in `story.md` after confirmation. No professional requirements-writing needed.
- **`/match-story`** checks whether the whole journey makes sense, can be delivered and can be verified. Product questions stop there. You get one invitation to discuss the technical approach, from overall design to details. The approach must also respect your confirmed story.
- **`/to-plan`** writes the authoritative product and technical plan for this change. It favors proven approaches, identifies who owns each shared rule and shows how to detect bypasses. It diagrams structural changes in Mermaid and highlights material delivery risks. A coverage audit tracks ready, blocked and satisfied outcomes across revisions. A fresh agent can draft tickets from this file alone.
- **Periodic maintenance**. `fresh-code` reassesses existing behavior and ranks improvements. `fresh-agent` streamlines bloated AGENTS.md files by pruning stale guidance and consolidating rules; `fresh-spec` refreshes stale specs from code while keeping unmet requirements visible.
- **Session care**: `refocus`, `handoff`, and `takeover` for when the conversation drifts, moves, or dies.
- **`/askcat`**: a cat that explains every installed skill on one HTML page, in plain words, in your language.

The inherited skills follow the current upstream collection; retired commands are kept outside the shipped set. Cat Skills is a path through them, plus the skills that path needed and did not have.

> **Run `/implement-spec` once after approving the tickets.** It finds the current plan and works through all its tickets as dependencies clear. Give it a path to choose between active changes.

## What Cat Skills does

The workflow covers ten recurring jobs in solo development.

| Job | What used to go wrong | What you type | What the agent does |
| --- | --- | --- | --- |
| **Picture the product** | You know the experience you want but not how to write requirements; the agent guesses the product | `/tell-a-story` | You tell the story; the agent asks about missing decisions, indexes your original words and saves the confirmed story for final acceptance |
| **Check the story** | You want to catch gaps and choose how much design input to give | `/match-story` | Checks the journey, feasibility and proof. Offers one optional round to discuss a technical approach that fits your story |
| **Split it into pieces** | A whole product disappears from the tickets | `/to-plan` then `/to-tickets` | Checks each product and its integration against the plan, corrects dependencies and picks test boundaries. You decide whether to publish at that ticket size |
| **Build and verify the change** | Driving every ticket by hand becomes slow when several are ready | `/implement-spec` | Schedules ready tickets in isolated worktrees, integrates them on one branch, verifies the result, audits tests, reviews, and closes out with evidence |
| **Design the tests that matter to you** | Everything is green and it still doesn't do what you asked; the agent's tests check what it understood, not what you wanted | `/cattytest` | Interviews you from the user's side: what had to be true afterwards, how each existing gate can pass while that's missing, what a person does step by step, what evidence shows the apple is in the basket; writes a test-cases sheet `verify` walks |
| **Prove it works** | "All tests pass" and the app does not boot | automatic: `verify` | Runs the built thing, walks each acceptance criterion as a user would, screenshot or captured output per verdict |
| **Check the result against your story** | Tickets pass but a promised outcome is missing | `/story-verify` | Compare the original story with existing evidence at any time. No writes or launches. |
| **Find and fix bugs** | The agent guesses, patches the symptom, breaks something else | say it, or `/diagnosing-bugs` | A bug you understand becomes a failing test first. A bug you do not becomes six gated phases: red loop → minimise → hypothesise → instrument → fix → regression test |
| **Check code quality** | Tests that can never fail, routes without auth, secrets in the bundle | automatic: `test-audit`, `code-review`, `security-review` | Translates every test into a business claim you can read and mutates the code to see if it catches anything; reviews the diff on two axes (standards, agreed outcomes) in parallel; checks the five security failures solo apps actually ship |
| **Check the architecture** | Every change touches seven files and you stopped noticing | `/improve-codebase-architecture` | Surveys the codebase for shallow modules, hands you an HTML report, grills you through the one you pick, which becomes the next thing you build |

Five more jobs cover maintenance and session care.

| Job | What you type | What the agent does |
| --- | --- | --- |
| **Simplify accumulated instructions** | `/fresh-agent` | Edits bloated AGENTS.md files, removes proven stale guidance, and consolidates repeated rules; preserves effective constraints and explicit approvals |
| **Revisit existing code** | `/fresh-code` | Follows real usage across modules, checks old assumptions and records evidence. Use `/fresh-code revisit` to compare with an earlier report |
| **Refresh a stale spec** | `/fresh-spec` | Updates the spec from current code evidence, retaining unmet requirements and identifying unresolved differences |
| **Recover after an interruption** | `/refocus` | Follow the index when available, verify progress and keep side questions separate. Confirm where to resume. |
| **Carry work into a new session** | `/handoff` before leaving or `/takeover` on arrival | Pass along what the story, plan and tickets govern and where to find them. A chat alone can carry the decisions and next step. The incoming agent checks progress and waits for confirmation |

## The workflow at a glance

Four lanes, one setup step, three moves for when a session goes sideways, and optional tools for maintaining instructions, code and specs. The poster also shows three current commands beside the main flow: `/implement-spec` for the whole ticket graph, `/pr` for the PR body, and `/retro` for session improvements. You are always in exactly one lane. `/vibe` reads this map for you; the full text is in [`skills/engineering/vibe/WORKFLOW.md`](./skills/engineering/vibe/WORKFLOW.md).

<p align="center">
  <a href="./docs/engineering/vibe-workflow-poster.png">
    <img src="./docs/engineering/vibe-workflow-poster.png" alt="The Vibe Coding Workflow poster: seven cats guide product alignment, four lanes, to-plan, to-tickets, implement-spec, pr, retro, session recovery, and fresh-agent / fresh-code / fresh-spec maintenance" width="900">
  </a>
</p>

<p align="center"><sub>Click for full size. The poster is built by <a href="./docs/engineering/poster/build_poster.py"><code>docs/engineering/poster/build_poster.py</code></a> from the handbook, so it stays exact.</sub></p>

**Small local task?** Run `/setup-cat-skills quick` once, then `/to-tickets` with your request. After approving the breakdown, give the returned reference to `/implement-spec`. A single ticket can carry its inline plan. No setup interview or remote service is required.

**Project setup.** `/setup-cat-skills` offers A FULL (default) or B QUICK. FULL configures tracking, domain docs and an index. Use `/setup-cat-skills rebuild` to recover navigation alone. `/setup-feedback-loops` is optional.

**Lane 1, Build.** If the product experience is unclear, start with `/tell-a-story` even before setup. Confirm your original words in `story.md`. With `/match-story` you can check readiness and choose whether to discuss the technical approach. Reserve Grill for broader design exploration.

Once that picture is shared, size the build:

- **S**, one clear sentence: just say it and add "test first". The agent uses `tdd` on its own.
- **M** fits one sitting. A complete story needs zero product questions. Accept or skip the optional technical round, then use `/to-plan` and `/to-tickets`. One ticket may be enough.
- **L** spans sessions. Use the same steps. Give a fresh agent just `plan.md` with `/to-tickets`. Use `prototype` first if a decision depends on a running experiment.

For both sizes, approve the ticket breakdown before publication. Then run `/implement-spec`. It follows the ticket references and looks for `.scratch/<change>/plan.md` beside the local `issues/` directory. You can select a plan or an existing spec explicitly, for example `/implement-spec .scratch/search/plan.md`. Use `/to-spec` only when you need a separate published specification.

**Lane 2, Fix: it broke.** Know the cause? Say it, test first. Don't, or it's flaky or slow? `/diagnosing-bugs`. No command that goes red on the bug, no theorising: that rule is the whole skill.

**Lane 3, Review before merge or ship.** `/code-review main` checks standards and agreed behavior in parallel. It compares prior architecture decisions, authorized changes and the paths that actually control the result. `security-review` joins automatically whenever the diff touches auth, routes, queries, env, or dependencies. Run it once more before anything goes on the internet.

**Lane 4, Tidy: every few days.** `/improve-codebase-architecture` finds shallow modules and grills you through one. The result is an idea, and ideas go back to Lane 1.

**Inside the recommended `/implement-spec` route**, workers use `tdd`. Before integrating an affected ticket, the coordinator checks that the designated module still controls the outcome and sends confirmed bypasses back for repair. Technical checks include typechecking, the full suite, `verify`, `test-audit` and `code-review`. FAILs, surviving mutants and confirmed findings return to red-test repairs. Read the Claims list closely. Code and tests can share the same wrong business rule.

**For story-led work**, `/story-verify` compares those observations with the original story. A passing ticket can still miss something you asked for. The coordinator records the evidence, closes only accepted work and carries any gaps into the next iteration.

Each ticket that lands gets an update like `Integrated 3/8 · #47 Export CSV`. After three attempts without progress on the same obstacle, the agent skips an isolated ticket and keeps it open. If other tickets need its result or the impact is unclear, the whole run pauses with a blocker report. Skipped tickets stay in the total.

**Wrong three times outside a ticket run? Stop.** No fifth attempt. Discard it and write one sentence: *When I input ___, I expect ___, but I get ___*. Can't write it? It's not a bug, the requirement is misaligned: `/refocus` or `/grill-with-docs`. Can write it? Turn it into one failing test first.

**First time here?** Type `/vibe` in an empty repo. It hands back a First run card that walks the whole loop once in nine steps and checks each one with you.

## Upstream refresh

Synced from Matt Pocock's `v1.3.1` through commit `4588b32` on 2026-10-06. The inherited collection now uses `GLOSSARY.md` / `GLOSSARY-MAP.md`; existing configured `CONTEXT.md` sources remain supported. `implement-spec`, `pr`, and `retro` are promoted and available in the plugin. Upstream retired `resolving-merge-conflicts`; its source is archived outside the shipped set. [The sync record](./.agents/upstream-sync.md) lists the preserved fork behavior and scope.

Use `/to-plan` → `/to-tickets` for planned builds. After approval, `/implement-spec` runs independent ready work in parallel worktrees. `/retro` reviews the session and `/pr` writes the PR body. `/vibe` guides the next step and `/askcat` explains the installed tools.

## Quick start

### 1. Get the skills

<details>
<summary><strong>Any agent, from a clone (Claude Code, Codex, Pi)</strong></summary>

```bash
git clone https://github.com/awangs1986/catskills.git
cd catskills
scripts/link-skills.sh
```

This symlinks every skill into `~/.claude/skills`, `~/.agents/skills` and `~/.pi/agent/skills`, so a `git pull` keeps all three current. Every skill is host-neutral: no Claude-only tool names, and each carries the Claude Code frontmatter and the Codex `agents/openai.yaml` side by side. `/clear` and `/compact` in the text mean whatever your agent calls starting a fresh window and compressing the current one.

</details>

<details>
<summary><strong>Codex and other agents, with the skills.sh installer</strong></summary>

```bash
npx skills@latest add awangs1986/catskills
```

Pick the skills you want and which agents to install them on. **Make sure `setup-cat-skills` and `vibe` are among them.** The files land in your project as ordinary files you own; pull updates when you want them with `npx skills update`.

</details>

<details>
<summary><strong>Claude Code, as a plugin</strong></summary>

This fork is not in the official marketplace. Add it as a marketplace once, then install:

```
/plugin marketplace add awangs1986/catskills
/plugin install cat-skills@awangs1986
```

`claude plugins install mattpocock-skills` (the official listing) is Matt's upstream set without the Cat Skills additions; installing both gives you every upstream skill twice, so pick one.

</details>

### 2. Choose a setup path

**Quick local workflow**

```text
/setup-cat-skills quick
/to-tickets <agreed task or plan>
/implement-spec <approved ticket or plan path>
```

Setup creates just `docs/agents/issue-tracker.md` when needed. Each approved ticket gets a file under `.scratch/<change>/issues/` by default. Execution needs a Git base commit and uses an isolated worktree per active ticket. The original checkout holds the progress records. If approved tickets already exist, skip drafting.

**Full setup**

```
/setup-cat-skills
/setup-feedback-loops
```

The first command reviews tracker and documentation choices before updating project instructions. The second configures the feedback loops.

### 3. Type `/vibe`

```
/vibe                       → where you were, and which lane you are in
/vibe add CSV export        → a route card: lane, next command, then what
/tell-a-story               → tell your intended product story; save it verbatim
/match-story                → check story readiness, then discuss design if you choose
/askcat                     → a cat explains every skill you have installed
```

That is the whole interface. Everything else is something `/vibe` tells you to type when it is time.

## Meet the cats

Seven cats, seven coats, each responsible for a part of the loop. The new calico storyteller guides `/tell-a-story` before engineering begins. Click a cat for the full-size illustration; `/askcat` is the companion web guide to the skills.

<table width="100%">
  <tr>
    <td align="center" width="25%"><a href="./docs/engineering/poster/cats/cat_teacher.png"><img src="./docs/engineering/poster/cats/cat_teacher.png" width="120" alt="A ginger-and-white tabby teacher with round glasses and a pointer"></a><br><strong>The teacher</strong><br><sub>Ginger & white</sub><br><sub><code>/vibe</code><br><code>/askcat</code></sub></td>
    <td align="center" width="25%"><a href="./docs/engineering/poster/cats/cat_storyteller.png"><img src="./docs/engineering/poster/cats/cat_storyteller.png" width="120" alt="A calico storyteller holding an open lavender storybook"></a><br><strong>The storyteller</strong><br><sub>Calico</sub><br><sub><code>/tell-a-story</code></sub></td>
    <td align="center" width="25%"><a href="./docs/engineering/poster/cats/cat_clipboard.png"><img src="./docs/engineering/poster/cats/cat_clipboard.png" width="120" alt="A black-and-white tuxedo cat with a mint clipboard"></a><br><strong>The checker</strong><br><sub>Tuxedo</sub><br><sub><code>verify</code><br><code>test-audit</code></sub></td>
    <td align="center" width="25%"><a href="./docs/engineering/poster/cats/cat_detective.png"><img src="./docs/engineering/poster/cats/cat_detective.png" width="120" alt="A silver tabby detective with a magnifying glass"></a><br><strong>The detective</strong><br><sub>Silver tabby</sub><br><sub><code>diagnosing-bugs</code></sub></td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td align="center" width="33%"><a href="./docs/engineering/poster/cats/cat_shield.png"><img src="./docs/engineering/poster/cats/cat_shield.png" width="120" alt="A brown tabby guard with a teal shield"></a><br><strong>The guard</strong><br><sub>Brown tabby</sub><br><sub><code>code-review</code><br><code>security-review</code></sub></td>
    <td align="center" width="33%"><a href="./docs/engineering/poster/cats/cat_broom.png"><img src="./docs/engineering/poster/cats/cat_broom.png" width="120" alt="A Siamese cat with a lavender headscarf and a broom"></a><br><strong>The sweeper</strong><br><sub>Siamese</sub><br><sub><code>improve-codebase-architecture</code></sub></td>
    <td align="center" width="33%"><a href="./docs/engineering/poster/cats/cat_dizzy.png"><img src="./docs/engineering/poster/cats/cat_dizzy.png" width="120" alt="A blue-grey and apricot tortoiseshell cat with little stars overhead"></a><br><strong>The one who lost the thread</strong><br><sub>Dilute tortoiseshell</sub><br><sub><code>refocus</code><br><code>handoff</code><br><code>takeover</code></sub></td>
  </tr>
</table>

- **The teacher** knows the map. Type `/vibe` when you do not want to think about which skill comes next, and `/askcat` when you want the whole kit explained on one page in plain words.
- **The calico storyteller** listens to your story, asks about consequential gaps, and preserves your exact words in a confirmed `story.md`.
- **The checker** does not trust green. `verify` boots the app and walks the acceptance criteria with a screenshot per verdict; `test-audit` rewrites every test as a business claim and mutates the code to see whether the tests notice.
- **The detective** never guesses. `diagnosing-bugs` refuses to theorise until there is a command that goes red on the bug, then works the six phases in order.
- **The guard** reads the diff twice, once for standards and once for agreed behavior, and brings the security checklist whenever the change touches something the internet can reach.
- **The sweeper** comes by every few days. `improve-codebase-architecture` finds the modules where one change means seven file hops and grills you through fixing one.
- **The one who lost the thread** helps you return to work. `refocus` checks the relevant originals, `handoff` prepares a move and `takeover` recovers the work in a fresh session.

## What this fork adds

This fork ships 43 skills. The following 16 originated here.

| Skill | Why it was missing |
| --- | --- |
| [`fresh-agent`](./skills/engineering/fresh-agent/SKILL.md) | Streamline bloated AGENTS.md files: remove proven stale guidance, merge repeated rules, and reorganize instructions while preserving effective constraints and approvals. |
| [`to-plan`](./skills/engineering/to-plan/SKILL.md) | Trace each requirement from its source to the design, evidence and ticket guidance. Separate the governing revision from readiness. See the [coverage example](./docs/examples/plan-coverage.md). |
| [`fresh-code`](./skills/engineering/fresh-code/SKILL.md) | Recheck unchanged behavior with a newer model. Separate reproduced bugs, concrete improvements and unresolved questions. Hand selected IDs to `/to-plan`. |
| [`fresh-spec`](./skills/engineering/fresh-spec/SKILL.md) | Refresh an existing spec from current code evidence, retaining unmet requirements and flagging unresolved differences. |
| [`vibe`](./skills/engineering/vibe/SKILL.md) | Upstream has `ask-matt`, a router over all twenty-seven upstream skills. A solo developer needs a smaller map with a default at every fork, plus a First run card and a "where was I" block for coming back after two weeks |
| [`tell-a-story`](./skills/engineering/tell-a-story/SKILL.md) | Records the user-authored product experience, constraints, concepts and mental model without rewriting it; saves a confirmed story for acceptance |
| [`match-story`](./skills/engineering/match-story/SKILL.md) | Check readiness without repeating settled decisions. Optionally discuss the technical route and verify that it preserves the story. |
| [`setup-feedback-loops`](./skills/engineering/setup-feedback-loops/SKILL.md) | `tdd` runs tests, `verify` boots the app, `diagnosing-bugs` reads logs. Nothing wired those up or proved they could fail |
| [`verify`](./skills/engineering/verify/SKILL.md) | A green suite is not a working app. Someone has to run it and walk the acceptance criteria with evidence |
| [`test-audit`](./skills/engineering/test-audit/SKILL.md) | Agent-written tests pass by construction. Rendering them as business claims and probing with mutants is the only check a non-tester can actually make |
| [`security-review`](./skills/engineering/security-review/SKILL.md) | Solo-built apps ship the same five holes. A conditional third sub-agent of `code-review` |
| [`story-verify`](./skills/engineering/story-verify/SKILL.md) | Check the user experience against the original story even when every ticket passes. |
| [`refocus`](./skills/engineering/refocus/SKILL.md) | Recover the active task and return point after a detour or context loss. |
| [`takeover`](./skills/productivity/takeover/SKILL.md) | `handoff` needs the old session to be alive and cooperative. `takeover` is the other end of the bridge: rebuild from an export, ID, URL or handoff file, and confirm before continuing |
| [`askcat`](./skills/productivity/askcat/SKILL.md) | `teach` pointed at the kit itself: one HTML page, every installed skill, plain words, cats |
| [`cattytest`](./skills/engineering/cattytest/SKILL.md) | The gates the agent writes check what it understood; when the understanding is the bug, they all pass. A grilling session from your side of the screen that designs the cases that check what you *wanted*: the apple in the basket, not a green suite |

Also changed across the whole repo:

- **`implement-spec` is the recommended implementation chain.** Current plan and approved tickets → parallel `tdd` → integration → `verify` → `test-audit` → `code-review` (+ conditional `security-review`) → tracker close-out → a Checks run ledger. FAILs and surviving mutants return to red-test repairs.
- **Every skill speaks gently and naturally.** A patient, attentive secretary-like manner, with the literal `喵！` at conversational paragraph boundaries. Commands, quotations, tables, and technical artifacts stay exact; evidence and confirmation gates stay strict. The rule travels with each skill and is written into setup output; the [shared conversation policy](./.agents/conversation-style.md) and automated checks prevent drift.
- **Routing and onboarding are checked for omissions.** `/vibe` accounts for every promoted skill and handles stories, guides, and session care before setup; `/askcat` deduplicates actual files and validates cards and picker targets instead of trusting an old count or list.
- **Every skill is host-neutral.** No Claude-only tool names anywhere. Skills say *Invoke the "X" skill*, which is the Skill tool in Claude Code, a skill reference in Codex, and "read that SKILL.md" in Pi or anything else (see [`.agents/invocation.md`](./.agents/invocation.md)).
- **Skills are written in English; the agent answers in your language.** No skill hard-codes an output language. Full `setup-cat-skills` setup writes a Language rule into your `CLAUDE.md` / `AGENTS.md`: reply in the language the user writes in, keep names, commands and paths unchanged.
- **The handbook and the poster.** [`WORKFLOW.md`](./skills/engineering/vibe/WORKFLOW.md) is the long form: the kit, the four lanes, the context rules, git in this workflow, what to do when the project gets big, and two sessions walked end to end. The poster above is the same thing on one page.

## Credits and license

This repository builds on [Matt Pocock](https://www.aihero.dev) and [mattpocock/skills](https://github.com/mattpocock/skills), forked at v1.2.3 and synchronized through v1.3.1 (4588b32). The 27 inherited skills include the setup workflow adapted into `/setup-cat-skills`. This fork adds 16 skills, the cats, the handbook and the workflow posters.

The design of `fresh-code` draws on the planning workflow in [shadcn/improve](https://github.com/shadcn/improve), review topics in [modernize-audit](https://github.com/charlesjones-dev/ai-agent-plugins/tree/main/plugins/ai-modernize) and reproduction practices in [QA Bug Hunter](https://github.com/MartinHar/qa-bug-hunter).

MIT licensed, same as upstream. The original copyright notice is kept in [`LICENSE`](./LICENSE). Askcat's embedded two-glyph marker font is derived from Noto Sans SC and retains its [SIL OFL 1.1 license](./skills/productivity/askcat/assets/OFL.txt), also included in generated HTML.

## Reference

These split on one axis: who can invoke them. **User-invoked** skills are reachable only when you type them (e.g. `/grill-me`); their job is to orchestrate. **Model-invoked** skills can be invoked by you _or_ reached for automatically by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one.

### Engineering

Skills I use daily for code work.

**User-invoked**

- **[retro](./skills/engineering/retro/SKILL.md)**: Review a coding session and propose improvements to the agent environment: navigation, checks, standards, tooling, and instruction quality.
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**: Recommended build entry for a plan and approved tickets. Schedule ready tickets in parallel worktrees, integrate on one branch, then verify, audit tests, review, and close out the tracker with a checks ledger.
- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**: Ask which skill or flow fits your situation. A router over the user-invoked skills in this repo.
- **[vibe](./skills/engineering/vibe/SKILL.md)**: Solo developer's dispatcher: puts you on one of four lanes (build, fix, review, tidy), sizes the work, and names the exact next command. A curated subset of the map for one person working alone.
- **[tell-a-story](./skills/engineering/tell-a-story/SKILL.md)** saves your confirmed words verbatim and offers `/match-story` once. You decide whether to continue.
- **[match-story](./skills/engineering/match-story/SKILL.md)** checks the story, offers one optional technical discussion and hands decisions, proposals and outstanding blockers to planning.
- **[refocus](./skills/engineering/refocus/SKILL.md)** recovers the current goal and progress after interruptions or compaction. It uses the index when available and confirms where to resume.
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)** asks about decisions that change the result or its acceptance, recording stable terms and hard-to-reverse choices in the glossary and ADRs.
- **[triage](./skills/engineering/triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[setup-cat-skills](./skills/engineering/setup-cat-skills/SKILL.md)** sets up a project index and tracker, starts quick local work or rebuilds navigation.
- **[setup-feedback-loops](./skills/engineering/setup-feedback-loops/SKILL.md)**: Audit and wire the feedback loops the other skills spend (typecheck, lint, tests, formatter, smoke test, dev logs, browser, pre-commit guardrail), prove each one goes red, and record the commands in `docs/agents/feedback-loops.md`. Run once per repo, again when the stack changes.
- **[to-plan](./skills/engineering/to-plan/SKILL.md)** writes a self-contained development plan. It follows and updates an existing index. Small projects can use the plan alone.
- **[to-spec](./skills/engineering/to-spec/SKILL.md)** publishes a traditional specification when explicitly needed.
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)** checks tickets against the current plan for missing outcomes and extra requirements. The agent reviews dependencies and test boundaries. You decide whether to publish at that size.
- **[implement](./skills/engineering/implement/SKILL.md)**: Compatibility entry for existing calls; prefer `/implement-spec` for new builds.
- **[cattytest](./skills/engineering/cattytest/SKILL.md)**: Design the test cases that prove the software did what you wanted, from your side of the screen: what a person does, with what data, and what must be true in the world afterwards. Not the agent's gates. Ends in a test-cases sheet `verify` walks and you can run by hand.
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**: Plan a huge chunk of work, more than one agent session can hold, as a shared map of decision tickets on the issue tracker, and resolve them one at a time until the way to the destination is clear.

**Model-invoked**

- **[pr](./skills/engineering/pr/SKILL.md)**: Write a concise PR body with a visual summary, before/after evidence, and the reversibility and scope of the merge.
- **[fresh-agent](./skills/engineering/fresh-agent/SKILL.md)**: Streamline bloated AGENTS.md files: remove proven stale guidance, merge repeated rules, and reorganize instructions while preserving effective constraints and approvals.
- **[fresh-code](./skills/engineering/fresh-code/SKILL.md)** Revisit existing code, reproduce bugs and rank improvements for a separate planning pass.
- **[fresh-spec](./skills/engineering/fresh-spec/SKILL.md)**: Refresh an existing spec from current code evidence, retaining unmet requirements and flagging unresolved differences.
- **[prototype](./skills/engineering/prototype/SKILL.md)**: Build a throwaway prototype to answer a design question, either a single shareable HTML file for state/logic questions, or several radically different UI variations toggleable from one route.
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug → minimise → hypothesise → instrument → fix → regression-test.
- **[research](./skills/engineering/research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo, run as a background agent.
- **[tdd](./skills/engineering/tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model: challenge terms against the glossary, stress-test with edge-case scenarios, and update `GLOSSARY.md` and ADRs inline.
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface.
- **[story-verify](./skills/engineering/story-verify/SKILL.md)** checks the actual experience against the confirmed story at any stage. It reports drift and missing proof in chat without making changes.
- **[verify](./skills/engineering/verify/SKILL.md)** runs the product and gathers evidence per criterion. Technical results and story findings stay separate.
- **[security-review](./skills/engineering/security-review/SKILL.md)**: Check a diff for the five security failures solo-built apps actually ship: secrets in the bundle, routes without per-record authorisation, unvalidated input, data access that bypasses RLS, unaudited dependencies. A conditional third sub-agent of `code-review`.
- **[test-audit](./skills/engineering/test-audit/SKILL.md)**: Do the tests behind a change protect the business logic or only pass? Translates each test into a plain-language claim the domain expert can judge, maps claims to the acceptance criteria, and runs a targeted mutation probe. `implement-spec` calls it after `verify`.
- **[code-review](./skills/engineering/code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the current plan, ticket or spec?), run as parallel sub-agents so neither pollutes the other.
- **[wizard](./skills/engineering/wizard/SKILL.md)**: Generate an interactive bash wizard that walks a human through steps only they can perform: provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover.

### Productivity

General workflow tools, not code-specific.

**User-invoked**

- **[askcat](./skills/productivity/askcat/SKILL.md)**: Build one HTML page where a cartoon cat explains every installed skill in plain words: what it does, when to type it, what a good run looks like, plus a "which one do I need?" picker and a first-run checklist. In your language.
- **[grill-me](./skills/productivity/grill-me/SKILL.md)**: Talk through a plan or design in patient, thorough rounds until every branch of the design tree is resolved.
- **[handoff](./skills/productivity/handoff/SKILL.md)** carries decisions, the purpose and location of available sources, progress and the next step into a fresh session. Conversation alone works.
- **[takeover](./skills/productivity/takeover/SKILL.md)** rebuilds the agreement from a record, checks available sources and current results, then waits for confirmation before continuing. No planning files are required.
- **[teach](./skills/productivity/teach/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for the one person who can, filled in async, or together over a meeting. It grills you about the send (who it's for, what you need back), not the subject.
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**: Fire this the moment a message doesn't land. The agent re-pitches it with the context you're missing, in plain words, in your language, using your `GLOSSARY.md` vocabulary.

**Model-invoked**

- **[grilling](./skills/productivity/grilling/SKILL.md)**: Interview the user patiently and thoroughly about a plan, decision, or idea until every branch of the design tree is resolved. The reusable interview primitive behind `grill-me`, `grill-with-docs`, `triage`, `wayfinder` and `improve-codebase-architecture`.
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.
