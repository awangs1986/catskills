## What it does

Recover the active task after an interruption or context compaction. The agent follows the project index when available, checks original decisions against current work and brings back a one-screen brief. It waits for you to confirm or correct the return point.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

Type `/refocus` in the current session. Only you can start the check.

| Your situation | Reach for |
| --- | --- |
| Long session, the agent seems to have lost the thread, and you want to stay in this window | **`/refocus`** |
| You only want to check the product against the original story | [story-verify](./story-verify.md) for a read-only comparison |
| One message didn't land and you want it re-explained | [wait-what](../productivity/wait-what.md) |
| The work is moving to another directory, harness, or person | [handoff](../productivity/handoff.md) |
| The window is nearly full and you need to compress | `/compact`, seeded with the brief `refocus` just wrote |
| You want the diff judged against standards and commitments | [code-review](code-review.md). `refocus` checks *alignment mid-build*; `code-review` checks *quality at the end* |

## Prerequisites

You can supply a story, plan, spec, [feature list](./to-list.md), ticket or issue. With no argument the agent follows the current change, including the project's story location and `.scratch/<change>/story.md`. A plan index can lead it back to earlier revisions and their sources. A confirmed inline story works too. No tracker setup or new document is required.

## Where did the change go off course?

Your [confirmed story](./tell-a-story.md) establishes the intended experience. The [active plan](./to-plan.md) governs development. The agent checks the story revision, original entries and corrections against the plan, then checks each outcome against the work itself.

| First difference | What the brief should identify |
| --- | --- |
| Story to plan | The original entry, the affected plan section or missing outcome, and what the user would lose |
| Plan to list or [tickets](./to-tickets.md) | The plan requirement and the missing or conflicting acceptance check |
| Agreement to actual behavior | The promised result, the result supported by evidence and where they diverge |
| Evidence is incomplete | Which comparison remains unverified and what observation would settle it |

## Drift

The brief groups findings into three kinds of **drift**.

| Kind | Meaning |
| --- | --- |
| **Dropped** | A promised outcome disappeared from the plan, list, tickets or work still scheduled |
| **Added without support** | A new behavior or constraint appeared without a supporting decision |
| **Contradicted** | The design, acceptance check or implementation conflicts with a confirmed result or binding rule |

The agent distinguishes unfinished work from omissions. A deferred outcome stays visible. An adjustable engineering choice can change while preserving the promised result.

## One round, then escalate

The agent resolves what it can from the sources. You get at most one round with up to five questions, each with a recommended answer. Only decisions that affect the finding or the next step belong here.

| What comes back | What happens to it |
| --- | --- |
| An answer that clarifies an existing criterion | The agent shows the proposed ticket comment and records it within the permissions you gave |
| A change to a promised result | Identify the affected IDs and revise the plan before reconciling the affected list items or tickets |
| An answer that sharpens a term | Update the existing glossary when appropriate and authorized |
| A hard-to-reverse choice | Offered as an ADR |
| An unresolved product decision | Use [match-story](./match-story.md) for a gap in the intended experience or [grill-with-docs](./grill-with-docs.md) for a broader design decision |

## Common questions

**Does an aside change the task?**

A progress question or future idea stays separate. An explicit switch, correction, pause or cancellation changes what the agent may do next. Confirming the brief never turns a design discussion into an implementation request.

**What if the index says the work is finished?**

The agent checks the original source, latest integration commit and evidence for each relevant entry point. The brief separates integration, recorded passes with evidence and new spot checks. A different plan revision needs reconciliation first. A standalone list can be checked directly against its inline agreement. A missing observation calls for a check. A demonstrated regression calls for repair. Use [setup-cat-skills](./setup-cat-skills.md) with `rebuild` to repair navigation separately.

**What if we never wrote a story?**

The agent compares your original decisions with available results, even if there are no planning files or tickets. If a referenced source is inaccessible, the brief keeps its pointer and marks the affected comparison unverified.

**What happens if I corrected my story?**

Only a confirmed correction changes the passage it addresses. The brief identifies any affected requirement that still follows the earlier wording. Confirming the brief leaves the story unchanged.

**Isn't this just `/compact`?**

Run `/refocus` first to compare the original agreement with the work. If you need to shorten the session, give `/compact` the path to the saved brief. In a read-only session, copy the brief from the chat.

**Why does it make me confirm before continuing?**

Confirmation gives you a chance to correct the agent's reading of the agreement before it resumes. A preference stays adjustable. If a correction changes the product, the brief identifies the plan and execution record that need updating.

**How is the question round different from `grill-with-docs`?**

`grill-with-docs` settles choices that affect delivery. `refocus` asks a single round about the places where the current work and the agreement disagree.

**Can the agent run it on its own when it notices it is drifting?**

Only you can invoke `/refocus`. The agent can suggest it if you describe a mismatch.

## It's working if

- You can identify the current task, what you put aside and the exact decision or action to return to.

- You know which item to check next and why, even when the code landed before its verification.
- The brief names the story revision and relevant entries, or explains which evidence is missing.
- You can see where a promise disappeared, including an omission that never reached a code change.
- The next step targets the earliest problem. If the implementation alone drifted, the original agreement stands.
- It asks only about decisions the sources leave open, then waits for you to confirm or correct the brief.
- You can carry the brief into [takeover](../productivity/takeover.md) with each source’s role, location and known revision, or the relevant conversation decisions alone.

## Where it fits

Use `refocus` on its own during a build. [wait-what](../productivity/wait-what.md) explains a single message. [handoff](../productivity/handoff.md) can take the brief to a new session. See [ask-matt](./ask-matt.md) for the full workflow.
