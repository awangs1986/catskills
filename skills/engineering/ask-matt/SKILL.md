---
name: ask-matt
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---

# Ask Matt

You don't remember every skill, so ask.

A **flow** is a path through the skills. Most paths run along one **main flow**, and situational **on-ramps** merge onto it. Everything else is standalone, or a vocabulary layer that runs underneath.

**Working alone?** **`/vibe`** is a pre-decided subset of this map for one developer with no team process: four lanes (build, fix, review, tidy), a sizing question, and a route card naming the next command. It covers the main flow, the bug on-ramp, and codebase health, and deliberately leaves out `triage`, `to-questionnaire` and `wizard` (with `wayfinder` brought back for multi-session decisions). Send solo users there first; send them back here the moment other people enter the picture.

## The main flow: idea → ship

The route most work travels. You have an idea and want it built.

1. For a story-led change, offer **`/match-story`** if the user wants a readiness check. Go straight to **`/to-plan`** when requested. Reserve **`/grill-with-docs`** for broader design discussions, or **`/grill-me`** without a workspace. Keep release-specific choices in the discussion. Lasting vocabulary and qualifying architectural decisions go into `GLOSSARY.md` and ADRs.
2. If a decision needs running code, try a prototype. Use **`/handoff`** to carry the question and answer between sessions.
   - **`/handoff`** out, then open a fresh session against that file,
   - **`/prototype`** to answer the question with throwaway code,
   - **`/handoff`** back what you learned, and reference it from the original idea thread.
3. **Prepare and execute the build.** Use `/implement-spec` with one feature list or approved tickets for the change. A single item is enough.
   - **Agreement ready or plan out of date** → **`/to-plan`**. Follow the plan index in the root agent instructions to recover related work after compaction. Update an existing index on save. A plan works alone. Tie each outcome to its owner, binding requirements, adjustable design and proof. Prefer proven reuse. Diagram structural changes and identify delivery risks. Preserve IDs and use the coverage audit to spot missing work. Only the ready scope of the active revision can advance. No tracker or separate spec is needed.
   - **Local feature list** → When installed, `/to-list` prepares `feature_list.json` during a ready `/to-plan` save or separately for a settled task. Start `/implement-spec <list path>` directly. No tracker setup. A stale list goes back to `/to-list`. Do not open tickets for the same work.
   - **Ticket workflow, tickets missing or incomplete** → **`/to-tickets <plan reference>`**. The current plan alone supports drafting in a fresh session. Keep blocked IDs visible. The agent checks for omissions, extra requirements, real dependencies and test boundaries. The user can approve publication at the proposed ticket size in one answer.
   - **Run all approved tickets for one change** → **`/implement-spec`**. It can discover the active plan from tickets or project files, then fall back to a current spec. Pass through an explicit source. When several changes fit, help the user select one. Skip another planning interview.
   - **A tiny concrete behavior with no planning questions** → `tdd` directly remains enough.

   Each integration gets an `integrated/total` update. A stalled ticket stays open. Skip it only when safely isolated and no remaining work needs it. Otherwise pause the run, preserve work and report the blocked chain.

   Workers use `tdd` and fast checks. Check governed paths before integrating each affected ticket. The integrated result goes through typecheck and the full suite → `verify` → `test-audit` → `code-review` with conditional security review. Review the combined paths against prior decisions and authorized changes. Repair confirmed failures, mutation survivors and uncovered criteria, then repeat affected checks. The user reads the evidence and Claims. Accepted work closes through the tracker with a final Checks run record.

   `/implement` remains a compatibility command for an explicit old invocation. Read its source and retain the user's arguments when they choose it; recommend `/implement-spec` for new planned work.

   When the work goes up as a pull request, **`/pr`** shapes the body: the smallest visual that shows the change, before/after evidence that it works, and a one-way or two-way door call with the blast radius. It is model- or user-invoked. Its output is the body; publishing or merging follows the existing authorization for the task. This writing step can stand alone before tracker setup.

