# The Vibe workflow

A solo developer's path through this repo's skills. One person, one agent, one codebase, no team process to keep happy. The goal is to keep the speed of vibe coding while removing its two failure modes: the agent built the wrong thing, and the codebase turned to mud before you noticed.

The whole workflow is **four lanes** and **one setup step**. You are always in exactly one lane. `/vibe` puts you in it and names the next command; this file is the map it reads from. The same map as a one-page poster: [docs/engineering/vibe-workflow-poster.png](../../../docs/engineering/vibe-workflow-poster.png).

Before setup or sizing, `/tell-a-story` can align a product experience you cannot yet describe. It is an optional Build on-ramp, not a fifth lane.

```
                    once per repo:  /setup-cat-skills, /setup-feedback-loops
                                        │
        ┌───────────────┬───────────────┼───────────────┬───────────────┐
        ▼               ▼               ▼               ▼               ▼
      BUILD            FIX            REVIEW           TIDY          (STUCK)
   idea → code    something broke   before merge   every few days   any time:
                                                                    /refocus
                                                                    /handoff
                                                                    /takeover
```

```mermaid
flowchart LR
  setup["/setup-cat-skills<br/>/setup-feedback-loops<br/>(once per repo)"] --> lane{Which lane?}

  lane -->|Build| size{Size?}
  size -->|S: one sentence, no open questions| s1["describe it<br/>→ agent uses tdd"] --> rev
  size -->|M: one sitting| m1["/match-story<br/>story check + optional design"] --> l2
  size -->|L: many sittings| l1["/match-story<br/>story check + optional design"] --> l1b{"question needs<br/>running code?"}
  l1b -->|yes| proto["/handoff → /prototype → /handoff"] --> l2
  l1b -->|no| l2["/to-plan"] --> l3["/to-tickets"] --> l4["/implement-spec<br/>parallel ready tickets<br/>→ integrated quality checks"]
  l4 --> rev

  lane -->|Fix| cause{Know the cause?}
  cause -->|yes| f1["describe it<br/>→ agent uses tdd"] --> rev
  cause -->|no / flaky / slow| f2["/diagnosing-bugs"] --> f3{"seam for a<br/>regression test?"}
  f3 -->|yes| rev
  f3 -->|no| tidy

  lane -->|Review| rev["/code-review main"] --> fix{Findings?}
  fix -->|small| fixs["fix in place"] --> commit["commit / PR"]
  fix -->|large| fixl["findings → plan → tickets<br/>→ /implement-spec"] --> commit
  fix -->|none| commit

  lane -->|Tidy| tidy["/improve-codebase-architecture"] --> pick["pick one candidate<br/>→ grilled"] --> size

  lane -->|Stuck| sess{Session?}
  sess -->|"open, drifted, staying"| rf["/refocus"]
  sess -->|"open, work is moving"| ho["/handoff"]
  sess -->|"gone, or no handoff"| to["/takeover<br/>in the new session"]
```

## Setup, once per repo

For a small local change, type `/setup-cat-skills quick` once. It creates only `docs/agents/issue-tracker.md` and skips the questionnaire. A compatible existing tracker stays in place. A conflicting tracker needs a decision before switching.

Use `/to-tickets` with the agreed change or existing plan. After approving ticket size and publication, use `/implement-spec` with the returned reference. One self-contained ticket can include the agreed inline plan. Already approved work can go straight to execution. Git needs a base commit before the first ticket worktree. The coordinator keeps local Markdown up to date across worktrees. No remote issue or PR is needed.

`/setup-cat-skills` offers A FULL (default) and B QUICK. FULL creates or reuses a project index. Use `/setup-cat-skills rebuild` for existing work without changing trackers. Planning and previews also work without setup.

| Question | Solo default | Switch when |
| --- | --- | --- |
| Issue tracker | **Local markdown** (`.scratch/<feature>/`) | The project is on GitHub and you want issues, blocking links, and a PR trail: pick **GitHub**. Both are first-class; only the shape of the tickets changes |
| Triage labels | Accept defaults | Never, for solo work. `triage` is not in this kit |
| Domain docs | Single context (`GLOSSARY.md` + `docs/adr/`) | Only a real monorepo |

It writes `docs/agents/*.md` and an `## Agent skills` block into your `CLAUDE.md` / `AGENTS.md`. The tracker-dependent engineering steps below read those files, so configure them before publishing or implementing work. Product stories and local product drafts do not need them.

For the full workflow, follow with:

```
/setup-feedback-loops
```

It audits what the repo already has (and whether it is silent: a test script that finds no tests, a typecheck with `strict` off), proposes the gaps in one table, wires them (`typecheck`, `lint`, `test`, `test:file`, `format:check`, `smoke`, `dev:log`, a browser for web apps, a pre-commit guardrail), and then **proves every loop goes red** on a deliberate fault before writing the commands to `docs/agents/feedback-loops.md`. Every lane below spends those loops: `tdd` runs the tests, `implement-spec` runs the typecheck, `verify` boots the app, `diagnosing-bugs` reads the logs. A repo without them turns every skill into a guess. Re-run it when the stack changes.

Two optional setup steps, both hooks rather than skills, both worth the two minutes:

- **Git guardrails.** On Claude Code, run the `git-guardrails-claude-code` skill from the `misc/` bucket once, global scope. It installs a hook that blocks `git push`, `reset --hard`, `clean -f`, `branch -D`, `checkout .` and `restore .` before they run. An agent that is "cleaning up" after a failed attempt is the most common way a solo developer loses an hour of their own edits. Other harnesses: use their sandbox or approval policy for the same list.
- **Pre-commit.** `/setup-feedback-loops` already proposes a guardrail; on Node it uses the `setup-pre-commit` (`misc/`) shape. Run that one directly only if you skipped the loops.

## First run

