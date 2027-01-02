---
name: code-review
description: "Review a branch, PR or committed changes since a fixed point. Compare project standards and architecture decisions with the code, and agreed behavior with the active plan, issue or spec. Report both reviews side by side. Use for diff reviews, architecture drift in a change or requests to review since a ref."
---

Two-axis review of the diff between `HEAD` and a fixed point the user supplies:

- **Standards**: does the change follow the project's standards and preserve its governing architecture decisions?
- **Spec**: does the code deliver the active plan's commitments or the originating issue's agreed behavior?

Both axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings.

Use the configured issue tracker for tracker references. A supplied plan or other readable source can be reviewed directly.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is against the merge-base). Also note the list of commits via `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside two parallel sub-agents.

### 2. Identify the source for the Spec axis

Use the supplied plan, list, ticket or other explicit source. Otherwise follow project index links, issue references in commits and matching change files under `.scratch/` (including ignored files), `docs/` or `specs/`. Check change and version. Use past plans only for their release. Ask for the intended source if unclear. Skip this axis only without a requirements source.

For `feature_list.json`, resolve `source.path` relative to the list and check `source.revision`, or use the standalone `source.agreement`. Flag mismatches. Check the original for omitted commitments. Open each relevant `evidence.ref`. Trace changes since the tested build. Invalidate proof only for affected paths or obligations. Give both reviewers relevant item IDs, mapped `requirements`, steps and evidence references with their tested builds and observations. Keep the list unchanged.

### 3. Identify the standards sources

Read the repo's coding standards and contribution guides. For affected operations find the applicable architecture decision records (ADRs) and diagrams. Use the three-dot diff's merge base for the prior rules, views, checks and implementation, including sources modified or removed in this diff. Identify intended changes and their authority from the plan, project rules and accepted decisions. An expired plan alone cannot impose a continuing rule.

**Architecture review brief for Standards** (pass this with the sources in step 4)

Compare the decisions in force at the base, intended changes and actual integrated code. Trace affected entry points forward to their effects and trace those effects back to whoever actually controls them. Follow unchanged files and interactions across commits where needed. Look for paths that never call the designated owner, duplicate its rule or ignore its decision. A call alone cannot prove control. Allow equivalent indirect routes and exceptions within their documented scope.

If a decision, diagram or enforcing check changed, independently verify what authorized the change and what the check still covers. Matching code and diagrams alone prove no approval. Cite the rule, actual code path and consequence for each new violation. Separate prior drift, advisory risks, authorized evolution and gaps in evidence. Give the smallest missing check for an unresolved path. Without a binding source, describe a structural concern as a risk.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Skip duplicate findings already covered by tooling. Still review changes to the checks themselves and paths outside their coverage.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn both sub-agents in parallel

**Standards sub-agent prompt** should include:

- The full diff command and commit list.
- The merge base, standards sources, relevant prior and proposed decisions and evidence for their scope, including binding decisions in the plan. Paste **the architecture review brief and smell baseline from step 3** in full. Supply relevant excerpts for sources the reviewer cannot access.
- The brief: "Report documented breaches with file, rule and affected path. Name baseline smells and quote the hunk. Treat smells as judgement calls and honor project standards over the baseline. Reuse verified tooling results within their coverage. Keep observations separate from violations. Under 400 words."

**Spec sub-agent prompt** should include:

- The diff command and commit list.
- The active plan or equivalent source, applicable list or ticket checks and relevant decisions. Compare each promised entry point and interaction with the reviewed tip. A shared helper or another path's PASS cannot prove this path. Distinguish a missing check, stale proof and a demonstrated defect.
- The brief: "Report missing, partial, extra or incorrect behavior. Cite the binding requirement or acceptance check for each finding, preserving its ID. Check evidence for each explicitly required technical route on every applicable path. Equivalent implementations are valid where the method is adjustable. Flag conflicts with historical tests without imposing expired restrictions. Under 400 words."

If the requirements source is unavailable, explain the skipped axis in the final report.

**Security sub-agent**, conditional. Spawn it alongside the other two when the diff touches any of: a route, server action, RPC or webhook handler; authentication or session code; a database query, migration, schema, or backend-as-a-service rule; anything under an `env` or config path; or a dependency manifest or lockfile. Invoke the "security-review" skill, passing the diff command, the commit list, and the fixed point. When none of the triggers is present, skip it and say so in one line.

### 5. Aggregate

Present the reports under `## Standards` and `## Spec` headings, and `## Security` when that sub-agent ran, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the axes are deliberately separate (see _Why two axes_). A `block` under Security is the one exception to "no winner across axes": it is stated first, on its own line, because nothing ships past it.

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