4. **`/retro`** closes the loop. After a build, and especially one that went sideways, it looks back over the current or specified session and suggests changes to the agent's **environment**, not the code: navigation pointers, automated checks, the coding standards `/code-review` enforces, steering files, tooling. It is user-invoked and presents candidates by severity for the user to choose before changes. Mechanical mistakes call for deterministic checks; judgement calls belong in coding standards. It works before tracker setup. A request to repair a live failure goes to the bug flow below; if the user also wants prevention, follow with the retrospective.

### Context hygiene

Keep the original discussion available while writing the plan. At the plan boundary, a fresh agent can use `/to-tickets` with the file alone. The `/implement-spec` coordinator reads the active plan and graph; keep it running across tickets while worker contexts stay isolated. A fresh coordinator after planning is optional, not a per-ticket clear loop. Run `/retro` in the session it's looking back on, before you clear; after clearing, point it at that session's log instead.

The limit on this is the **[smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone)**: the window (~150k tokens on state-of-the-art models) within which the model still reasons sharply. If a session approaches it before `/to-tickets`, don't push on degraded; `/compact` at the nearest phase boundary and carry on (see Phase boundaries).

## On-ramps

A starting situation that generates work, then merges onto the main flow.

- **You can picture the product but cannot write its requirements** → **`/tell-a-story`**. The user tells the story; the agent asks only about consequential gaps and saves the exact original entries with a category index in `story.md` after confirmation. After confirmation, expect one offer of `/match-story`. A direct request for `/to-plan` still wins. No setup needed.
- **Does the result still match the story?** **`/story-verify`** checks outcomes and added barriers without writes. `verify` gathers evidence. `/refocus` recovers a session.
- **You have a story and want to check readiness or discuss its technical approach** → **`/match-story <story reference>`**. Once the whole journey makes sense, can be delivered and has observable proof, product questions stop. Let `match-story` offer the technical round once. Preserve a choice already made. If accepted, the discussion moves from overall design to details and checks the route against the story. Carry the decisions and any blocked outcomes into `/to-plan`.

  For broader design exploration beyond the story, offer **`/grill-with-docs`** when requested. Go directly to **`/to-plan`** when the user wants the plan. Product drafts do not authorize ticket publication. Use **`/cattytest`** for designing proof cases.

- **Bugs and requests piling up** → **`/triage`**. It moves issues through triage roles and produces agent-ready issues, which feed a current plan and its execution graph for **`/implement-spec`**. Retain or prepare that plan pointer before orchestration.

  Triage is only for issues **you didn't create**: bug reports, incoming feature requests, anything that arrives raw. Tickets that `/to-tickets` produced are already agent-ready, so **don't triage them**.

- **Something's broken** → **`/diagnosing-bugs`**. For the hard ones: the bug that resists a first glance, the intermittent flake, the regression that crept in between two known-good states. It refuses to theorise until it has a **tight feedback loop** (one command that already goes red on *this* bug), then fixes with a regression test. Once the fix is in, run **`/retro`** in the same session to ask what would have prevented the bug; where the real finding is that there's no good seam to lock it down, that's a job for **`/improve-codebase-architecture`**.

- **A huge, foggy effort: a greenfield project or a huge feature build, too big for one session** → **`/wayfinder`**, the most cognitively demanding flow here. When the way from here to the destination isn't visible yet, it charts a **shared map** of **decision tickets** on the issue tracker and resolves them one at a time, producing **decisions, not deliverables**, until the fog is pushed back and the way is clear. Where **`/grill-with-docs`** sharpens an idea you can hold in one session, wayfinder is for the idea you can't, and it's slower and denser, so save it for exactly that, never a well-scoped feature.

  When the map clears, hand the linked decisions to **`/to-plan`**, then `/to-tickets` and `/implement-spec`. The decision map alone does not describe the implementation path or its acceptance checks. A tiny concrete change can use `tdd` directly.

## Codebase health

Not feature work, just upkeep.

- **`/improve-codebase-architecture`** runs whenever you have a spare moment to keep the codebase good for agents to operate in. It surfaces **deepening opportunities**; picking one _generates an idea_ you can take into the main flow at `/grill-with-docs`. It's the survey that finds the candidates; **`/codebase-design`** (below) is the bench you design the chosen one on.