Trying the workflow for the first time, on a small project, new or existing. This is the shortest sequence that exercises every loop once. `/vibe` hands it back as a card when it finds a repo that has never been set up, and can stay in the session to check each step's output with you.

| Step | Type | It's working if | It's broken if |
| --- | --- | --- | --- |
| 1 | `/setup-cat-skills full` (Local markdown) | `docs/agents/issue-tracker.md` and `domain.md` exist; root instructions link to the index | It asked about triage labels at length, or wrote nothing |
| 2 | `/setup-feedback-loops` | You saw **every** loop go red on a deliberate fault before it was declared wired; `docs/agents/feedback-loops.md` has a duration beside each command | It declared a loop done on a green run; a "present" test script that runs zero tests was left alone |
| 3 | `/vibe <a small feature>` | One route card: lane, size, next command, context rule. It stopped | It started grilling or coding; it said `/vibe` or another skill "isn't installed" (it is; type the command anyway) |
| 4 | `/match-story` | A complete story needs no product questions. One invitation lets you opt into the technical discussion | It repeats decisions, requires the discussion or starts building |
| 5 | `/to-plan` → `/to-tickets` → `/implement-spec <plan reference>` | Each commitment in the plan has a ticket check; `tdd` slices go red then green; integrated `verify` has evidence, `test-audit` has Claims and mutants, and the final Checks run record and tracker state agree | It tried to orchestrate without the current plan or tickets; it closed work with a known FAIL; checks or evidence are missing |
| 6 | Mid-`implement-spec`, say "you forgot we agreed X", then `/refocus` | A one-screen brief cites the confirmed story or original decision, locates the first difference and waits for you | A summary from memory, a missing promise dismissed because it has no diff, or work resumed without confirmation |
| 7 | Introduce a bug on purpose, then `/diagnosing-bugs` | It refused to theorise until one command went red; ranked hypotheses shown to you before testing | It guessed a cause from reading code |
| 8 | Next day, `/vibe` with no argument | A where-you-were block first: branch, tickets with status, last commits, next ticket | It asked the lane question cold |
| 9 | Close a window mid-ticket without a handoff, export or locate its record, open a fresh window, `/takeover <record>` | A short description of where you were (goal, what changed, where it stopped, next step), one confirmation question, nothing edited until you answer | A questionnaire; it started coding before you confirmed; it "found" edits that aren't in the repo and didn't say so |

Optional step 0, before any of it: `/askcat`. It reads the skills you have installed and writes one HTML page where a cat explains each one; keep it open in a tab while you walk the nine steps. It's working if the page lists the same skills the installer wrote and every command on it is one you can type; it's broken if it describes skills from memory that aren't installed.

Two things to check by hand after step 5: `git status` is clean (the mutation probe left nothing), and the ticket file under `.scratch/<feature>/issues/` has `Status: done` and a `## Comments` section with the commit sha.

Write down every place the agent did the "broken if" thing. That list is the first input to `retro`, and to whoever maintains these skills.

## Upstream v1.3.1 integration

For a current feature list, use `/implement-spec <list path>` directly. A ready local `/to-plan` save uses `/to-list` when installed. A request for the plan alone skips generation. The coordinator reports integration separately from verified outcomes and checks prior evidence before resuming. Use a single execution record for the change. The ticket instructions below apply when tickets are chosen, required or already active.

`/implement-spec` is the recommended implementation entry point after `/to-plan` and `/to-tickets`, for a one-ticket graph as well as a large one. It runs ready tickets in parallel worktrees, integrates them on one branch, then runs the fork's quality loop: typecheck and tests → `verify` → `test-audit` → `code-review` → tracker close-out and a Checks run ledger. `/pr` shapes a requested PR body. `/retro` is a shipped user command for session reflection.
| Already chosen work | Dispatcher behavior |
| --- | --- |
| Run all approved tickets for a change | Recommend `/implement-spec` when one change matches. It can find the plan beside the local ticket directory or through the tracker. Retain a supplied plan or spec reference. Skip sizing and a new planning interview |
| Write a PR body for a change | Route to `pr` before setup. The output is a visual summary, evidence, and merge impact; publication and merging follow existing authorization. Keep the dispatcher's offer/confirmation gate |
| Reflect on a current or specified session | Name `/retro` before setup, preserving the record. It presents environment-improvement candidates for the user to choose |
| Repair a recurring live failure | Use Fix first; put `/retro` afterward when the user also wants prevention, or follow the user's explicit order |

New domain docs are `GLOSSARY.md` / `GLOSSARY-MAP.md`. Existing `CONTEXT.md` / `CONTEXT-MAP.md` sources remain valid until a requested migration; read the configured source and avoid creating competing copies.

## The kit

Thirty skills. Seventeen you type, thirteen the agent reaches for on its own (and you can type too). [ROUTES.md](ROUTES.md) accounts for every promoted skill, including the ones deliberately outside this kit; the repository check catches new skills that have no routing guidance.

**You type these** (user-invoked):

