<p align="center">
  <strong>BASED ON <a href="https://github.com/mattpocock/skills">MATT POCOCK'S SKILLS</a></strong>
  <a href="https://github.com/mattpocock/skills/commit/4588b32ecab9ecc9fc8cc6b6c5e7d675b6004b0d">v1.3.1</a> ·
  <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="#what-cat-skills-does">Workflow and rationale</a> ·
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
| 05 | [`/to-plan`](./skills/engineering/to-plan/SKILL.md) | Save the design and checks in `plan.md`. Ready local work can also get a feature list. |
| 06 | [`/to-tickets`](./skills/engineering/to-tickets/SKILL.md) for ticket projects | Approve the breakdown before publication. Skip this step when the feature list tracks the work. |
| 07 | [`/implement-spec`](./skills/engineering/implement-spec/SKILL.md) | Start once with a feature list or approved tickets. Dependencies determine what runs next. |
| 08 | Technical checks | Run tests, use [`verify`](./skills/engineering/verify/SKILL.md) to observe behavior, audit coverage and review the code. |
| 09 | Original story check · [`/story-verify`](./skills/engineering/story-verify/SKILL.md) | Compare the evidence with the confirmed story. You can also run this read-only check at any time. |
| 10 | Update delivery status | Record list evidence or close accepted tickets. Keep missing outcomes and unresolved checks visible. |
| 11 | Next iteration | If the intended experience changes, revisit the story. Revise the plan before updating its list or tickets. |

</details>

Cat Skills is a Vibe Coding workflow for one developer working with an agent. You can pick up a project in a new session without having to explain the product, the engineering decisions and the acceptance checks all over again. It works with Codex, Pi, Claude Code and other agents that read `SKILL.md`.

<p align="center">
  <a href="#what-cat-skills-does">Why this workflow</a> ·
  <a href="#from-story-to-delivery">From story to delivery</a> ·
  <a href="#the-workflow-at-a-glance">Four ways to start</a> ·
  <a href="#meet-the-cats">Meet the cats</a> ·
  <a href="#reference">All skills</a>
</p>

## What Cat Skills does

Imagine asking an agent for a small backup tool.

> Back up my project to a second drive every night. If this computer dies, I want to restore the latest usable copy on a new computer and get back to work.

A few weeks later, every ticket is closed and every test passes. You try **Restore** on a replacement computer. The screen says, "Confirm on your old computer." Everyone checked that the backup was written. Nobody tried to recover without the machine that made it.

**Cat Skills is designed to catch that mistake before you need the backup.** When an agent writes the plan, the code and the tests, a misunderstanding in the plan can survive every check. That's why we keep your original words and compare them directly with what happened when someone used the product.

You describe the result and decide which trade-offs you can live with. The agent investigates the code, evaluates approaches, plans the work, builds it and collects evidence. Four records let you check what happened even if a different model takes over tomorrow.

| Question | Where to look | Why keep it separate? |
| --- | --- | --- |
| What did you originally want to do? | Confirmed `story.md` and your corrections | If "this computer dies" disappears from the tickets, those words are still available at acceptance. |
| What did we agree to build and how? | Active revision of `plan.md` | A new agent can distinguish product commitments and required architecture from implementation choices it can adapt. |
| Which work can proceed and what is waiting on it? | The feature list or approved tickets and their dependencies | Independent work can start together. List order alone creates no dependencies. |
| What can you actually do with this build? | Observations tied to the build and the `Checks run` record | You can tell whether the code landed, whether the tests passed and whether you could finish the task. |

