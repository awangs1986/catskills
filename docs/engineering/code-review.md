## What it does

`code-review` reviews the diff between `HEAD` and a fixed point you name (a commit, a branch, a tag, `main`, `HEAD~5`) along two axes. **Standards** checks project conventions and architecture decisions. **Spec** checks the behavior and any required technical approach in the active plan, ticket or [spec](https://www.aihero.dev/ai-coding-dictionary/spec). Each axis runs in its own [sub-agent](https://www.aihero.dev/ai-coding-dictionary/subagent) so neither sees the other's reasoning.

The skill never merges or re-ranks the two axes. The report ends with a worst issue *per axis* and declines to name a single winner across them. A change can pass one axis and fail the other. Code that follows every convention but implements the wrong thing passes Standards and fails Spec. Code that does exactly what the [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) asked but breaks the repo's conventions does the reverse. A blended verdict lets the passing axis hide the failing one.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

Type `/code-review`, or the agent reaches for it automatically when you ask to review a branch, a PR, work in progress, or anything "since X".

| Your situation | Reach for |
| --- | --- |
| A diff exists and you want to know if it is built right *and* is the right thing | `code-review` |
| You want bugs hunted in the diff: null paths, races, off-by-one | Claude Code's own built-in review, not this one (see the name clash below) |
| Nothing is written yet and you want it written test-first | [tdd](./tdd.md) |
| A prepared plan needs building, review included | [implement-spec](./implement-spec.md), which calls this skill itself |
| The whole codebase has drifted, not one diff | [improve-codebase-architecture](./improve-codebase-architecture.md) |
| Something is broken and you do not know why | [diagnosing-bugs](./diagnosing-bugs.md) |

You must supply the fixed point. If you do not, the skill asks for one rather than guessing. Before it spawns anything, it checks that the ref resolves and that the diff is not empty, so a mistyped branch name fails in front of you instead of inside two sub-agents.

## Prerequisites

The Standards axis needs nothing. It reads whatever the repo documents (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, and the like) and falls back on a built-in baseline when the repo documents nothing.

The Spec axis compares the diff against agreed behavior. Sources are considered in this order.

1. The supplied plan, [feature list](./to-list.md), ticket or other explicit source and its associated checks.
2. Issue references in commits and their linked plans.
3. A matching index entry or the original files under `.scratch/`, `docs/` or `specs/`.
4. Your clarification when no source matches.

A plan or feature list works without tracker setup. Completed plans count as history unless you are reviewing that release. The report discloses a skipped axis when no requirements source exists.

## The two axes

| | Standards | Spec |
| --- | --- | --- |
| Question | Is it built right? | Is it the right thing? |
| Reads | Standards and decisions at the merge base, authorized changes and the smell baseline | Active commitments and list or ticket checks |
| Reports | Documented breaches (can be hard), and smells (always judgement calls) | Missing or partial requirements, scope creep, requirements implemented wrongly |
| Every finding cites | The standards file and the rule, or the named smell plus the hunk | The binding source and criterion |

This design exists to avoid a generic review skill that does not know your standards. Such a skill flags what is deliberate in your codebase and misses the invariants your codebase depends on. So the repo's own documentation is the [primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source) on the Standards axis, and **the repo always overrides**.

The **smell baseline** sits under the repo's standards. It is twelve code smells from chapter 3 of Fowler's _Refactoring_: Mysterious Name, Duplicated Code, Feature Envy, Data Clumps, Primitive Obsession, Repeated Switches, Shotgun Surgery, Divergent Change, Speculative Generality, Message Chains, Middle Man, Refused Bequest. Each is a labelled heuristic ("possible Feature Envy"), never a hard violation. Each states what the smell is and how to fix it, so a finding comes with a fix attached rather than only a complaint. The reviewer reuses verified tool results and checks what falls outside their coverage.

## Common questions

**Can a passing list hide a bug in the diff?**

Yes. The reviewers follow the list to the original agreement and compare the evidence with the reviewed build. Earlier proof still counts where the behavior and relevant paths are unchanged. A second entry point can bypass the agreed owner even if it returns the same value. The report distinguishes a demonstrated defect from a path that still needs evidence.

**How does the review find a shortcut if the original module never changed?**

It traces the new entry point to its effect and works backward to find who actually decided the outcome. That reveals paths that skip the owner entirely or call it and then ignore its answer. The reviewer compares the original decision, intended change and integrated code, including interactions between tickets.

**What if the same change also updates the diagram or the rule?**

The reviewer checks the earlier version at the merge base and looks for the authority behind the revision. An approved replacement can pass. A diagram redrawn to match a shortcut cannot approve it. The report distinguishes new violations from older drift, possible risks and missing evidence.

**It collides with Claude Code's own `/code-review`. What do I do?**

This is the most reported problem with the skill, and it is not fixed. Claude Code ships its own `/code-review`, which does something different: it hunts bugs in the diff, where this one checks spec compliance and repo standards. When you install this library, one of them wins, and which one depends on how you installed:

- **Plugin marketplace.** Every skill gets a `mattpocock-skills:` prefix, and the built-in becomes hard to reach at the unqualified name.
- **Plain skills install.** The local file wins, and this skill shadows the built-in.

One answer is to remove Claude Code's built-in skills entirely. That saves a lot of [context](https://www.aihero.dev/ai-coding-dictionary/context), and the collision stops mattering. The shadowing itself is arguably a Claude Code [harness](https://www.aihero.dev/ai-coding-dictionary/harness) bug (a skill author should be free to name a skill anything), so the other answer is to rename the local copy. `npx skills update` undoes an edit to the frontmatter or a renamed directory. The durable workaround users report is to fork the skill to a new name and drop `code-review` from the managed set. Keep a note of the commit you forked from so you can re-sync by hand.

**Its sub-agents keep invoking `/code-review` again and spawn more agents.**

This is a known open bug. Several people have reproduced it, in more than one harness. The Standards and Spec prompts do not forbid delegation, so a sub-agent can find the skill again and fan out again. One report reached more than 50 agents. The fix people have applied on forks is one line appended to both sub-agent briefs: "Do not invoke `/code-review` or spawn additional agents: perform this review directly." Some prefer to handle it at the harness level so every skill inherits the guard. Neither is in the shipped skill yet. If you run this unattended, watch the agent count.

**Should I run it in the same [session](https://www.aihero.dev/ai-coding-dictionary/session) that wrote the code?**

Prefer a fresh one. As one reader put it: "Same context reviewing itself isn't review, it's confirmation bias with a slash command." An agent that reviews in the authoring session has every assumption that shaped the code in its context. An independent reviewer would not have that context. The recommended [implement-spec](./implement-spec.md) workflow calls this review after integration, with reviewer subagents separate from the workers. The independent version is to invoke `/code-review` yourself from a clean session.

**After every ticket, or once at the end?**

Both work, and the skill does not decide for you. Per-ticket keeps each diff small enough that the Spec axis has one clear spec to check against, while `implement-spec` performs its final review over the whole integration branch. Batching to the end of a branch catches interactions between tickets that the per-ticket passes each miss. If you are unsure, review per ticket and run one final pass against the branch point.

**Can I trust the findings?**

Not without checking. Sub-agent output is a hypothesis, not evidence. One team reported a dozen breaking changes that prose-based reviews had missed. The skill combines the two reports as they are, or lightly cleaned. It does not re-verify each claim against the files, so a finding can cite the wrong location or overstate an impact. Read the citation on each finding before you act on it. The skill requires every finding to carry a citation (a standards rule, a smell plus its hunk, or a spec line), and that is what makes the findings checkable.

**Why does it find new problems every single time I run it?**

Each fix adds new code to review, and the judgement-call half of the Standards axis gives different results from run to run. One reader described the loop: "/code-review and /improve-code-architecture always find new stuff every time. I implement fixes, rerun these skills, and again and again." There is no convergence guarantee. Check every citation before acting. In a standalone review, treat the findings as leads rather than repeatedly chasing a report with no smells. In [implement-spec](./implement-spec.md), repair confirmed findings and recheck the latest integration tip; record evidence for rejecting unsupported findings. Judgement-call smells remain distinct from hard violations, and known unresolved failures still block close-out.

**Does it review my uncommitted work?**

No. It diffs `<fixed-point>...HEAD`. The three-dot form measures from the merge-base and excludes staged and working-tree changes. If `implement-spec` has not made an interim commit, the review cannot see the work that is about to go into the next commit. Commit first, then review, then amend or add a fixup.

## It's working if

- It refuses to start on a bad ref or an empty diff, before any sub-agent is spawned.
- The report arrives as two separate blocks under `## Standards` and `## Spec`, not one merged list.
- Each architecture violation identifies the decision, actual path and consequence. A review can distinguish an allowed alternative from a new bypass even when both produce the expected output.
- Standards findings cite the governing rule or the named smell with its hunk. Spec findings identify the applicable commitment.
- The closing summary gives a worst issue per axis and declines to pick an overall winner.
- With no applicable source, the report identifies the missing evidence and skips that axis.

## Fork integration

This fork retains the Standards and Spec axes, the Fowler smell baseline, and a conditional [security-review](./security-review.md) when routes, authentication, queries, environment settings, or dependencies change.

## Where it fits

`code-review` is the review step near the tail of the build chain: `grill-with-docs → to-plan → to-tickets → implement-spec → code-review → retro`. It also stands alone on any branch or PR you point it at.

- [implement-spec](./implement-spec.md) is the closest neighbour. It calls this skill after integration, verification, and test audit, then fixes findings and reviews the latest integration tip before close-out.
- [retro](./retro.md) comes after it and tunes it. When a session shows the review missing a class of mistake, `retro` proposes the check or the `CODING_STANDARDS.md` rule the Standards axis then reads.
- [pr](./pr.md) writes the pull request body once the reviewed work goes up.
- [to-plan](./to-plan.md) and [to-tickets](./to-tickets.md) give the Spec axis concrete commitments and ticket checks. A justified design adjustment is allowed when those commitments still hold.
- [improve-codebase-architecture](./improve-codebase-architecture.md) is the whole-codebase counterpart, because this skill only looks at one diff.

[ask-matt](./ask-matt.md) routes across the whole set when you are unsure which skill the situation wants.