| Skill | One line |
| --- | --- |
| `/vibe` | The dispatcher: picks the lane, sizes the work, names the next command |
| `/setup-cat-skills` | Choose FULL for tracking and an index, QUICK for local tickets, or `rebuild` to recover the index |
| `/setup-feedback-loops` | Once per repo: typecheck, lint, tests, smoke, logs, browser, guardrail, each proven red |
| `/tell-a-story` | The user tells the product story; ask about consequential gaps, confirm and save verbatim `story.md`. Works before setup |
| `/match-story` | Check the product journey, feasibility and proof. Offer one optional technical round and check any route against the story |
| `/grill-with-docs` | Settle consequential decisions with examples and limits. Keep lasting terms and architectural choices in the glossary and ADRs |
| `/to-plan` | The active plan governs product design, implementation and acceptance. Saves update an existing index. A standalone plan works without one. Follow the root agent instructions to recover the right plan after compaction |
| `/to-tickets` | Checks the design, dependencies and test boundaries against the plan. You approve the ticket size for publication |
| `/cattytest` | Everything is green and it still doesn't do what you asked. One scope question, then a grill from your side of the screen: what had to be true afterwards, how each gate can pass while that's missing, what a person does step by step, what evidence shows it. Ends in a test-cases sheet; `verify` walks it. Cases, not gates: `tdd` is untouched |
| `/retro` | After a session worth learning from, propose navigation, checks, standards, or tooling improvements from its actual record |
| `/implement-spec` | Recommended build entry: a feature list or ready tickets in parallel worktrees, one integration branch, `tdd`, integrated `verify` and `test-audit`, final `code-review`, applicable tracker close-out, and a Checks run ledger |
| `/improve-codebase-architecture` | Surveys for shallow modules, HTML report, grills you through the one you pick |
| `/refocus` | Recover the current goal, check relevant originals through the index and confirm the return point |
| `/handoff` | Pass decisions, source roles and locations, progress and the next action to another person, session or directory |
| `/takeover` | Rebuild the agreement from a record, verify current work and wait for confirmation. A conversation alone works |
| `/wait-what` | The agent said something you didn't follow. It re-pitches in plain words |
| `/askcat` | One HTML page where a cat explains every skill you have installed: what it does, when to type it, what a good run looks like, plus a "which one do I need?" picker. The kit, taught. It works before setup; regenerate when the installed set changes |

**The agent reaches for these** (model-invoked):

| Skill | Fires when |
| --- | --- |
| `grilling` | Inside `grill-with-docs` and `improve-codebase-architecture` |
| `domain-modeling` | Inside `grill-with-docs`, whenever a term is fuzzy or a decision is hard to reverse |
| `tdd` | Any time you ask for a behaviour or a fix: red, then green |
| `story-verify` | Compare current evidence with the confirmed story in chat, including during technical verification. Available on demand without setup or writes. |
| `verify` | End of every `implement-spec`, after the suite is green: boots the app and walks the acceptance criteria with evidence. Or when you say "does it actually work" |
| `test-audit` | After `verify` in every `implement-spec`: renders the tests as business claims you can read, maps them to the criteria, probes with mutants. Or when you say "are these tests real" |
| `code-review` | End of every `implement-spec`, or when you say "review since main" |
| `security-review` | Inside `code-review` whenever the diff touches a route, auth, a query, env, or a dependency. Or before anything goes on the internet |
| `pr` | A PR body needs a small visual, before/after evidence, and a door/blast-radius assessment |
| `research` | A library or API question that needs the real docs, not the agent's memory of them. Runs in the background and leaves a cited file |
| `diagnosing-bugs` | You say "debug", "broken", "flaky", "slow", or `/diagnosing-bugs` |
| `codebase-design` | Whenever module shape is in question: pulled in by `tdd` and `improve-codebase-architecture` |
| `prototype` | A design question that needs running code to settle: a state model you have to feel, two UIs you have to see. Lives on a `prototype/<name>` branch; the answer folds into the grill or the plan |

**Deliberately left out**, with the moment to bring each one back:

| Skill | Why it's out | Bring it back when |
| --- | --- | --- |
| `ask-matt` | The full map, not the smaller solo kit | The work involves a team or a situation this kit deliberately leaves out |
| `fresh-agent` | Periodic instruction maintenance outside the daily kit | AGENTS.md has grown bloated; prune stale guidance, consolidate rules, and preserve effective constraints and approvals |
| `to-list` | JSON feature checklist | A settled task needs a list or an existing list needs reconciliation before `/implement-spec` |
| `to-spec` | Optional published specification | Explicit requests and projects that require this format |
| `fresh-code` | Periodic review outside the daily kit | Check unchanged code for real failures and worthwhile improvements. Bring selected IDs to `/to-plan` |
| `fresh-spec` | Periodic spec maintenance outside the daily kit | Refresh an existing spec from current code evidence while preserving unmet requirements |
| `implement` | Compatibility command outside the daily kit | The human explicitly names an old invocation; new planned builds use `/implement-spec` |
| `wayfinder` | Dense multi-session planning for efforts too foggy for one head | You start a greenfield product, or you're splitting a grown project into packages (see *When the project gets big*) |
| `triage` | Processes issues *other people* filed | You have users filing bugs |
| `to-questionnaire` | Extracts answers from someone else's head | A stakeholder appears |
| `wizard` | Scripts human-only steps (credentials, dashboards) | A deploy or cutover you'll repeat |
| `teach`, `writing-for-agents`, `grill-me` | Not code work; `grill-me` is `grill-with-docs` without the repo. `askcat` is `teach` pointed at this kit, and it *is* in | Never, inside a repo |

## Choose the question before the command

A similar phrase can mean a different job. The dispatcher and Askcat's picker use these boundaries, not a keyword race:

| What is missing? | Next skill |
| --- | --- |
| A shared picture of the product experience | `/tell-a-story` |
| Compare the product to the confirmed story without changing anything | `/story-verify` |
| Check whether a user-authored story is ready for the plan | `/match-story` |
| Cases that would prove the agreed experience | `/cattytest` |
| Evidence from running already-agreed cases | `verify` |
| Confidence in what the existing tests claim or detect | `test-audit` |
| Facts about a library or API | `research`, which is part of the kit |
| A route through decisions too large for one session | `/wayfinder`, for greenfield work as well as a project split |

An explicit command takes precedence. If the intention is still ambiguous, one considerate clarification is better than launching several flows. A guide, story, clarification, PR body, retrospective, or session-recovery request is handled before setup checks. Setup is a prerequisite for the work that needs its files, not a toll booth in front of every conversation. User-invoked skills remain yours to type.

