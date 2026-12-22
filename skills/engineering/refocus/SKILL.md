---
name: refocus
description: "Re-anchor a long session on its requirements: re-read the active plan or spec, ticket, and every decision from its primary source, check what has actually been built against them, report the drift, and ask one round of questions about anything the sources leave ambiguous before continuing."
disable-model-invocation: true
argument-hint: "Optional: the plan, spec, ticket, or issue to anchor on"
---

# Refocus

The session has run long and the user thinks you have lost the thread. Assume they are right. Do not argue, and do not summarise from memory: memory is the thing that drifted.

Re-read the requirements from their **primary sources**, on disk, now. Check the work against them. Hand back a one-screen brief. Wait.

## Why this works

The requirements were written at the start of the window, where attention is weakest by now. The code you just wrote is at the end, where it is strongest. Re-reading the sources moves them to the end. That is the whole mechanism, which is why every step below says **read the file**, never **recall it**.

## 1. Find the primary sources

In this order. Read the full text of each one that exists.

1. **The current plan and ticket.** Follow the supplied reference or the active ticket's source, otherwise match `.scratch/*/plan.md`, a current spec or an issue to this change. Compare the ticket with the active plan revision, including its design, IDs, scope, constraints and acceptance. For story-led work, check the referenced original entries and corrections when available. An obsolete ticket cannot override the plan. A completed plan is historical. Flag changed behavior and expired assumptions separately. An explained implementation change that preserves all commitments is allowed.
2. **Decisions made in this conversation missing from the plan.** Scroll back through the session for every place the user chose, corrected, or forbade something: "don't touch the auth module", "use the existing hook", "skip the migration for now", "actually, make it per-user". These live only in context, which makes them the most commonly dropped. Quote each one.
3. **`CONTEXT.md`** for the terms in play, and any **ADR** in the area the diff touches.

No plan, spec or ticket, no `CONTEXT.md`? Then the conversation is the only primary source. Say so in the brief and carry on.

## 2. Find out what has actually been built

Not what you believe you built. Run:

- `git status`, then `git diff <base>...HEAD` plus the uncommitted diff, where `<base>` is the branch's merge-base with `main` or the last commit before this session began.
- The typecheck, and the test files the diff touches.
- A grep for `[DEBUG-` tags, `TODO`s, and scratch files added this session.

## 3. Check one against the other

Three questions, each answered by pointing at a source line and a diff hunk, never by recollection:

- **Dropped**: which acceptance criteria, user stories, or conversation decisions have no change in the diff and are not already in the remaining work?
- **Drifted**: what is in the diff that no source asked for? Scope creep, a refactor nobody requested, speculative generality.
- **Contradicted**: does anything in the diff go against a decision, an ADR, or an out-of-scope line?

While answering, some items will not resolve: the sources are silent, or they disagree, or you can't tell whether the user meant it. Do not guess and do not bury them in a verdict. Collect them as **open questions** for step 4. An item is an open question when, and only when:

- the choice between approaches materially changes an agreed outcome and the sources leave that decision open;
- two sources disagree (plan vs. a conversation decision, conversation vs. an ADR);
- a conversation decision's scope is unclear ("don't touch auth": does the session middleware count?);
- something in the diff is unrequested and you cannot tell whether to keep it or revert it;
- something in **Done** passes its test but you cannot tell whether the behaviour matches what the user pictured.

Anything you can settle by reading more of the repo is not an open question; go read it.

## 4. The brief

One screen. Nothing before it; nothing after it except the question.

```
## Refocus

**Goal**: <one sentence, from the plan or the user's first message>
**Anchored on**: <the paths and issue ids you just re-read>

**Binding decisions** (plan, tickets, conversation, ADRs)
- <one line each; conversation-only decisions quoted>

**Done** (against the criteria)
- [x] <criterion> → <hunk or test that proves it>

**Remaining**
- [ ] <criterion>

**Drift**
- Dropped: <item and its source line> | none
- Drifted: <hunk and why no source asked for it> | none
- Contradicted: <hunk vs. the decision it breaks> | none
- Leftovers: <debug tags, stray files> | none

**Open questions**: <count> below | none

**Next**: <the single next step, or "blocked on Q1" if a question gates it>
**Context**: <continue | compact, seeded with this brief | handoff>
```

If there are open questions, they follow the brief as **one round**, in the `grilling` round format: numbered, each with the ambiguity stated in a sentence, the options if there are discrete ones, and your recommended answer so the user can accept it in a word. At most five. Order by what gates **Next** first.

```
❓ **Q1** - **<what is ambiguous>**: <the two readings, and which hunk / source line each comes from>

➡️ <your recommended answer, and the one-line reason>

---

❓ **Q2** - ...
```

This is one round, not a grilling session. Ask only what blocks continuing or would change a **Drift** verdict. If you have more than five, or the questions keep reopening the same criterion, the agreement needs clarification and the brief should say so under **Drift** rather than interrogate around it.

Also write the brief to the OS temp directory (`$TMPDIR`, falling back to `/tmp`, or `%TEMP%` on Windows) as `refocus-<timestamp>.md` and give the user the path: the brief is the summary a fresh session would want, so it is what a `/compact` instruction or a `/handoff` should be seeded with if the window is near its end.

Then ask. With no open questions: **"Is this right? Correct anything before I continue."** With open questions: the round is the ask; end it with **"And is the rest of the brief right?"** Either way, wait. Do not resume work until the user answers.

## 5. After the user answers

- Restate each answer with its actual scope. Keep a preference, delegation, proposal or deferral distinct from a binding decision. Confirmation of the brief alone does not approve a change to the story.
- If a decision changes a commitment, identify the affected IDs. Point to `/to-plan` to revise the plan and `/to-tickets` to reconcile affected tickets before resuming that work. A ticket comment alone cannot change the agreement.
- **Write clarifications back to the source they clarify.** For an existing criterion, append to the local ticket comments or the configured tracker within existing authorization. Keep any adjustment to a proposed method distinct from a change in scope. A clarified term goes into `CONTEXT.md`. Offer an ADR for hard-to-reverse choices. Show the proposed update before writing it. Preserve all existing approval rules.
- If a source contradicts the confirmed story or the agreement is unresolved, report the conflict. Point to `/match-story` for a gap in product intent, `/grill-with-docs` for broader design work or `/to-plan` for a revised execution plan. Stop before changing the agreement.
- One round is the budget. If the answers raise a second round of questions, that is the same signal: the agreement is incomplete. Escalate as above rather than loop.
- Reverting drift is work. Put it under **Remaining**; never undo it silently.
- Pick the **Context** line honestly. If the session still reasons sharply, continue: the brief has done its job in place. If it is near the end of its smart zone, say so and recommend `/compact` seeded with the brief's path, or `/handoff` if the work is moving. Do not push on degraded just because the brief looked tidy.

## Rules

- Brevity is the point. A brief that spills past one screen has become the thing it was meant to replace.
- Quote sources; never paraphrase a decision you could quote.
- Ask, don't assume. A verdict you are not sure of is an open question with a recommended answer, not a confident line in **Drift**. But a question you could answer by reading the repo is laziness; read first.
- Never rewrite the plan, spec or ticket from here. If the sources themselves are wrong, say so in **Drift** and let the user revisit the agreement.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
