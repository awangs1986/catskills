## What it does

The active `plan.md` is **the authority for developing the current change**. It explains the intended product and how to build it. Another agent can reconstruct a feature list or draft tickets from the plan alone. A repository index helps the next session find the plan and its history.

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
| You changed one part of an existing feature | Describe the correction to `/to-plan`. It looks up the existing plan, then identifies the affected design, tickets and checks |
| A long discussion was compacted and several plans are in flight | Start at the plan index linked from the root agent instructions. Find the work by goal and check the linked revision before resuming |
| A current plan already covers the outcomes | Use its existing list or tickets. [to-list](./to-list.md) can build a missing checklist directly from the plan. |
| The project explicitly requires a published [spec](https://www.aihero.dev/ai-coding-dictionary/spec) | [to-spec](./to-spec.md) remains available |

## Prerequisites

Supply the original discussion or decision sources. With repository access, the agent checks the relevant code and tests. Otherwise it marks the baseline as unknown and labels proposed files and commands. Planning needs no tracker. New plans default to `.scratch/<change>/plan.md`. Inline previews and read-only requests leave files untouched.

## What gets saved

For ordinary local work, an active plan with ready outcomes also gets a [feature list](./to-list.md), usually `feature_list.json` beside the plan. You only need to run `/to-plan`. The list records what to verify. The plan keeps the product decisions, engineering constraints and anything still blocked.

Ask for the plan alone to skip the list. Drafts, historical plans and fully blocked changes have no new list. A requested ticket workflow, mandatory tracker or active tickets for the same work keep the ticket route. A configured tracker alone leaves the choice open.

When a decision changes, the list retains stable IDs and usable evidence. Check the plan revision before continuing. If the list skill is missing or a save fails, keep the plan and use `/to-list <plan path>` to recover. The agent reports the mismatch and holds the outdated list out of execution.

## Finding a plan after context compaction

Planning checks project guidance for an existing index. When available, its entry links to the plan and the applicable list or tickets. Both planning and list generation work without an index. [Setup](./setup-cat-skills.md) owns index creation and the root pointer.

| In the index | What you can recover |
| --- | --- |
| Inventory | How many project documents were found, the counting scope, distinct plan files by lifecycle and related documents by type. Local-only files and gaps are visible |
| Plans grouped by goal | Stable plan ID, purpose, file link, revision, lifecycle and readiness, plus relevant stories, architecture views, decisions and tickets |
| Relationships | Parent work, the specific output required from a dependency, extensions and confirmed replacements |
| History | Which revision changed, what changed and why, including moves and splits. A revision saved at the same path keeps its earlier history |

Each authorized save updates only the relevant entries in an existing index. Follow the links for the relevant branch of work. The plan itself still contains the requirements, design and checks a fresh ticket writer needs.

## What belongs in one plan

| Part | What another agent can recover |
| --- | --- |
| Scope and revision | Which agreement and code baseline govern, what changed and which tickets need reconciliation |
| Lifecycle and readiness | Whether this revision governs and how much of the remaining agreement can move forward |
| Product design | Who uses the result, how their journey unfolds, what changes, which interactions matter and what they can observe at the end |
| Technical design | Proven implementations and relevant alternatives, module boundaries, interfaces, data and control flow, state ownership, constraints, failure handling, trade-offs, dependencies and fallback |
| Change impact | Where to start, which modules need edits, which callers need checking and which existing results should still hold |
| Delivery risks | Material failure modes, how to recognize them and what to do during rollout or recovery |
| Acceptance | Which outcomes and prohibitions are binding, why each one is justified, and how to prove it on every affected path |
| Ticket guidance | The first independently demonstrable work, required outputs, safe parallelism, integration checks and blocked scope |

The **coverage audit** at the end accounts for ready, blocked and already satisfied outcomes. It separates deferrals and retirements and flags missing sources, unmapped promises or unsupported criteria. A complex plan includes an index from each source through its requirement ID, design and checks to ticket guidance or an explicit reason to hold the work. See the [annotated example](../examples/plan-coverage.md).

## Which work can move forward?

The plan answers two questions separately. **Lifecycle** identifies the governing revision. Only `active` can guide new work. A `draft` can be reviewed. A `delivered` or `superseded` revision is history.

**Readiness** covers the remaining agreement before anyone selects a batch of tickets.

| Readiness | Meaning for an active plan |
| --- | --- |
| `all` | All remaining outcomes can go to ticket drafting. Real dependencies still determine build order. |
| `partial` | Independent outcomes can advance. The plan identifies what blocks the rest. |
| `none` | Nothing remains actionable. The plan records the reason. |

Leaving work out of this batch or deciding to answer a question later keeps the promise visible. Moving it out of the current delivery requires an explicit decision. Previously accepted outcomes stay linked to their evidence, with regression checks when affected.

## Reuse and architecture

For significant new work, the agent compares the repository's existing implementations with relevant mature open-source frameworks, libraries and reference projects. It checks upstream source, compatibility, maintenance and license obligations before recommending direct reuse, an API integration or a reference implementation. The plan gives a specific version, source and integration rationale where relevant. Custom code remains a valid choice when the alternatives do not fit or would cost more to maintain.

An **architecture invariant** is a property the project requires across changes. The plan identifies who owns each affected decision, why it matters, which operations it covers and where exceptions apply. It asks what would happen if the owner corrected the rule tomorrow. Any entry point still using the old rule needs a closer look.

| What changes | What you see in the plan |
| --- | --- |
| A new path performs a governed operation | The governing words and ID, the responsible module and a check that can expose a bypass even if the result looks right |
| Ownership, dependencies or responsibilities change | A focused Mermaid diagram with a stable anchor and baseline revision. It separates observed relationships, proposed changes and unverified paths, with links to existing architecture records |
| The structure stays the same | A reference to the existing view when useful. A ready local edit with one owner and no shared impact, migration or material rollout risk can fit in four lines after the title |

The agent considers performance, resource use, security, privacy, accessibility, data integrity and recovery. Only material risks appear in the plan. A migration may need compatibility checks, signals to watch, a stopping condition and a safe way to roll back or recover forward. The agent investigates uncertainty before the work that depends on the result. Routine edits need no risk register.

## How much freedom does an implementer have?

| Recorded decision | Consequence |
| --- | --- |
| Commitment, forbidden effect or binding decision | Preserve its ID, exact scope, source and proof. A change needs the applicable agreement. |
| Preference or delegated choice | Document the chosen approach and why. A compatible alternative remains possible. |
| Illustration | Preserve the intended comparison without importing incidental details. |
| Open or deferred work | Record it separately with the reasons and affected scope. Neither status creates a prohibition. |

A **test boundary** is the public interface where you can observe the promised result. The plan quotes your approval if you specified one. It records the machine or environment separately. Confirming the story alone leaves the agent free to select appropriate checks within project rules.

## Common questions

**Do repeated tests and notes make an old safeguard mandatory?**

They can all reflect one assumption. The plan checks what current rules or risks require, what existing protection covers and how a new restriction would affect normal use or recovery.

**Will the first run pick up plans I wrote months ago?**

Planning follows the relevant originals. For a project-wide inventory including older local plans, use `/setup-cat-skills rebuild`.

**What if two plans are active or the index is stale?**

The agent checks the requested scope and linked originals. Separate workstreams can be active at the same time. A draft may propose a replacement while the original plan still governs. The next save updates this plan’s entry and preserves unrelated notes. If two candidates still fit and would change the work, the agent asks which one you mean.

**Does the index travel to another checkout?**

The pointer, index and referenced files each need to be available there. A local-only plan can be recovered in the same checkout after compaction. A second checkout needs access to the underlying file too.

**Will an older plan with a single status still work?**

Yes. The agent treats the old `active`, `partial` and `draft` labels as hints about readiness. It checks the original scope and whether the revision has been delivered or replaced before using it. Existing identifiers survive. Without project conventions, new sources, requirements and questions start at `SRC-01`, `REQ-01` and `GAP-01`.

**Does a complete coverage audit mean the feature passed?**

No. It tells you where the plan accounts for each promise. Several sources can support one requirement, and one source can contain several. An unverified source stays visible. Runtime evidence comes from the implementation and verification steps.

**What keeps the next feature from copying a shortcut?**

The plan applies a decision by the operation it governs, even if the new feature never mentions the original module. It carries the rule and a way to check it into ticket guidance. An old shortcut or a limited exception gives a new feature no permission to bypass the owner. An implementation choice without a binding source stays open to revision.

**Does the plan replace our architecture records?**

The plan links to the overview and effective decisions and includes enough detail to draft tickets offline. For a new lasting decision it identifies where future changes should find it. The index links back to those sources. Your project's decision process still applies.

**What if I change just one behavior in a later conversation?**

Give the new agent your current plan and the change. The revised plan keeps existing requirement IDs, records the reason for the change and identifies affected tickets and checks. It separates the modules likely to need edits from callers that only need a regression check. Already accepted work stays visible. The agent flags old evidence that no longer proves the current result.

**Does every module need a ticket?**

No. Tickets follow observable outcomes. A suggested file or module helps the next agent find the work. It becomes mandatory only when an explicit decision or project rule requires it.

**What should I send to an agent that has never seen the project?**

For a fresh breakdown, send just `plan.md` to an agent with [to-list](./to-list.md) or [to-tickets](./to-tickets.md). It contains the local vocabulary, relevant current behavior, decisions, limits, shared contracts, dependencies and checks. For ongoing work, include the existing record and its evidence so progress survives.

**What if the plan only covers part of the story?**

An omitted deliverable is a planning error. A plan with partial readiness still accounts for the whole agreement. Only the independent ready work in the active revision proceeds to tickets.

**Do I have to run `/to-spec` before or after this?**

No. Start with the original discussion. When ready to build, use `/implement-spec <list path>` for a feature list or `/implement-spec <plan reference>` for approved tickets. You start execution separately.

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
- You can follow each binding outcome back to an agreement and forward to a ticket check or a named reason it cannot proceed.
- You can distinguish a blocked promise from work you explicitly postponed, even if neither appears in this batch of tickets.
- For a risky release, the plan identifies a failure signal and a recovery option. A local edit still has a short coverage statement.
- A consequential dependency or reuse choice has a credible source and trade-off, and the proposed structure can accommodate likely related changes without broad unrelated edits.
- A follow-up change leaves unrelated decisions intact. A fresh agent can identify the expected edit, name a shared contract at risk and explain how to check it where relevant.
- You can tell which paths will pick up a correction in the owner and which would still apply an older rule.
- An earlier release's temporary restriction stays in its historical context.
- A fresh session can follow the root pointer to the correct revision and trace dependencies. Saving it again leaves a single entry and a single pointer.
- A ticket writer can work from the selected plan alone. You still approve the breakdown before publication.

## Where it fits

The planning step after agreement, with [match-story](./match-story.md) available for a story check and [grill-with-docs](./grill-with-docs.md) for broader design work. [implement-spec](./implement-spec.md) checks the feature list or approved tickets against this plan. [ask-matt](./ask-matt.md) maps the whole collection.