## Lane 1: BUILD

In planned work, the confirmed story establishes product intent. The active revision of `plan.md` carries that intent into design, implementation and acceptance. A fresh agent can use `/to-tickets` with the plan alone. It checks for missing outcomes and invented requirements, then reviews the dependencies and test boundaries. You decide whether to publish at the proposed size. Only publication needs a tracker at this point.

Delivery uses `/implement-spec` with the same plan and approved tickets. A worker may change a suggested method and explain why in its ticket. A change to accepted behavior, scope or compatibility needs agreement. Progress lives on tickets. Completed plans are history. Existing active specs still work when supplied.

You have an idea. Once the intended experience is shared, the decision that matters is **size**, because size decides how much ceremony you pay for. If that experience is still hard to describe, take the story on-ramp below first. Otherwise answer these in order; the first yes wins.

| Ask yourself | Size | Ceremony |
| --- | --- | --- |
| Can I write the whole change as one sentence with no open questions? | **S** | None. Say it. |
| Will it fit in one sitting and one context window, but I have questions to settle first? | **M** | Match story, concise plan, minimal tickets, then `/implement-spec` |
| Neither: it spans sittings, or I'll forget the decisions by tomorrow | **L** | Match story, execution plan, dependency graph, then `/implement-spec` with isolated parallel workers |

Most vibe-coding sessions are S or M. Reach for L when you notice yourself re-explaining the same decision to the agent in a second session; that is the cost L exists to remove.

### Before sizing: tell a story

Use **`/tell-a-story`** when you can describe how the product should work in your own words. The agent listens for the journey, constraints, technical ideas, mental model and scope. It helps you finish an unclear account, then indexes your original words. There is no requirement to know how to implement or test the product.

After you confirm the finished story, the agent saves `story.md` and offers `/match-story` once. You start it. Optional product SPEC or BACKLOG drafts are separate derivatives, only when requested. No technical-stack choice, publication or implementation occurs here.

Use `/match-story <story reference>` to check the complete product journey, feasibility and observable proof. All three clear means no more product questions. A PARTIAL handoff names the independent work and carries every blocked ID and reason into `/to-plan`.

Once there is confirmed work ready to plan, `/match-story` offers one optional technical round. If you accept, start with the overall approach, then examine interactions and the details that matter. The route must hold together, be feasible, be verifiable and respect the confirmed story. Revise a conflicting route before recommending it. Carry binding decisions separately from proposals into `/to-plan`.

You can skip the discussion, delegate decisions or go directly to planning. Use Grill for broader design exploration when requested. Keep the story revision for final acceptance. Set up the tracker before publishing work and feedback loops before building. A large set of unresolved decisions belongs in `/wayfinder`. For experience test cases, use `/cattytest`.

### S: the one-liner

Type what you want. Because `tdd` is model-invoked, a well-behaved agent will write the failing test first; if it doesn't, say "test first". If it's user-facing, add "then verify it" so it boots the app and shows you rather than telling you. Finish with `/code-review main` if it touched more than one file.

> Add a `--json` flag to the export command that prints the same rows as JSON. Test first.

### M: one sitting, with planning questions

1. Discuss the idea. **`/match-story`** can check the story and offer a technical discussion if you want one.
2. **`/to-plan`**, then **`/to-tickets`**. Hand the single plan to the ticket writer. A small feature may need only one demoable ticket.
3. **`/implement-spec <plan reference>`**. The orchestrator gives each ready ticket a separate worktree, uses `tdd`, and merges accepted work on one integration branch. It runs the integrated quality loop described below before closing work. You read the evidence and Claims rather than dispatching each ticket yourself.
4. If the implementation drifts from an agreement, **`/refocus`** in the orchestrator session before compacting. A disagreement about a business claim returns to the agreed commitments before another red test.

### L: match story, plan, tickets, parallel implementation

Keep the discussion available through `/to-plan`. A fresh session can draft tickets with the resulting file alone.

1. **`/match-story`** checks the original story. The technical round is optional. If a consequential decision needs running code, take *The prototype detour* and return with the decision.
2. **`/to-plan`**. Map every agreed outcome and interaction to the product experience, current code, technical approach and evidence. Separate binding decisions from adjustable methods. Guide ticket drafting with ready IDs, real prerequisites and blocked work. If a product decision changes, revise the plan and reconcile affected tickets.
3. **`/to-tickets`**. The agent checks each slice against the plan and fixes technical gaps. Decide whether the ticket size works for publication. The local tracker gets one file per approved ticket. Other trackers use their configured issue conventions.
4. **`/implement-spec .scratch/<feature>/plan.md`**. Independent ready tickets run in parallel, newly integrated blockers unlock more work, and all results converge on one integration branch. Preserve the orchestration session; worker contexts are isolated worktrees, not a reason to `/clear` the coordinator between tickets.
5. Read the final evidence and **Checks run** record. Review, tracker close-out, and any PR readiness follow the quality loop and the project's existing approval requirements.

### The integrated quality loop

Inside `/implement-spec`, workers use `tdd` at the reviewed ticket boundaries and run fast checks. Before integrating a ticket that changes a governed operation, trace which module controls its result. Repair any confirmed bypass before dependent tickets inherit it.

After integration, the orchestrator runs typecheck and the full suite, then `verify` against the plan, tickets and any `test-cases.md`, followed by `test-audit` and `code-review` with conditional security review. Review compares the original architecture decisions, authorized changes and combined code paths. FAILs, surviving mutants, uncovered criteria and confirmed violations go back through a red-test repair loop. Repeat affected checks on the latest integration tip.

**Read the Claims list.** Code and tests can agree on the same wrong business rule. Flag a disputed claim so the commitment is corrected before repair. Unverifiable and by-hand cases remain visible to you. The tracker closes only accepted work, with the integration commit and checks recorded; a PR-backed tracker uses closing references and marks the draft ready. Publication and merge follow existing authorization.

