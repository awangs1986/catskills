## What it does

The active `plan.md` is **the authority for developing the current change**. It explains the intended product, records how to build it and gives [to-tickets](./to-tickets.md) enough information to draft and check tickets without the original conversation or repository.

Your confirmed story remains the source of product intent. The plan preserves that meaning across the design, implementation, and acceptance checks. If the design conflicts with the story, revise the design. A changed product decision must be reflected in the plan before dependent tickets change.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

A [match-story](./match-story.md) handoff can contain both ready and blocked outcomes. The plan preserves the story revision, all affected IDs and reasons. Discussing a technical option does not make it mandatory. The agent can choose an approach for decisions you delegate.

## When to reach for it

You invoke this by typing `/to-plan`. The agent won't reach for it on its own.

| Your situation | Next step |
| --- | --- |
| The team can describe success and wants a technical approach | `/to-plan` in the discussion or with a reference to it |
| You selected findings from [fresh-code](./fresh-code.md) | `/to-plan <report path> <selected IDs>` keeps the selected IDs and checks the evidence against current code |
| People disagree about a result or a counterexample | [grill-with-docs](./grill-with-docs.md) to settle that question |
| You changed one part of an existing feature | `/to-plan` with the current plan and your correction. The revision identifies the affected design, tickets and checks |
| A current plan already covers the outcomes | [to-tickets](./to-tickets.md) with that plan |
| The project explicitly requires a published [spec](https://www.aihero.dev/ai-coding-dictionary/spec) | [to-spec](./to-spec.md) remains available |

## Prerequisites

Supply the original discussion or decision sources. With repository access, the agent checks the relevant code and tests. Otherwise it marks the baseline as unknown and labels proposed files and commands. Planning needs no tracker. The default location is `.scratch/<change>/plan.md`. You can also request an inline plan.

## What belongs in one plan

| Part | What another agent can recover |
| --- | --- |
| Scope and revision | Which agreement and code baseline govern, what changed and which tickets need reconciliation |
| Product design | Who uses the result, how their journey unfolds, what changes, which interactions matter and what they can observe at the end |
| Technical design | Proven implementations and relevant alternatives, module boundaries, interfaces, data and control flow, state ownership, constraints, failure handling, trade-offs, dependencies and fallback |
| Change impact | Where to start, which modules need edits, which callers need checking and which existing results should still hold |
| Acceptance | Which outcomes and prohibitions are binding, why each one is justified, and how to prove it on every affected path |
| Ticket guidance | The first independently demonstrable work, required outputs, safe parallelism, integration checks and blocked scope |

The agent checks the agreement in both directions. Each promise must have a home. Each mandatory detail in the plan must have a source that supports exactly that obligation. Finally the agent rereads the plan in isolation to check that the next agent can reconstruct the work.

## Reuse and architecture

For significant new work, the agent compares the repository's existing implementations with relevant mature open-source frameworks, libraries and reference projects. It checks upstream source, compatibility, maintenance and license obligations before recommending direct reuse, an API integration or a reference implementation. The plan gives a specific version, source and integration rationale where relevant. Custom code remains a valid choice when the alternatives do not fit or would cost more to maintain.

An **architecture invariant** is a property the project requires across changes. The plan identifies who owns each affected decision, why it matters, which operations it covers and where exceptions apply. It asks what would happen if the owner corrected the rule tomorrow. Any entry point still using the old rule needs a closer look.

| What changes | What you see in the plan |
| --- | --- |
| A new path performs a governed operation | The governing words and ID, the responsible module and a check that can expose a bypass even if the result looks right |
| Ownership, dependencies or responsibilities change | A focused Mermaid diagram with a stable anchor and baseline revision. It separates observed relationships, proposed changes and unverified paths, with links to existing architecture records |
| The structure stays the same | A reference to the existing view when useful. A local edit with no shared impact can still fit in four short lines after the title |

## How much freedom does an implementer have?

| Recorded decision | Consequence |
| --- | --- |
| Commitment, forbidden effect or binding decision | Preserve its ID, exact scope, source and proof. A change needs the applicable agreement. |
| Preference or delegated choice | Document the chosen approach and why. A compatible alternative remains possible. |
| Illustration | Preserve the intended comparison without importing incidental details. |
| Open or deferred work | Record it separately with the reasons and affected scope. Neither status creates a prohibition. |

The plan quotes your approval when you specify where to test. It keeps suggested checks and their sources separate. Confirming the story alone leaves the agent free to select appropriate tests within project rules.

## Common questions

**What keeps the next feature from copying a shortcut?**

The plan applies a decision by the operation it governs, even if the new feature never mentions the original module. It carries the rule and a way to check it into ticket guidance. An old shortcut or a limited exception gives a new feature no permission to bypass the owner. An implementation choice without a binding source stays open to revision.

**Does the plan replace our architecture records?**

No. The plan links to the overview and effective decisions and includes enough detail to draft tickets offline. For a new lasting decision it identifies where future changes should find it. Planning produces one document and leaves your project's decision process intact.

**What if I change just one behavior in a later conversation?**

Give the new agent your current plan and the change. The revised plan keeps existing requirement IDs, records the reason for the change and identifies affected tickets and checks. It separates the modules likely to need edits from callers that only need a regression check. Already accepted work stays visible. The agent flags old evidence that no longer proves the current result.

**Does every module need a ticket?**

No. Tickets follow observable outcomes. A suggested file or module helps the next agent find the work. It becomes mandatory only when an explicit decision or project rule requires it.

**What should I send to an agent that has never seen the project?**

Send just `plan.md` to an agent with [to-tickets](./to-tickets.md). It contains the local vocabulary, relevant current behavior, decisions, limits, shared contracts, dependencies and evidence needed for each outcome. References help check those facts later. If a material decision is missing, the agent identifies the affected work and keeps it open.

**What if the plan only covers part of the story?**

An omitted deliverable is a planning error. A partial plan identifies every blocked outcome and its reason. Only the independent ready work proceeds to tickets. A draft has no executable scope yet. Once a release ships or the plan is superseded, it becomes history.

**Do I have to run `/to-spec` before or after this?**

No. Start with the original discussion. Give the resulting plan directly to `/to-tickets <plan reference>`. After ticket approval, use `/implement-spec <plan reference>`. The command name still works with a plan and no spec file.

**Does one section mean one ticket?**

No. A section gathers the facts for a deliverable. A single public demo might prove several commitments, or one deliverable might need several separately verifiable tickets.

**Do I need to install `writing-for-agents` too?**

No. The plan already uses the relevant [writing principles](../productivity/writing-for-agents.md). The agent checks for omissions before design, keeps related facts together and describes observable results for restrictions. It needs no second writing skill or separate planning document.

**What if the proposed design turns out to be wrong?**

Use the probe and fallback in the plan. Explain a change of approach on the affected ticket. Changing agreed behavior, extending scope or dropping promised compatibility needs your decision. The implementation still honors the project's approval rules.

**How does the plan handle something I said to leave out?**

| What you decided | Where it goes |
| --- | --- |
| Explicit prohibition | A forbidden effect with an ID and an observable check for every affected path |
| Work postponed by agreement | Deferred work, with the reason if known |
| Unresolved decision | An open question identifying the affected work |

**Can the plan keep one deliverable from disappearing behind another?**

Each independently promised outcome gets its own checks. Any agreed interaction has its own check too. The ticket proposal shows where each ID lands.

## It's working if

- A fresh agent can locate the first change, see which assumptions need checking and explain how to demonstrate success.
- Each section and the shared rules it names explain how to accept that deliverable. Each shared restriction has a check on every affected path.
- You can trace each binding outcome back to an agreement and forward to ticket criteria.
- A consequential dependency or reuse choice has a credible source and trade-off, and the proposed structure can accommodate likely related changes without broad unrelated edits.
- A follow-up change leaves unrelated decisions intact. A fresh agent can identify the expected edit, name a shared contract at risk and explain how to check it where relevant.
- You can tell which paths will pick up a correction in the owner and which would still apply an older rule.
- An earlier release's temporary restriction stays in its historical context.
- Planning produces one document. You still approve the breakdown before tickets are published.

## Where it fits

The default planning step after an agreement, with [match-story](./match-story.md) available for a story check and [grill-with-docs](./grill-with-docs.md) for broader design work. [to-tickets](./to-tickets.md) drafts from this plan and [implement-spec](./implement-spec.md) checks approved tickets against it. [ask-matt](./ask-matt.md) maps the whole collection.