- **`/fresh-agent`** streamlines AGENTS.md and related instructions that have accumulated over a long-running project. It edits the files to remove proven stale guidance, merge repeated rules, and group scattered instructions, then explains the changes. Effective constraints and explicit approvals remain. Use it for bloated project instructions; `/writing-for-agents` is the general authoring reference.
- **`/fresh-code`** reviews existing code, including potentially redundant safeguards, even without a diff. Revisit after model upgrades. Separate bugs, improvements and uncertainty. Only user-selected findings go to `/to-plan`. For a known failure use `diagnosing-bugs`.
- **`/fresh-spec`** refreshes an existing spec against current code with source evidence. It updates stale facts while retaining unmet requirements and recording unresolved differences. Use `/to-spec` only for an explicit published spec workflow, or `/refocus` to bring a drifting session back to that intent.

## Vocabulary underneath

Two model-invoked references that run *beneath* the other skills, each the single source of truth for its vocabulary. Reach for them directly when the **words**, not the process, are the problem; or let the skills above pull them in.

- **`/domain-modeling`**: sharpen the project's *domain* language: challenge a fuzzy term, resolve an overloaded word ("account" doing three jobs), record a hard-to-reverse decision as an ADR. It's the active discipline `/grill-with-docs` drives to keep `GLOSSARY.md` a clean glossary.
- **`/codebase-design`** is the deep-module vocabulary (module, interface, depth, seam, adapter, leverage, locality) for designing a module's *shape*: a lot of behaviour behind a small interface at a clean seam. `/tdd` and `/improve-codebase-architecture` both speak it.

## Phase boundaries

A **phase** is a chunk of work inside a session: the grilling, the implementation, the QA. At the **boundary** between two of them you have five options, and picking between them is the fuzziest decision in this whole map:

- **Continue**: stay put. Costs nothing, loses nothing.
- **`/clear`**: empty the window, when nothing here matters to what's next.
- **`/handoff`** writes a portable note for a new harness, directory, colleague or side task. It preserves decisions, each available source’s role and location, progress and the next action. Conversation alone is enough.
- **Subagent**: send a tightly-scoped task to its own window and get a report back.
- **`/compact`** compresses this context and seeds a fresh session with it. The **default**, at the bottom of the tree rather than the first reach.

Read [PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md) for the ordered tree: the five questions, the reasoning behind each branch, and why the primary-source cost makes **Continue** the one to rule out first. Make the decision **at** a boundary; mid-phase, continue or split the rest into subagents. If the session drifts, suggest **`/refocus`** in the same window. Its one-screen brief can seed a later `/compact`. The five options all assume the session is still open. When it isn't (quota gone, a crash, a window too long to trust, a record from another tool), **`/takeover`** in the fresh session reads the record, rebuilds the context itself, and confirms its understanding with you before touching anything; a handoff file, if one exists, is one of the records it reads rather than a summary it trusts.

## Standalone

Off the main flow entirely.