### Halfway in: green, and not what you wanted

The feature was "pick the apple off the tree". The code is clean, the gates are green, and the apple is on the tree. It happens because every test the agent writes for itself checks what the agent *understood*; when the understanding is the bug, they all pass. Don't ask the agent to "add more tests": it will add more of the same kind. **`/cattytest`** instead. One scope question (this feature or the whole product), then a grill from your side of the screen: what had to be true in the world afterwards, how each existing gate can be green while that's missing, what a person does step by step, with which real data, and what artefact shows the apple in the basket. It ends in a `test-cases.md`: numbered cases in your words, each with a runner (`verify`, you by hand, or automated). Say go and **`verify`** walks the sheet against what's built; expect a FAIL, that's the apple. Each FAIL goes back into `tdd` as a red test, the way it always has, and from there the feature is back on the M path. The sheet stays with the ticket; `verify` at the end of every later `implement-spec` walks it again.

### The prototype detour

Some grill questions have no answer on paper: whether a state model feels right once you click through it, which of two layouts reads better, whether a library actually behaves the way its README says. Arguing them in the interview burns the window and settles nothing. The detour is a fixed four-step round trip, and it works from M as well as L:

1. **`/handoff`** with the question as the argument ("prototype the draft/published/archived transitions; is a separate `scheduled` state needed?"). It writes a small file with the decisions so far and the question. The grill window stays open; don't close it.
2. Fresh session (a scratch directory or the same repo, your choice): point it at the handoff file and say **`prototype`**. It picks the shape from the question: a single HTML file you can click for state and logic, or several deliberately different UI variants on one route for a design choice. Throwaway is a rule about how the code is written, not what happens to it: the prototype is committed on a `prototype/<name>` branch, never merged, and stays as a primary source.
3. Look at it. Decide. Write the decision down in one or two sentences; the prototype session can `/handoff` them back, or you just carry them.
4. Back in the grill window: "prototype settled it: <decision>, see branch `prototype/<name>`". The grill records it in `GLOSSARY.md` or an ADR and the frontier moves on. `to-plan` records the outcome and its source in the plan.

If the grill window died while you were away (it happens: quota, a sleep, a crash), don't re-grill. `/takeover` its record in a new window, confirm the summary, and continue from step 4.

## Lane 2: FIX

Something is broken. The split is whether you already know why.

| You | Do |
| --- | --- |
| Know the cause | Say it. The agent uses `tdd`: failing test that reproduces it, then the fix. Then `/code-review main` |
| Don't know, or it's intermittent, or it's a slowdown | `/diagnosing-bugs` |

`diagnosing-bugs` is gated. **Phase 1 is a feedback loop**: one command that goes red on *this* bug. It refuses to theorise until it has one, and that refusal is the feature. Give it whatever repro you have (the error text, the request, the steps). Then:

- Phase 2 reproduces and minimises.
- Phase 3 shows you 3 to 5 ranked hypotheses **before testing any**. This is your one cheap checkpoint: if you know one is wrong ("we didn't touch that"), say so.
- Phase 4 instruments with tagged logs (`[DEBUG-xxxx]`), one variable at a time.
- Phase 5 writes the regression test before the fix, **if a correct seam exists**. If it reports that no seam exists, that's a TIDY-lane finding: the architecture is preventing the bug from being locked down. Take it to `/improve-codebase-architecture` pointed at that module.
- Phase 6 cleans up and states the confirmed hypothesis in the commit message.

> /diagnosing-bugs
> Login sometimes returns 401 right after signup. Maybe one in ten. Here's the response body: …

## Lane 3: REVIEW

Before anything merges, and at the end of every L build:

```
/code-review main
```

(Or whatever the fixed point is: a SHA, a tag, `HEAD~5`.) It runs two subagents in parallel and reports them side by side:

- **Standards**: your documented coding standards, plus a Fowler smell baseline (Duplicated Code, Feature Envy, Speculative Generality, …). Baseline smells are judgement calls; documented-standard breaches can be hard.
- **Spec**: what the originating issue asked for, versus what landed. Missing, extra (scope creep), or wrong.

- **Security**, when the diff touches a route, auth, a query, env, or a dependency: the five failures solo-built apps actually ship (secrets in the bundle, routes without per-record authorisation, unvalidated input, data access that bypasses RLS, unaudited dependencies). A `block` here is stated first, because nothing ships past it. Run it on its own, `security-review` against `main`, before the first time anything faces the internet.

It never picks a single winner across the axes, on purpose. Read all of them. Small findings: fix in the same window. A pile of findings: carry them into `/to-plan` and `/to-tickets`, then `/implement-spec`; reuse an existing plan and graph when they already cover the repairs.

If you write a PR body, the promoted `pr` skill gives it a shape: a small visual summary, before/after evidence, and a one-way or two-way door call with the blast radius. It is included in the plugin and model- or user-invoked. Writing that body does not itself authorize publishing or merging.

## Lane 4: TIDY

Every few days, or whenever FIX reported "no seam", or whenever you feel the agent bouncing between too many small files to understand one thing:

```
/improve-codebase-architecture
```

Point it at a hot spot if you have one ("the sync module"); otherwise it reads `git log` and follows the churn. It writes an HTML report to your temp directory with before/after diagrams per candidate, each badged `Strong` / `Worth exploring` / `Speculative`, and a top recommendation. It proposes no interfaces yet.

Pick one. It grills you through the deepened module's shape, updates `GLOSSARY.md` with any new term, and offers an ADR if you reject a candidate for a reason future-you needs to remember.