This fork builds on [Matt Pocock's Skills](https://github.com/mattpocock/skills). We use his test-driven development, domain modeling and code review practices throughout the workflow, with original story checks and session recovery for solo development. Thanks to [Matt](https://www.aihero.dev) for the foundation. [His newsletter](https://www.aihero.dev/s/skills-newsletter) covers the upstream work.

## From story to delivery

Follow the backup story through the FULL route in the illustration. **Start at the first step that still needs work.** A small change, an existing plan or a set of approved tickets each has a [shorter route](#the-workflow-at-a-glance).

### 01 Decide what the project needs to remember

Run [`/setup-cat-skills`](./skills/engineering/setup-cat-skills/SKILL.md). It preselects A and waits for your choice. **FULL and QUICK determine how the project keeps records. The size of each change determines how many steps you need.**

- **A · FULL** suits ongoing projects. After you review and approve the setup, the agent configures tracking, guidance for domain docs and an index. The root instructions (`AGENTS.md` or the project's equivalent) point to the index, typically `docs/plans/index.md`. Months later, you can see which plan governs, which one it replaced and where to find the story, architecture decisions and tickets.
- **B · QUICK** suits a short local job. `/setup-cat-skills quick` reuses a compatible tracker or creates just `docs/agents/issue-tracker.md`. Tickets wait for approval. Git worktrees wait for execution. A small project can run without an index.
- **Existing project with missing links?** Use `/setup-cat-skills rebuild`. Review and approve the proposed repairs to the index and root pointer. The existing tracker, human notes and verifiable history stay in place.

You can tell the story, write a plan and preview tickets before setup. You need a tracker to publish or execute tickets. If the project lacks reliable build, test or run commands, [`/setup-feedback-loops`](./skills/engineering/setup-feedback-loops/SKILL.md) can set them up and demonstrate that they catch failures.

### 02–04 Tell the story and resolve the gaps that matter

[`/tell-a-story`](./skills/engineering/tell-a-story/SKILL.md) lets you describe the experience in your own words. The agent organizes your entries, keeps the questions that give short answers meaning and saves your exact words after confirmation. Later corrections apply only to the passages you change. That preserves "if this computer dies" even if a later design only talks about writing backups.

Unless you've already chosen the next step, the agent offers [`/match-story`](./skills/engineering/match-story/SKILL.md) once. Can someone get from the starting point to the intended result? Is there a credible way to build it? What would show that it worked? Product questions stop when all three are clear.

If you had only said "make a backup," the availability of the original computer during recovery might be worth asking about. The story above already answers that question. The agent can pass independent, confirmed work to planning and keep a record of each blocked item and why it is blocked.

**The technical discussion is optional.** Once some confirmed work is ready, `/match-story` offers one chance to discuss the approach. Go from the overall design to the details, checking each choice against the story. You can also leave the engineering choices to the agent and move on.

### 05 Write a plan another agent can use on its own

[`/to-plan`](./skills/engineering/to-plan/SKILL.md) starts with your original goal, the code and prior architecture decisions. For consequential choices it checks existing capabilities and mature alternatives before proposing new code. The plan connects each commitment to its source, a stable ID, a design, an acceptance check and guidance for tickets. A fresh agent can draft the tickets from `plan.md` alone.

For example, the plan might give nightly backup the ID `REQ-01` and recovery without the old computer `REQ-02`. If the next ten messages are about scheduling, the agent still has to account for `REQ-02`. The check for recovery ends when you can open the restored project and get back to work.

**Make the architecture useful on the next change.** Suppose the project requires one module to decide which backup is usable. When you add a command-line restore option, check that it honors that module's decision. The app and the command line might pick the same file today even if one has copied the rule and will fall behind on the next fix. When responsibilities, dependencies or state ownership change, the plan shows the affected paths in a Mermaid diagram and links the relevant decisions.

**Give each extra safeguard a reason.** What risk remains after the existing protections? What would the extra step cost someone trying to use the product or recover from a failure? Repeating one assumption in code, tests and notes gives it no extra weight. Keep required protections and design a recovery path that still works when the original computer is gone.

The plan records which revision governs separately from which outcomes are ready. Only ready work in the active revision advances to a list or tickets. A new draft leaves the active plan in place. Blocked promises stay visible in the coverage audit. Saving a plan updates its entry in an existing writable index. No index is required. [See a coverage example](./docs/examples/plan-coverage.md).

**Choose one execution record.** For local work, an active plan with ready outcomes calls [`/to-list`](./skills/engineering/to-list/SKILL.md) when installed. It saves `feature_list.json` with observable checks and preserves valid results across revisions. Ask for the plan alone to skip it. Explicit ticket workflows, mandatory tracking and existing active tickets stay on the ticket route below.

With a current list, go straight to `/implement-spec .scratch/backup/feature_list.json`. Each first integration reports the integrated count separately from verified results. A session interrupted after integration can resume with the missing check. A stale plan reference needs reconciliation before execution.

### 06 For ticket projects, give each ticket a result you can demonstrate

[`/to-tickets`](./skills/engineering/to-tickets/SKILL.md) splits work by observable behavior. Suppose we already have an agreed backup format and a compatible sample. Here is one possible breakdown.

| Ticket | How to demonstrate it | Direct prerequisites |
| --- | --- | --- |
| 01 Scheduled backup (`REQ-01`) | A readable copy appears on the second drive at the agreed time without manual action. | None |
| 02 Restore on a new computer (`REQ-02`) | Restore the sample on a replacement computer while the original stays unavailable. | None, the sample exists |
| 03 Get back to work (both) | Use 02 to restore the latest usable copy actually produced by 01. Open the project on the replacement and resume work. | Output of 01 and restore capability from 02 |

The first two can be checked independently. The third catches a failure that only appears when they work together. The agent checks the breakdown against the plan in both directions, looking for dropped promises and invented requirements. It checks the dependencies and chooses where to observe each result. Your usual decision is whether to publish at that ticket size. A preview makes no changes to the tracker.

### 07 Start the feature list or approved tickets once

For this example, run `/implement-spec .scratch/backup/plan.md`. Substitute the actual path. [`/implement-spec`](./skills/engineering/implement-spec/SKILL.md) reads the plan directly and also supports existing, current specs. Use [`/to-spec`](./skills/engineering/to-spec/SKILL.md) only when you need a separate published specification.

The coordinating agent keeps the dependency graph and progress together. Ready tickets run in isolated Git worktrees, in parallel when permitted and available, otherwise one at a time. Workers use [`tdd`](./skills/engineering/tdd/SKILL.md) to expose a missing behavior with a failing test and then make the smallest change that passes it. Before merging into the shared integration branch, the coordinator checks that affected paths still honor binding architecture decisions.

- Each ticket's first integration gets an immediate progress update. At `Integrated 2/3`, ticket 03 can start if 01 and 02 have landed. Repairs never count twice. Final acceptance is still ahead.
- By default, after three consecutive attempts on the same obstacle without measurable progress, the agent checks who needs the result. It skips a stalled ticket only if the failure is safely isolated and no unfinished ticket depends on it. The ticket stays open and in the total.
- If work depends on it or the impact is uncertain, the whole run pauses. The agent preserves the work and reports the dependency chain, attempts and next action. A run with skipped or blocked work is partial.

### 08–10 Check the build and the original experience separately

**Technical acceptance** checks the integrated build. Alongside typechecking and the full test suite, the agent asks these questions.

| Check | What does it establish? |
| --- | --- |
| [`verify`](./skills/engineering/verify/SKILL.md) | Can a person or caller use the running product? What do screenshots, command output or responses actually demonstrate? |
| [`test-audit`](./skills/engineering/test-audit/SKILL.md) | Which business rules do the tests protect? Do they fail when key logic is deliberately broken? Read the `Claims` list to catch an assumption shared by the code and the tests. |
| [`code-review`](./skills/engineering/code-review/SKILL.md) | Does the integrated change respect the agreement, coding standards and architecture? Changes to authorization, routes, data access, environment variables or dependencies also trigger [`security-review`](./skills/engineering/security-review/SKILL.md). |

**Story acceptance** gets its own verdict. For a confirmed story, `verify` passes its observations to [`/story-verify`](./skills/engineering/story-verify/SKILL.md) for comparison with your original words and corrections. You can run it on its own at any time. It reads existing evidence and reports in chat only. It never launches the app, edits files or closes tickets.

In our example, a demonstrated nightly backup earns `MATCH`. Requiring approval on the dead computer earns `DRIFT` for recovery. If nobody tried the replacement computer and there is no evidence, that outcome is `UNVERIFIABLE`. Work still acknowledged as unfinished is `PENDING`. Several verdicts can apply to different parts of the same story.

**Close out against the evidence.** A confirmed defect goes back to a failing test. After repairs, the agent repeats affected checks on the latest integrated build. Repeated suggestions to tighten safeguards still need independent support. The coordinator records results, evidence gaps and blockers in `Checks run` and closes only accepted work. Pushes, PRs and merges to the default branch follow the project's authorization rules. Work without a story uses the existing technical checks.

### 11 Resume where the mismatch began

| What happened? | Where to pick up |
| --- | --- |
| You changed your mind about the experience | Confirm the affected story entries, then update the plan and related tickets. |
| The story promised recovery, but the plan covers only backups | Use `/to-plan` to restore the missing outcome and acceptance check, then review the tickets. |
| The plan is correct, but the tickets omit recovery | Use `/to-tickets` to fill the gap while preserving existing tickets and accepted work. |
| The tickets require recovery, but it fails | Fix the implementation within the authorized scope and collect new evidence. Keep the agreed checks. |

In the backup story, the proof that closes the gap is a successful restore on a replacement computer with the original offline. Open the recovered project and resume work. That is the moment the tool has done the job you asked for.

When revising the same change, keep requirement IDs, the reason for the revision and evidence that still applies. Fully delivered or replaced plans become history. New work gets its own plan with links to decisions that still apply. The next agent can see both why a choice was made and whether it still governs.

## The workflow at a glance

If you are unsure where to begin, run [`/vibe`](./skills/engineering/vibe/SKILL.md) in the project, optionally followed by your goal. It reads the relevant files and gives you a route, the next command, what follows and whether to change sessions. With tickets in flight, a bare `/vibe` first recovers your progress. You start the steps marked user-invoked.

Once `/implement-spec` is running, keep the coordinating session open. It carries the plan, progress and checks across tickets. A side question can be answered without changing the scope.

| What you need | Where to start | Why |
| --- | --- | --- |
| Build a feature | Use `/tell-a-story` if the experience is unclear. Start at `/to-plan` for a settled idea, `/to-tickets` to prepare issues or `/implement-spec` for a current list or approved tickets. | Reuse decisions you already made. |
| Fix a failure | If you know the cause, start with a regression test using `tdd`. For a flaky or unexplained bug, [`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md) finds a reliable way to reproduce it. | A repeatable failure tells you whether the fix worked. |
| Review a change | Use `/code-review main` to check the branch against its base. Use [`/pr`](./skills/engineering/pr/SKILL.md) to draft the PR body. | Changes that work separately can violate a shared rule when combined. |
| Tidy the codebase | If a small change keeps touching many modules, use [`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) to find out why and choose where to intervene. | Seeing which responsibilities are tangled helps you decide whether a refactor is worthwhile. |

**Size the Build route to the change.** Even a long-running FULL project has small jobs.

- **S**. You can describe the behavior and its check in one sentence. Ask the agent to test first, implement it and try any user-visible result.
- **M**. It fits one sitting but needs a design decision. A short plan and one ticket may be enough.
- **L**. It spans sessions. Keep the plan, dependencies and evidence together so another agent can take over. If many decisions are still open, [`/wayfinder`](./skills/engineering/wayfinder/SKILL.md) helps work through them once the destination is clear.

### When a conversation drifts

- **A side question took over.** [`/refocus`](./skills/engineering/refocus/SKILL.md) checks the goal and progress, sets side topics aside and waits for you to confirm where to resume. If the context is nearly full, carry this summary through compaction.
- **You are changing windows or tools.** [`/handoff`](./skills/productivity/handoff/SKILL.md) records decisions, paths, revisions and the stopping point. If the old session is gone, [`/takeover`](./skills/productivity/takeover/SKILL.md) reconstructs the work from available records, verifies progress and waits for confirmation. A conversation alone can work when there is no story, plan or ticket.
- **The index and the progress report disagree.** Follow the root pointer, open the actual plan and tickets and check integration commits and results. The index tells you where to look. A recent filename or a "done" label alone proves little. Make sure a new environment can read the originals.

### Standalone tools

| Your question | A useful skill |
| --- | --- |
| What is installed? What else can help? | [`/askcat`](./skills/productivity/askcat/SKILL.md) builds a browsable guide to the actual installation. [`/ask-matt`](./skills/engineering/ask-matt/SKILL.md) covers the full collection. |
| How can I explore a design decision? | Use [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) for a deeper discussion or [`/prototype`](./skills/engineering/prototype/SKILL.md) when you need to try it. Bring the decision back to the plan. |
| I know what I want. How would I check it? | [`/cattytest`](./skills/engineering/cattytest/SKILL.md) turns your experience into acceptance cases that `verify` can walk. |
| Can I keep a checklist across sessions without a tracker? | [`/to-list`](./skills/engineering/to-list/SKILL.md) saves observable outcomes and verification status in `feature_list.json`. See the [feature list guide](./docs/engineering/to-list.md). Run the list with `/implement-spec` when ready. |
| Can a newer model revisit existing code? | [`/fresh-code`](./skills/engineering/fresh-code/SKILL.md) separates reproduced bugs, evidence-backed improvements and open questions. You choose which IDs go into `/to-plan`. |
| What if instructions grow or old specs go stale? | [`/fresh-agent`](./skills/engineering/fresh-agent/SKILL.md) trims instructions while preserving explicit approvals. [`/fresh-spec`](./skills/engineering/fresh-spec/SKILL.md) updates stale facts while keeping unmet requirements visible. |
| Why do we keep missing the same thing? | [`/retro`](./skills/engineering/retro/SKILL.md) uses the session record to suggest checks, guidance or rules for you to choose from. |

<details>
<summary><strong>See all four routes on the seven-cat poster</strong></summary>

<p align="center">
  <a href="./docs/engineering/vibe-workflow-poster.png">
    <img src="./docs/engineering/vibe-workflow-poster.png" alt="Vibe Coding poster with four development routes, acceptance checks, session handoffs and maintenance" width="900">
  </a>
</p>

[Open the full-size poster](./docs/engineering/vibe-workflow-poster.png) · [View the drawing script](./docs/engineering/poster/build_poster.py)

</details>

The [full handbook](./skills/engineering/vibe/WORKFLOW.md) also covers your first run, prototypes, Git branches and how to split a large project.

## Upstream refresh

Synced from Matt Pocock's `v1.3.1` through commit `4588b32` on 2026-10-06. The inherited collection now uses `GLOSSARY.md` / `GLOSSARY-MAP.md`; existing configured `CONTEXT.md` sources remain supported. `implement-spec`, `pr`, and `retro` are promoted and available in the plugin. Upstream retired `resolving-merge-conflicts`; its source is archived outside the shipped set. [The sync record](./.agents/upstream-sync.md) lists the preserved fork behavior and scope.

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

Run these commands **one at a time in your agent**. Use the paths it returns, especially if your project has its own layout. If you already have approved tickets and a configured tracker, go straight to `/implement-spec` with their source.

**Local feature list**

Run each command separately. A settled small task can start with `/to-list`. A list needs no tracker. If generation was unavailable, prepare the list before executing.

```text
/to-plan .scratch/backup/story.md
/implement-spec .scratch/backup/feature_list.json
```

**FULL · follow the backup example**

```text
/setup-cat-skills
/tell-a-story
/match-story .scratch/backup/story.md
/to-plan .scratch/backup/story.md for ticket tracking
/to-tickets .scratch/backup/plan.md
/implement-spec .scratch/backup/plan.md
```

Choose **A**, review the setup and approve it before writing. Tell the [backup story](#what-cat-skills-does) and confirm the wording. You can skip matching when the experience is settled. If you discuss the design, carry those decisions into planning too. Review and approve the ticket breakdown before publication. Start execution once the approved tickets are available. The agent handles the checks and reports any missing evidence.

**QUICK · one small local task**

```text
/setup-cat-skills quick
/to-tickets <settled task or existing plan>
/implement-spec <approved ticket path or plan reference>
```

With the QUICK local tracker, a single self-contained ticket can include its plan when the outcome, scope, constraints and proof are settled and no plan or spec already governs. Local tickets default to `.scratch/<change>/issues/`. Git needs a base commit before execution can create worktrees. The original checkout holds the progress records.

### 3. Ask for the next step with `/vibe`

| Try | What to expect |
| --- | --- |
| `/vibe` | A first-run walkthrough in a new project, or a reminder of where you left off when tickets are in progress. |
| `/vibe add CSV export` | A route based on this project and a concrete next step. |
| `/story-verify .scratch/backup/story.md` | A read-only comparison with the available evidence, including anything you still need to observe. |
| `/askcat` | A guide to the skills actually installed on this machine. |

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

This fork ships 44 skills. The following 17 originated here.

| Skill | Why it was missing |
| --- | --- |
| [`fresh-agent`](./skills/engineering/fresh-agent/SKILL.md) | Streamline bloated AGENTS.md files: remove proven stale guidance, merge repeated rules, and reorganize instructions while preserving effective constraints and approvals. |
| [`to-plan`](./skills/engineering/to-plan/SKILL.md) | Trace each requirement from its source to the design, evidence and ticket guidance. Separate the governing revision from readiness. See the [coverage example](./docs/examples/plan-coverage.md). |
| [`to-list`](./skills/engineering/to-list/SKILL.md) | Keep a verifiable list of outcomes across sessions. Recheck affected evidence when the agreement changes. |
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

- **`/implement-spec` runs the approved work.** It coordinates implementation, integration and technical checks. For story-led work it also checks the original experience before closing accepted tickets. The final `Checks run` record shows outstanding work and missing evidence.
- **Every skill speaks gently and naturally.** A patient, attentive secretary-like manner, with the literal `喵！` at conversational paragraph boundaries. Commands, quotations, tables, and technical artifacts stay exact; evidence and confirmation gates stay strict. The rule travels with each skill and is written into setup output; the [shared conversation policy](./.agents/conversation-style.md) and automated checks prevent drift.
- **Routing and onboarding are checked for omissions.** `/vibe` accounts for every promoted skill and handles stories, guides, and session care before setup; `/askcat` deduplicates actual files and validates cards and picker targets instead of trusting an old count or list.
- **Every skill is host-neutral.** No Claude-only tool names anywhere. Skills say *Invoke the "X" skill*, which is the Skill tool in Claude Code, a skill reference in Codex, and "read that SKILL.md" in Pi or anything else (see [`.agents/invocation.md`](./.agents/invocation.md)).
- **Skills are written in English; the agent answers in your language.** No skill hard-codes an output language. Full `setup-cat-skills` setup writes a Language rule into your `CLAUDE.md` / `AGENTS.md`: reply in the language the user writes in, keep names, commands and paths unchanged.
- **The handbook and the poster.** [`WORKFLOW.md`](./skills/engineering/vibe/WORKFLOW.md) is the long form: the kit, the four lanes, the context rules, git in this workflow, what to do when the project gets big, and two sessions walked end to end. The poster above is the same thing on one page.

## Credits and license

This repository builds on [Matt Pocock](https://www.aihero.dev) and [mattpocock/skills](https://github.com/mattpocock/skills), forked at v1.2.3 and synchronized through v1.3.1 (4588b32). The 27 inherited skills include the setup workflow adapted into `/setup-cat-skills`. This fork adds 17 skills, the cats, the handbook and the workflow posters.

The feature list in `to-list` draws on [Anthropic’s work on long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents).

The design of `fresh-code` draws on the planning workflow in [shadcn/improve](https://github.com/shadcn/improve), review topics in [modernize-audit](https://github.com/charlesjones-dev/ai-agent-plugins/tree/main/plugins/ai-modernize) and reproduction practices in [QA Bug Hunter](https://github.com/MartinHar/qa-bug-hunter).

MIT licensed, same as upstream. The original copyright notice is kept in [`LICENSE`](./LICENSE). Askcat's embedded two-glyph marker font is derived from Noto Sans SC and retains its [SIL OFL 1.1 license](./skills/productivity/askcat/assets/OFL.txt), also included in generated HTML.

## Reference

These split on one axis: who can invoke them. **User-invoked** skills are reachable only when you type them (e.g. `/grill-me`); their job is to orchestrate. **Model-invoked** skills can be invoked by you _or_ reached for automatically by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one.

### Engineering

Skills I use daily for code work.

**User-invoked**

- **[retro](./skills/engineering/retro/SKILL.md)**: Review a coding session and propose improvements to the agent environment: navigation, checks, standards, tooling, and instruction quality.
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)** runs a feature list or approved tickets, integrates by dependency, checks architecture and verifies the result against the agreement.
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
- **[to-plan](./skills/engineering/to-plan/SKILL.md)** writes the self-contained plan, maintains an existing index and can prepare a companion feature list for ready work.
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
- **[to-list](./skills/engineering/to-list/SKILL.md)** creates or revises a JSON checklist from a plan, current spec or settled small task. It preserves IDs and applicable evidence.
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