- **`/grill-me`**: the same patient, thorough interview as `/grill-with-docs`, but **stateless**: it saves nothing locally and builds no `GLOSSARY.md`. Reach for it when you are **not working in a working directory** (sharpening a plan, a design, a piece of writing, anything with no repo under it). If you are in a working directory, use `/grill-with-docs` instead: it runs the same interview and leaves a paper trail, so it is strictly the better one.
- **`/grilling`** is the interview primitive itself: rounds, the frontier, facts are the agent's job and decisions are yours. `/grill-me` and `/grill-with-docs` are the two named ways in, and `/triage`, `/wayfinder` and `/improve-codebase-architecture` all run it internally. Reach for it directly only when you want the interview with no wrapper around it.
- **`/prototype`** is a small, throwaway program that answers one design question: does this state model feel right, or what should this UI look like. Throwaway is a constraint on how the code is written, not a promise to destroy it: the answer folds into the real code, and the prototype itself is kept as a **primary source** on a `prototype/<name>` branch out of main, pointed at from the implementation issue. It's the detour in step 2 of the main flow, but reach for it any time a design question is hard to settle on paper.
- **`/research`**: delegate reading legwork to a **background agent**: it investigates a question against **primary sources**, then leaves a cited Markdown file in the repo. Keep working while it reads. The file it produces is something to take *into* the main flow at `/grill-with-docs`, since research feeds the thinking rather than replacing it.
- **`/to-questionnaire`** comes in when the thing blocking you isn't in your head or the codebase but in **someone else's**, and it writes them a questionnaire to fill in. It's the inverse of `/grill-me`: instead of interviewing you about the subject, it interviews you about the **send** (who it's going to, what you need back) and aims the questions at the gap. What comes back is material for `/grill-with-docs` or `/to-plan`.
- **`/wizard`** is for the steps only a **human** can take: provisioning infrastructure, setting up credentials or CI secrets, clicking through an unfamiliar third-party dashboard, running a one-off migration or cutover. It generates an interactive bash script that opens each URL, captures each value, and writes it into `.env` and GitHub secrets, so the procedure stops being something you re-explain to an agent every time. Model-invoked, so the agent reaches for it the moment it hits a wall only you can pass. If the agent could just do it itself, it should; this is for where a human is genuinely in the loop.
- **`/refocus`** recovers the current goal after interruption or compaction. It follows the index if available, checks progress and drift against originals, parks detours and waits for confirmation.
- **`/takeover`** in a fresh session recovers work from an ID, export, URL, pasted exchange or handoff. It checks original decisions, any confirmed story, current plan, tickets and actual results. It verifies moved paths and waits for confirmation before continuing. No planning documents, tracker or new spec needed.
- **`/wait-what`** is the corrective for a message that didn't land. Use it mid-conversation, inside any other skill, and the agent re-pitches what it just said with the context you were missing, in plain words, in your language, using the `GLOSSARY.md` vocabulary. It works after the fact; `/grill-with-docs` is the upfront cure, because a shared language agreed early is what stops the jargon arriving at all.
- **`/teach`**: learn a concept over multiple sessions, using the current directory as a stateful workspace.
- **`/askcat`** is `/teach` pointed at this kit: it builds one HTML page where a cat guide explains every installed skill in plain words, with a "which one do I need?" picker. For the first week, or for someone you're onboarding; after that this map and `/vibe` are faster.
- **`/to-list`** creates or revises a local `feature_list.json` from a plan, current spec or settled small task. Use it for a persistent checklist without a tracker. Keep active tickets as the sole record for their scope.
- **`/cattytest`** is the grill for "it's all green and it still doesn't do what I asked". The gates `/tdd` writes check what the agent understood; this designs the cases that check what you wanted, from your side of the screen: what a person does, with what data, and what has to be true in the world afterwards (the apple in the basket, not a `200`). It ends in a test-cases sheet that `/verify` walks with evidence and you run by hand where only a human can judge. Not a `/tdd` replacement: gates are the agent's loop, cases are yours.
- **`/writing-for-agents`** is the reference for writing documents agents consume: skills, AGENTS.md, pointed-at docs.

## Precondition

For quick local Markdown tickets, recommend **`/setup-cat-skills quick`** once. A single tracker file supports Markdown tickets and isolated Git worktrees. Skip label, domain and feedback setup questions. Next suggest `/to-tickets` with the agreed change, or `/implement-spec` for already approved work. A single quick ticket can carry the inline plan.

Use **`/setup-cat-skills`** for A FULL (default, including project navigation) or B QUICK. For an inherited project needing only index recovery, recommend **`/setup-cat-skills rebuild`**.

For full setup, follow with **`/setup-feedback-loops`** once per repo and again when the stack changes. It wires the typecheck, lint, test runner, formatter, smoke test, dev logs, browser and pre-commit guardrail that `/tdd`, `/implement-spec`, `/verify` and `/diagnosing-bugs` all spend, proves each one goes red, and records the commands in `docs/agents/feedback-loops.md`. Without it every one of those skills is guessing at how to check its own work.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->

For a cross-account `takeover`, require host-recognized explicit authorization for
the named source account and conversation before reading its records.