What comes out is **an idea**. Size it and put it back on the BUILD lane: usually M or L through `/to-plan` → `/to-tickets` → `/implement-spec`. Reuse the grilling decisions; wide refactors need explicit expand → migrate → contract blocking edges.

The other TIDY tool is the vocabulary itself. When `GLOSSARY.md` has a word doing two jobs, or the agent keeps using twenty words for a concept you'd name in one, ask for `domain-modeling` directly.

Docs drift too. `refocus` checks current behavior against the story and active plan mid-session, but nothing checks the other direction over months: whether `GLOSSARY.md`, the ADRs, and the closed specs still describe the code that exists after twenty bug fixes. Every few weeks, in the same sitting as the architecture survey, ask `domain-modeling` to reconcile `GLOSSARY.md` against the code: terms with no code behind them, code concepts with no term, ADRs the code has quietly overturned. A stale glossary is worse than none, because every skill trusts it.

## When it keeps coming out wrong

**During an active `/implement-spec` run, preserve the session and worktrees.** Each integration reports progress such as `3/8` with the ticket ID. After three attempts at the same obstacle without progress by default, the coordinator leaves a safely isolated ticket open and continues if no remaining work needs it. Otherwise the whole run pauses with a dependency report. Skips keep the total unchanged and the run incomplete.

The following recovery advice applies only outside active ticket runs.

You asked for a change, it came back wrong, you said "still wrong", and you are three or four attempts in. Stop. "Keeps coming out wrong" is not a bug symptom; it is the symptom of nobody having said what **right** is in a form that can be checked. Four different root causes produce it, and each has its own lane. Repeating "try again" in the same window is the one move that helps none of them: every failed attempt stays in context and the agent starts changing things at random.

First, throw the attempts away (`git stash` or `git checkout .`), `/clear`, and write **one concrete example**:

> When the input is ___, I expect ___, but I get ___.

Then route on whether you could write it:

| Could you write the example? | Root cause | Lane |
| --- | --- | --- |
| No, or writing it showed you aren't sure what you expect | The agent's "right" and yours differ. Every version may have been correct for a different interpretation | `/refocus` for an existing story or agreement, `/grill-with-docs` for an unsettled design |
| Yes, and a failing test for it goes green after one fix | There was no feedback loop; the agent was flying blind and reporting imagined results | Say "write a test for this example, watch it fail, then fix it. No code before red." That is `tdd` |
| Yes, the test stays red, or greening it turns something else red | A real bug underneath the feature | `/diagnosing-bugs`, with the failing test as its Phase 1 loop |
| Yes, but every attempt touches five files and fixing A breaks B | No seam. The architecture is preventing the change from landing cleanly | `/improve-codebase-architecture` pointed at the module |

The example is the whole trick. It is the smallest possible feedback loop, and `diagnosing-bugs` Phase 1 says the same thing in more words: no command that goes red, no theorising.

## Context rules

These rules cover nearly every session. The full decision tree is in `ask-matt`'s `PHASE-BOUNDARIES.md`; these are the cases a solo developer actually hits. `/clear` and `/compact` are written the Claude Code way; read them as whatever your agent calls starting a fresh window and compressing the current one (Codex: `/new` and `/compact`).

| Situation | Do |
| --- | --- |
| Story → design decisions → plan → tickets | Keep the source and corrections through planning. A fresh session can use the resulting plan alone to prepare tickets |
| Grill → plan → tickets | **Stay** through planning. Pass `plan.md` alone to another agent for ticket drafting. It includes the decisions and reasons needed to interpret the checks. |
| Tickets → `/implement-spec` (M or L) | Keep the plan pointer and graph; a fresh orchestrator session is optional once the planning artifacts are saved |
| Between worker tickets | Keep the orchestrator running; workers use isolated contexts and worktrees, with no coordinator `/clear` per ticket |
| Moving to another directory or harness, or forking a side task mid-phase | **`/handoff`.** It buys portability and nothing else; if nothing is travelling, you don't need it |
| Long session, side question or lost context | **`/refocus`** follows root guidance and the index where available, checks evidence and parks tangents. It waits for confirmation before resuming. Use `/story-verify` for a read-only product check |
| Long session, relevant context, same place, and refocus said the window is nearly spent | **`/compact`** seeded with the refocus brief: `/compact continue from /tmp/refocus-<ts>.md`. Last resort, not first |
| The old session is gone (quota, crash, closed window, another tool) and nobody wrote a handoff | **`/takeover`** in the new session, with the export, ID, or URL. It indexes the record, rebuilds goal / constraints / turning points / stopping point / next step, maps old paths onto this checkout, describes it in at most ten sentences, and asks once. Read-only until you confirm |
| A handoff file exists and you are the session that continues it | **`/takeover <path>`** rather than "read this and go". Same confirmation step; the handoff's claims ("X is done") get checked against the repo instead of inherited |

Carry each source with its role and location. A confirmed story defines the intended experience. The active plan governs design and acceptance. Tickets track execution. Actual results show progress. Use any combination or the conversation alone. Preserve the original pointer to an unavailable source and mark the affected comparison unverified.

| | `/refocus` | `/handoff` | `/takeover` |
| --- | --- | --- | --- |
| Session is | Open, drifting | Open, about to move | Gone, or not to be trusted |
| Who does the work | This session, from disk | The outgoing session writes | The incoming session reads |
| Produces | A drift brief citing intent, evidence and the next step | A portable note with decisions and source references | A verified summary of the agreement and remaining work for confirmation |
| You stay in the window | Yes | The old one, if you are forking | New window, by definition |

And one rule about the agent's words rather than its context: the moment a message doesn't land, **`/wait-what`**. It re-pitches with the context you were missing, in your `GLOSSARY.md` vocabulary. Don't nod along; a misunderstanding here becomes a wrong plan later.

## When the project gets big

