## What it does

`fresh-code` revisits existing code, including parts no recent change touched. It follows a user action across modules, tries to reproduce incorrect results and ranks worthwhile improvements. A confirmed bug needs both a current promise and an observed counterexample.

The review leaves product files alone. Its report records what was checked, what remains uncertain and how another [agent](https://www.aihero.dev/ai-coding-dictionary/agent) could verify a proposed fix. You choose which findings become work.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

Type `/fresh-code`, or ask the agent to reassess an existing project after a model upgrade. It can reach for this skill automatically. No tracker, previous report or model history is required.

| Situation | Starting point |
| --- | --- |
| A long-running project needs a fresh look | `/fresh-code` |
| You have time for a sample of one area | `/fresh-code quick src/export` |
| You want to look for failures in existing behavior | `/fresh-code bugs` |
| Several products share a service | `/fresh-code deep` to cover modules and their interactions in batches |
| A new model can revisit unresolved questions | `/fresh-code revisit` with the previous report path |
| A branch needs review before merge | [code-review](./code-review.md) |
| A specific operation already fails | [diagnosing-bugs](./diagnosing-bugs.md) |

## Reading the evidence

Imagine you retry an export after a timeout. You receive a second success message. Did the product create two exports? The answer depends on the promised retry behavior and the jobs actually saved.

| Evidence | Conclusion |
| --- | --- |
| A replay with the same request ID created two jobs despite a one-job guarantee | Confirmed bug. Check that distinct requests still create separate jobs after the fix. |
| Two clients have to maintain duplicate retry logic that already diverged | Improvement. Compare their behavior before and after any consolidation. |
| Only the two responses are visible, or the retry contract is unclear | Unconfirmed. Check persisted jobs or settle the contract before proposing a repair. |

## Common questions

**Are two similar safeguards redundant?**

They may protect different paths or cover different failures. A simplification proposal needs a concrete cost and a check that preserves the required protection. An unclear purpose stays unconfirmed.

**Will a new model rewrite working code to suit its preferences?**

The review only writes its report and isolated probes. The model checks design decisions and existing safeguards before recommending a change. Age and coding style alone are insufficient evidence.

**How can I continue in a fresh session?**

Keep the report path and finding IDs. By default the report goes in the project's review location or `.scratch/fresh-code/<timestamp>.md`. A revisit preserves IDs and checks earlier failures against current behavior. It also looks at paths the last pass missed.

**Can I hand only some findings to another model?**

Yes. For example, type `/to-plan .scratch/fresh-code/20261219-120000.md FC-01 FC-03` with your actual path and choices. Selected IDs keep their evidence, dependencies and regression checks. Other suggestions stay outside the agreement.

## It's working if

- You can see which unchanged paths and cross-product interactions were checked and which were missed.
- A confirmed defect has a concrete input, an expected outcome and an observed failure you can trace.
- A blocked check stays visible. A clean review can end without any proposed edits.
- The next reviewer can retry an unresolved case without the original chat.

## Where it fits

A periodic review alongside [fresh-agent](./fresh-agent.md) for instructions and [fresh-spec](./fresh-spec.md) for existing specifications. Selected work goes through [to-plan](./to-plan.md), [to-tickets](./to-tickets.md) and [implement-spec](./implement-spec.md). [ask-matt](./ask-matt.md) maps the complete workflow.
