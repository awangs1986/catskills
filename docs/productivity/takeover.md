## What it does

Use `takeover` in a fresh [session](https://www.aihero.dev/ai-coding-dictionary/session) when the previous one ended or became hard to follow. Supply a conversation ID, export, URL, pasted exchange or [handoff](handoff.md). The agent recovers the agreement and checks current progress without needing a reply from the old session.

It shows a short account of where work stopped and asks you to confirm before it changes anything. You can resume from the conversation alone.

<!-- cat-skills:conversation-doc:start -->
Conversation follows the [shared style](../../.agents/conversation-style.md): warm, gentle, and natural, with `喵！` at prose paragraph boundaries. Commands and technical artifacts stay exact.
<!-- cat-skills:conversation-doc:end -->

## When to reach for it

You invoke this by typing `/takeover` (or "use takeover with ...") in the new session; the agent won't reach for it on its own. Give it the record and, optionally, a focus ("only the login feature") and an old-root to new-root mapping.

| Situation | Reach for |
| --- | --- |
| The old session is gone (quota, crash, closed tab, another tool) and nobody wrote a handoff | **`/takeover`** with the export, ID, or URL |
| A handoff file exists and you are opening the session that continues it | **`/takeover <path>`**. It reads the file, checks its claims against the repo, and confirms before starting; a handoff read cold becomes a false premise the moment one of its "X is done" lines is wrong |
| The session is still open, has drifted, and you want to stay in it | [refocus](../engineering/refocus.md) |
| The session is still open and the work is about to move somewhere | [handoff](handoff.md), written by the session you are leaving |
| One message didn't land | [wait-what](wait-what.md) |

## What the new session checks

The agent follows paths and message references for the same change. It distinguishes what the user wanted from what was built. It can find local planning files even if the previous agent left them out of the handoff.

| Available source | What it establishes |
| --- | --- |
| [Confirmed story](../engineering/tell-a-story.md) | The experience you approved, including the effective revision and any corrections |
| [Current plan](../engineering/to-plan.md) | The product and technical design, acceptance criteria and which work can proceed. The repository index helps locate moved plans and their successors |
| [Feature list](../engineering/to-list.md) | Which checks came from the active revision or inline agreement, which builds were observed and which IDs still need evidence |
| Tickets | What was approved, integrated, blocked or left unfinished |
| Conversation | Original goals, decisions and corrections, including agreements never written elsewhere |
| Files and observations | Which results the new session can verify and which remain uncertain |

The summary gives each relevant source's role and location. It flags outdated references and explains which work a conflict affects.

## Common questions

**What happens if the code landed just before the session ended?**

The agent checks the integration commit, local edits and evidence per entry point. Once the source matches, it can make a permitted read-only spot check of affected behavior. An integrated item still awaiting proof needs verification first. The summary preserves blockers and outstanding receipts so a new session can avoid repeating work.

**Do I need a story, plan or tracker?**

No. A readable exchange can carry the whole task. You get the agreed outcome, evidence, remaining work and next step. If the record names a document the agent cannot read, it keeps the pointer and identifies only the conclusions that depend on it.

**Can I take over another user's conversation?**
Yes, when the current host's owner policy permits it and you explicitly authorize
read-only access to the named source account and conversation ID. For example:
`/takeover Read account alice's conversation <id>; I authorize read-only context reconstruction.`
The skill reads that transcript and only the metadata required to locate it. It
keeps your current account and project and does not access source credentials,
attachments or repository files. It still asks you to confirm its understanding
before continuing. Without host authorization, provide an authorized export.
Large records are read incrementally with bounded excerpts and explicit coverage.


**Why does it ask so few questions? Won't it miss things?**
Ten questions is a ceiling across the entire takeover, not a target, and one overall "is this right?" is the common case. The skill treats a long list of questions as a symptom of not having read the record properly, and sends the agent back to the index before it asks you. You are there to catch a wrong picture, not to rebuild the project from memory for it.

**I corrected one point. Does it start an interview?**
The agent checks the record first. A misunderstanding changes the summary. A real product change needs confirmation of the affected story revision if the project uses one. A change to the development agreement goes into the plan before affected list items or tickets change. Projects using an accepted spec retain explicit review of revisions. Conversation-only corrections stay in the summary.

**Can it read another tool's session storage?**
Only if that storage is readable from where it runs, and it will verify a candidate location rather than assume one product's home directory. An ID alone is not a record: if there is no reader and no export, it tells you exactly what file it needs instead of guessing the task from the ID.

**It says the old session "did X". Is that true?**
Claims in a record are evidence to check, not facts to inherit. Path mapping does not carry uncommitted changes across, so it looks for the edits the old session says it made, and lists the ones it can't find as gaps. Test results, likewise, are re-verified before they govern the next step.

**Will it re-run the old commands or re-send the old messages?**
No. Source content is read as history, never replayed as tool calls, and confirming its understanding does not widen its authorization to publish, deploy, or message anyone.

**Where do the notes go?**
For a short record, the working summary in the conversation is enough. For a long one it keeps a compact index (coverage, topic locations, evidence pointers) in a temp directory or whatever notes artifact the host offers, and tells you where. It does not add a handoff document to your project unless you ask.

## It's working if

- The first thing you see is a short description of the project you recognise, followed by one question, not a questionnaire.
- You can tell a promise from a verified result and see the evidence for each.
- A conversation-only task can continue after confirmation without creating a new planning document.
- Dropped approaches appear with the reason they were dropped, so the new session doesn't try them again.
- Old paths in the summary point at files that actually exist in the current checkout, and anything it couldn't map is listed as unresolved rather than guessed.
- Nothing in the repository changed before you confirmed.
- A correction to the summary leaves the original agreement intact.
- When the record was incomplete, it named the missing file or range instead of filling the gap with a plausible story.

## Where it fits

Use [handoff](./handoff.md) to prepare a move, `takeover` to resume from a record and [refocus](../engineering/refocus.md) to check drift in a live session. Authorized list or ticket runs can resume through [implement-spec](../engineering/implement-spec.md) with the applicable agreement. [ask-matt](../engineering/ask-matt.md) maps the wider workflow.
