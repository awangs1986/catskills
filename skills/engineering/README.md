# Engineering

Skills I use daily for code work.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[retro](./retro/SKILL.md)**: Review a coding session and propose improvements to the agent environment: navigation, checks, standards, tooling, and instruction quality.
- **[implement-spec](./implement-spec/SKILL.md)** runs a feature list or approved tickets, checks governed paths before integration and verifies the result against the agreement.
- **[ask-matt](./ask-matt/SKILL.md)**: Ask which skill or flow fits your situation. A router over the user-invoked skills in this repo.
- **[vibe](./vibe/SKILL.md)**: Solo developer's dispatcher: puts you on one of four lanes (build, fix, review, tidy), sizes the work, and names the exact next command. A curated subset of the map for one person working alone.
- **[tell-a-story](./tell-a-story/SKILL.md)** saves the confirmed story verbatim and offers an optional `/match-story` check.
- **[match-story](./match-story/SKILL.md)** checks the whole journey, feasibility and observable proof, then offers one optional discussion of a technical approach consistent with the story.
- **[refocus](./refocus/SKILL.md)** recovers the current goal and progress after interruptions or compaction. It uses the index when available and confirms where to resume.
- **[grill-with-docs](./grill-with-docs/SKILL.md)** asks about decisions that change the result or its acceptance, recording stable terms and hard-to-reverse choices in the glossary and ADRs.
- **[triage](./triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[setup-cat-skills](./setup-cat-skills/SKILL.md)** offers FULL for a project index and tracker, QUICK for local tickets, or `rebuild` for navigation alone.
- **[setup-feedback-loops](./setup-feedback-loops/SKILL.md)**: Audit and wire the feedback loops the other skills spend (typecheck, lint, tests, formatter, smoke test, dev logs, browser, pre-commit guardrail), prove each one goes red, and record the commands in `docs/agents/feedback-loops.md`. Run once per repo, again when the stack changes.
- **[to-plan](./to-plan/SKILL.md)** writes a standalone plan, prepares a feature list for ready local work and maintains an existing index.
- **[to-spec](./to-spec/SKILL.md)** publishes a traditional specification when explicitly needed.
- **[to-tickets](./to-tickets/SKILL.md)** checks the draft against the plan, resolves dependencies and selects public test boundaries before asking whether to publish at that ticket size.
- **[implement](./implement/SKILL.md)**: Compatibility entry for existing calls; prefer `/implement-spec` for new builds.
- **[cattytest](./cattytest/SKILL.md)**: Design the test cases that prove the software did what you wanted, from your side of the screen: what a person does, with what data, and what must be true in the world afterwards. Not the agent's gates. Ends in a test-cases sheet `verify` walks and you can run by hand.
- **[wayfinder](./wayfinder/SKILL.md)**: Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on the issue tracker, resolved one at a time until the way to the destination is clear.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[pr](./pr/SKILL.md)**: Write a concise PR body with a visual summary, before/after evidence, and the reversibility and scope of the merge.
- **[fresh-agent](./fresh-agent/SKILL.md)**: Streamline bloated AGENTS.md files: remove proven stale guidance, merge repeated rules, and reorganize instructions while preserving effective constraints and approvals.
- **[fresh-code](./fresh-code/SKILL.md)** Revisit existing code, reproduce bugs and rank improvements for a separate planning pass.
- **[fresh-spec](./fresh-spec/SKILL.md)**: Refresh an existing spec from current code evidence, retaining unmet requirements and flagging unresolved differences.
- **[prototype](./prototype/SKILL.md)**: Build a throwaway prototype to answer a design question: a single shareable HTML file for state/logic, or several toggleable UI variations.

- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug → minimise → hypothesise → instrument → fix → regression-test.
- **[research](./research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo, run as a background agent.
- **[tdd](./tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[domain-modeling](./domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model by challenging terms, stress-testing with scenarios, and updating `GLOSSARY.md` and ADRs inline.
- **[codebase-design](./codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: small interfaces, clean seams, testable through the interface.
- **[to-list](./to-list/SKILL.md)** turns a plan, current spec or settled small task into a local JSON feature checklist. Revisions preserve applicable evidence.
- **[story-verify](./story-verify/SKILL.md)** checks the actual experience against the confirmed story at any stage. It reports drift and missing proof in chat without making changes.
- **[verify](./verify/SKILL.md)** runs the product and gathers evidence per criterion. Technical results and story findings stay separate.
- **[security-review](./security-review/SKILL.md)**: Check a diff for the five security failures solo-built apps actually ship: secrets in the bundle, routes without per-record authorisation, unvalidated input, data access that bypasses RLS, unaudited dependencies. A conditional third sub-agent of `code-review`.
- **[test-audit](./test-audit/SKILL.md)**: Do the tests behind a change protect the business logic or only pass? Translates each test into a plain-language claim the domain expert can judge, maps claims to the acceptance criteria, and runs a targeted mutation probe. `implement-spec` calls it after `verify`.
- **[code-review](./code-review/SKILL.md)** reviews a diff in parallel against project standards and architecture decisions (**Standards**) and the agreed plan, ticket or spec (**Spec**).
- **[wizard](./wizard/SKILL.md)**: Generate an interactive bash wizard that walks a human through steps only they can perform: provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover.