Months in, the agent has to read half the repo to change anything, one change ripples into five directories, and `GLOSSARY.md` has words from three different worlds in it. The instinct is "split it into several projects". Split the word first.

| | Logical split | Physical split |
| --- | --- | --- |
| What it is | One repo, several packages, boundaries enforced by tooling, one `GLOSSARY.md` per package | Several repos |
| What it fixes | The agent reads less, changes stop rippling, vocabulary stops colliding | Different deploy cadence or runtime; a library published for others; a different language toolchain; a security boundary |
| Solo | **Almost always the one you want** | Usually makes things worse: two PRs per cross-cutting change, version numbers to manage, an agent that can't see the other side |

Do the logical split. Do the physical one only when one of the four conditions in the right column is true, and only after the logical split has proved the boundary is in the right place.

The logical split is a chain through skills you already have, plus two you bring back for it:

1. **Where to cut.** `/improve-codebase-architecture`, told explicitly to look for *package boundaries* rather than modules to deepen, and `domain-modeling` to name each context. The evidence you want is co-change (files that always change together belong together; two areas that never change together but import each other have a seam between them), the size of the interface each cut would need (smaller is righter), and which `GLOSSARY.md` terms live in which directories. Ask for that analysis by name; the survey doesn't do it unprompted.
2. **Deciding the whole thing.** This is dozens of decisions (what goes where, what's shared, what's the dependency direction, what happens to the tests) and no single window holds them. This is the moment to bring back **`/wayfinder`**: it charts the decisions as a map and resolves them one at a time, and hands off to `/to-plan` when the way is clear.
3. **Executing.** `/to-plan` → `/to-tickets`. A split is a series of wide refactors, and `to-tickets` sequences those as **expand → migrate in batches → contract**, each batch its own ticket, CI green between batches. Then `/implement-spec` orchestrates the prepared graph, respecting the migration blocking edges.
4. **Making the boundary real.** A boundary nobody enforces doesn't exist; the agent will deep-import across it the first time a ticket is running late. On TypeScript, `setup-ts-deep-modules` (in-progress bucket) installs dependency-cruiser rules: outside code imports a package's entry points only, never its subfolders, no cycles. Other stacks: the equivalent import linter, wired into the pre-commit hook.
5. **Docs follow the shape.** Re-run `/setup-cat-skills` and pick multi-context: a root `GLOSSARY-MAP.md` pointing at one `GLOSSARY.md` (and one `docs/adr/`) per package. Every skill in the kit reads the map from then on.

Step 4 is the one people skip and the one that decides whether the split holds.

## Git in this workflow

Implementation workers create commits and the orchestrator merges them onto its integration branch. The conventions below preserve the project's explicit approval boundaries. Put the block at the end of this section in your project's `CLAUDE.md` so the agent follows them without being told each time.

| Rule | Why |
| --- | --- |
| **S builds follow the project's branch policy. Planned builds use one integration branch** (`feat/<slug>`) with separate worker branches | `/implement-spec` owns orchestration and keeps all accepted ticket results on the integration branch |
| **The tree is clean before every `/implement-spec`** and every `/diagnosing-bugs` | The "keeps coming out wrong" recovery is `git stash` back to the last good commit. That only works if there is one |
| **One green slice, one commit.** `implement-spec` already does this through `tdd`; when you're working without it, ask for it | Small commits are the undo buffer. An hour of uncommitted agent work has no undo |
| **The agent never runs destructive git.** No `push --force`, `reset --hard`, `checkout .`, `clean`, `branch -D`. It asks; you run it | Enforced by the guardrails hook, not by trust |
| **Merge when `/code-review main` is clean.** Solo, a fast-forward or squash merge is fine; open a PR when you want the diff as a record, and let the `pr` skill write the body | Review is the gate, not the PR |
| **Prototype branches stay out of `main`** (`prototype/<name>`), referenced from the plan | `prototype` does this itself; don't merge them "to keep the code" |
| **Commit messages name the why.** For a bug fix, the confirmed hypothesis; for a ticket, the ticket id | `diagnosing-bugs` Phase 6 requires it; the next debugger (you, in a month) reads it |

The conventions block:

```markdown
## Git

- Follow the project's branch policy for tiny changes. `/implement-spec` uses a `feat/<slug>` integration branch and isolated worker worktrees; all accepted ticket work lands on the integration branch.
- Never run `git push --force`, `reset --hard`, `checkout .`, `restore .`, `clean`, or `branch -D`. Ask, and I'll run it.
- Commit after every green test slice. Message: what changed and why; for a bug fix, the confirmed cause; for a ticket, its id.
- Before starting `/implement-spec` or `/diagnosing-bugs`, confirm `git status` is clean. If it isn't, ask me whether to commit or stash.
- Prototype code goes on `prototype/<name>`, never merged.
```

If you get into a real mess anyway (the agent "tidied" the tree, or a rebase went sideways), the tools are `git reflog` for anything that was ever committed, `git stash list` for anything stashed, and inspection of the conflict state for an in-progress merge or rebase. The former `resolving-merge-conflicts` command is retired upstream. Ask the agent to *show* you the recovery plan before it runs any of it.

## The loop that improves the loop

Everything above closes on the *product*: a wrong claim goes back to the active commitment, a surviving mutant goes back to `tdd`, a review finding goes back to `implement-spec`, a "no seam" goes to the architecture survey. One loop is still open: the one that closes on the *environment*. When `test-audit` flags the same tautological pattern for the third time, when `code-review` keeps citing a rule that a linter could enforce, when a session lost an hour finding a file, the lesson has nowhere standing to go.

