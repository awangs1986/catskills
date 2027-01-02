## What it does

Use `handoff` to carry a live task to another [agent](https://www.aihero.dev/ai-coding-dictionary/agent). It leaves a short Markdown note with the goal, decisions, verified progress, outstanding work and one next step. You can hand over a conversation even if the project has no planning files.

When the agreement lives in documents, the note says what each one governs and where to find it. The agent saves the file in the OS temporary directory and returns its path. In a read-only [session](https://www.aihero.dev/ai-coding-dictionary/session), you get the text directly.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/handoff`; the agent won't reach for it on its own. Pass a note about what the next session is for, and the skill writes the document for that purpose.

There are four triggers, and only four:

| Situation | Why a file |
| --- | --- |
| Swapping harness (Claude → Codex) | The new harness cannot see the old [context](https://www.aihero.dev/ai-coding-dictionary/context) |
| Moving to a different directory or repo | A prototype directory is the common case |
| Sending the work to a colleague | They need something they can read |
| Forking a side task found mid-phase | You keep working; a second agent takes the fork |

For anything else (same harness, same directory, you are done [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) and moving to implementation), use `/compact`. [ask-matt](../engineering/ask-matt.md) has the ordered tree over all five options at a phase boundary.

## Branching is the use people skip

The skill's description reads like session resumption: write a summary, end here, resume there. Read that way, it looks like a worse `/compact`, so people skip it. The fork case is the one worth knowing. You **stay in your session** and hand a copy of the accumulated context to a second agent working in parallel.

That is what the detour through [prototype](../engineering/prototype.md) uses. You are deep in a design conversation, you hit a question that only running code will settle, and you do not want to spend the thread you built on finding out. Hand off to a prototype session, get the answer, hand the answer back, and reference it from the original thread. The work crosses over twice, your original conversation stays live, and you re-explain nothing.

Three of the five options at a phase boundary preserve different things: `/compact` preserves your intent, `/clear` preserves nothing, `/handoff` preserves the work's ability to move.

## What travels with the work

| Source in use | What the next person receives |
| --- | --- |
| [Story](../engineering/tell-a-story.md) | The intended experience, path, confirmed revision and relevant original entries or corrections by ID |
| [Plan](../engineering/to-plan.md) or existing spec | Which design and checks govern, the plan ID and revision, the index pointer for related work when available, what is ready and what is blocked |
| [Feature list](../engineering/to-list.md) | The file path, source revision or inline agreement, tested builds, evidence links and outstanding IDs |
| [Tickets](../engineering/to-tickets.md) | References, progress, dependencies and any stalled work |
| Conversation | Decisions and corrections with their message references, especially anything that lives only in the chat |
| Work so far | What was actually observed, supporting files or commits, local changes and gaps the destination needs to check |

The note flags local-only files, omits secrets and suggests skills for the next step. A pointer alone cannot move an ignored file into another checkout.

## Common questions

**How does the next session know what still needs testing?**

It uses existing evidence and leaves new checks for the next session. The note gives the last integration commit and separates integrated items from verified ones. It flags missing evidence, changed entry points, stalled attempts and the reason work stopped. An action with an unknown outcome needs a receipt before a retry.

**What if we never wrote a story, plan or tickets?**

The note carries the relevant user wording and enough context to resume directly. It preserves unfinished outcomes even when the last exchange discussed only one of them. You can also use any combination of documents without filling in the rest.

**Handoff or compact?**
`/compact` unless something is travelling. Staying on the same task is a compact, not a handoff. When the harness and directory stay the same and you need to stay in the loop, the phase-boundary tree ends at `/compact` most days. `/handoff` does not summarise better. Its advantage is that the result is a file you can carry somewhere `/compact` can't reach.

**So what's the actual difference between compact, clear and handoff?**
Each one preserves something different. `/compact` compresses this context and continues in a fresh window, so your intent survives. `/clear` empties the window and starts from nothing. That is correct when everything behind you is disposable, and you cannot undo it if it isn't. `/handoff` writes a portable file, so the work survives the move to somewhere else. All three turn a **[primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source)** (the conversation as it happened) into a **[secondary source](https://www.aihero.dev/ai-coding-dictionary/secondary-source)** (a summary of it). Continuing is the only option that doesn't, which is why you rule it out first.

**Where did my handoff file go?**
It goes to the temp directory, which is the most-reported problem with the skill. The paths are long, they differ per OS, and on Windows agents sometimes take several attempts to find the right one. Ask for the path back and keep it before you move on. Temp is deliberate, because a handoff is a document in transit, not an artifact you maintain. Temp is also not durable, as the next question explains.

**My handoff vanished between sessions.**
Some environments clear temp between sessions (Codex is the reported case), and a reboot empties `/private/tmp`. If the next session isn't starting within the hour, or is starting under a different harness, copy the file somewhere durable yourself as soon as it's written. The same applies to anything the document *points at*: if a dispatch references other files in temp, the next agent can't follow it.

**How do I actually hand it to the next agent?**
In a fresh session, use [takeover](./takeover.md) with the path or supply the text directly. The incoming agent checks the references and waits for confirmation before continuing.

**Is this the same as `/branch`, `--fork-session`, or the built-in `/handoff`?**
They are similar, not identical. `/branch` isn't a shipped skill here; `/handoff` is the canonical name. A fork inherits an exact copy of the context; this skill produces a *targeted* compression aimed at a stated next task, in a file. Where a fork will do (same machine, same harness, same directory), a fork is less work. The file is the better choice when the destination is somewhere the fork can't go.

**When does something belong in `CLAUDE.md` instead?**
Ask whether it's true next month. `CLAUDE.md` is standing context about the project, loaded into every session whether it's relevant or not. A handoff is about one piece of work in flight and is useless once that work lands. If you keep re-explaining a fact, it belongs in `CLAUDE.md`. A half-finished task belongs in a handoff.

**Will the next agent know why we made a decision?**

The note preserves consequential choices and rejected approaches with their reasons. When the reason is unknown, the agent can identify that gap without inventing a rationale.

## It's working if

- The document is a small fraction of the conversation, and the specs, issues and diffs appear in it as paths and URLs rather than as copied text.
- You can read it cold, without the original session open, and know what to do next and why.
- A fresh agent can tell what was agreed, which sources to check and what remains, even for a conversation-only task.
- In the fork case, your original session is unchanged when you come back to it.
- The suggested-skills section names the skill you'd have reached for yourself.
- Nothing in it is a key, a token, or a password.

## Where it fits

`handoff` is a **reach-for-it-anytime standalone**. It works between sessions rather than inside a build chain. It is a narrow one, and you'll use it less often than the other four options at a phase boundary. Its closest neighbour is [prototype](../engineering/prototype.md), because a prototype lives in its own directory and the round trip out and back is the move this skill is for. When you're at a boundary and unsure whether to continue, clear, hand off, delegate or compact, [ask-matt](../engineering/ask-matt.md) has the tree that orders those five, and routes you across the rest of the set.