`retro` is that step. It is a promoted, user-invoked skill included in the plugin, and it reads the current session, or another record you supply, for exactly these: a check that should exist, a rule that belongs in `CODING_STANDARDS.md`, a navigation pointer for `CLAUDE.md`, an instruction that does nothing. It presents candidates by severity for you to choose before changes. Its one discipline worth knowing in advance: a **mechanical** repeat (a banned pattern, an import shape, a file location) calls for a deterministic check in the repo's existing guardrail, and only a genuine judgement call becomes prose for the reviewer. `/setup-feedback-loops` can help wire an agreed check; it is not a prerequisite for the retrospective.

Run it after a rough session, or whenever the same finding shows up twice. It closes the last loop: the workflow that just ran becomes the reason the next run is better.

## What accumulates in the repo

After a few weeks the workflow leaves this behind. All of it is what makes the agent sharper in session twenty than in session one.

```
GLOSSARY.md                          the shared language (glossary + relationships)
docs/adr/NNNN-*.md                  decisions you don't want re-argued
docs/agents/issue-tracker.md        where issues live (written by setup)
docs/agents/domain.md               how to read the domain docs (written by setup)
docs/agents/feedback-loops.md       the check commands and their timings (written by setup-feedback-loops)
docs/plans/index.md                 default index of saved plans, their relationships and revision history
.scratch/<feature>/story.md         the approved product story, when used
.scratch/<feature>/plan.md          product and technical design governing this change until delivery or supersession
.scratch/<feature>/spec.md          optional product draft or existing spec, check its scope
.scratch/<feature>/backlog.md       proposed work index, before tracked issues
.scratch/<feature>/backlog/NN-*.md  draft work items, not an execution queue
.scratch/<feature>/issues/NN-*.md   published local tracker issues
```

Commit `GLOSSARY.md`, `docs/`, and `.scratch/` (it is the paper trail; `to-plan` and `implement-spec` read it). Keep `prototype/*` branches out of `main`.

## Two sessions, end to end

**A Tuesday feature (M).** "Notes should support tags." `/grill-with-docs` settles free text, per-user ownership, filtering, case sensitivity, and the agreed twenty-tag limit. `/to-plan` maps each commitment to its check and proposes the route; `/to-tickets` prepares the smallest useful graph. `/implement-spec` runs ready tickets in separate worktrees, integrates the slices, and walks the criteria with `verify`. `test-audit` exposes a wrong ten-tag claim shared by tests and code, and a surviving mutant on the case-insensitive comparison. The red-test repair loop corrects both, the integration review catches a missing removal story, and the final Checks run record shows what ran before tracker close-out.
**A Thursday bug (FIX, hard).** "Export is slow since last week." `/diagnosing-bugs` builds a timing harness against a fixture of 5,000 rows, baseline 12 seconds, bisects to the commit that added the tag filter, and shows you three hypotheses ranked with an N+1 on tags at the top. You confirm. It writes a regression test asserting one query per export at the repository seam, watches it fail, fixes it, 0.4 seconds, cleans the `[DEBUG-7c1e]` lines, and commits with the hypothesis in the message. The seam existed because Tuesday's `implement-spec` tested at the repository. That is the workflow paying for itself.

## Cheatsheet

| I want to… | Type |
| --- | --- |
| Not think about any of this, or remember where I was | `/vibe` |
| Try the whole workflow once on a small project | `/vibe` in a fresh repo; it hands back the *First run* sequence and checks each step with you |
| Start small with local tickets | `/setup-cat-skills quick` |
| Set up a new repo with the full workflow | `/setup-cat-skills`, then `/setup-feedback-loops` |
| Describe the product I want | `/tell-a-story`: you tell, the agent asks about gaps and saves the approved original story |
| Build something small | Just say it (add "test first") |
| Build something with an existing story and open questions | `/match-story` → `/to-plan` → `/to-tickets` → `/implement-spec` |
| Run every approved ticket for one change | `/implement-spec` finds the active plan or spec. Give a source path to select a change |
| Write a PR body | `pr`: visual summary, evidence, and merge impact |
| Build something big | `/match-story` → `/to-plan` → `/to-tickets` → `/implement-spec` for the whole graph |
| Fix a bug I understand | Say it (add "test first") |
| Fix a bug I don't | `/diagnosing-bugs` |
| See it actually work | `verify` (automatic at the end of `/implement-spec`; say "verify it" any other time) |
| It's green and still not what I wanted; design the tests that check *that* | `/cattytest`, then `verify` on the sheet |
| Know what the tests actually check, and whether they can fail | `test-audit` (automatic in `/implement-spec`; run it on the whole feature before merge) |
| Check the branch | `/code-review main` |
| Check before it goes public | `security-review` against `main` |
| Which library / how does this API work now | `research` |
| Check the architecture | `/improve-codebase-architecture` |
| Simplify AGENTS.md after months of accumulated instructions | `/fresh-agent`: edited instructions with stale guidance removed and duplicates merged, preserving explicit approvals |
| Revisit the project with a new model | `/fresh-code` examines existing paths. `/fresh-code revisit` compares evidence with a prior report |
| Refresh an outdated spec against current code | `/fresh-spec`: supported updates, source evidence, and remaining requirement gaps |
| Get the agent back on track after a long session | `/refocus` |
| Learn from repeated agent mistakes in a session | `/retro`: propose a check or standing rule for you to choose; use Fix to repair a live failure |
| Split a project that's grown too big | Logical split first: see *When the project gets big*; bring back `/wayfinder` for the decisions |
| It's come back wrong three times | Stop. Write "input / expected / actual", then route (see *When it keeps coming out wrong*) |
| A question only running code can answer | The prototype detour: `/handoff` → `prototype` in a fresh session → the decision comes back |
| Move to another repo / tool, or fork a side task | `/handoff` |
| The old session died, ran out of quota, or is too long to trust | `/takeover <export / ID / URL / handoff file>` in a fresh session |
| Understand what it just said | `/wait-what` |
| Have the whole kit explained to me on one page, in my language | `/askcat` |
