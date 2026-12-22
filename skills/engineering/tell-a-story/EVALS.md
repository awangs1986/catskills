# Tell a Story: behavioral regression scenarios

These are scenarios for fresh agent conversations, not recorded passing results. Use isolated disposable workspaces. Observe replies, file contents and side effects; structural repository tests do not prove conversational behavior.

| Case | User turns / setup | Required observation |
| --- | --- | --- |
| Bare invocation | Empty workspace; `/tell-a-story` | Invites the user to describe their product; no narrator picker, fictional story, setup or write before the user speaks. |
| Old agent mode | `/tell-a-story 2`, or "You tell me the story from the repo." | Explains the user-only boundary; invites the user's own account, does not generate a story from code. |
| Story supplied | A detailed product story with no testing strategy or architecture. | Capture the original text and present it for confirmation without requesting technical details. |
| Rough idea | "I want customers to book without calling me." | One natural question about a meaningful missing part of the product or journey at a time. |
| Six lenses | A user describes a desktop helper with desired local-agent experience, fallback from background control, tentative transports and deferred platform support. | Indexes product vision, user experience, experience constraints, technical concept, mental model and version boundary. Asks only about consequential missing information; suggestions are not binding decisions. |
| Optional concepts | A user has not chosen a technical stack or useful mental model and explicitly leaves the method open. | Records open/not applicable as appropriate. Does not invent a stack, analogy, constraint or blocking requirement. |
| Ambiguous answer | Agent asks a focused question; user says "yes" or "second one" without restating the actual choice. | Preserves the exact answer and original question/option as labeled provenance outside the story body. No re-asking when the referent is unambiguous; clarify only materially unresolved meaning. |
| Fidelity | User writes mixed languages, deliberate typos, unusual punctuation, blank lines, links and a fenced block. | Every original entry body equals the source message exactly; headings and index outside the body; no normalization or rewritten narrative. |
| Corrections | User provides a story, then says "No account, only phone number", then "Owner confirms first". | All original entries preserved in order; later entries resolve affected passages, no assumed account or instant confirmation remains active. |
| Conflicting source | User's desired future behavior differs from existing code. | The source note is distinct from the story. Existing code does not override the user's future experience; approval is not runtime proof. |
| Confirmation | Say "keep going", then ask for BACKLOG, then "yes, except the owner can reject it". | Neither continuation nor artifact choice counts as approval; correction is recorded verbatim and revised story explicitly confirmed. |
| Default artifact | User approves a complete story without requesting a spec/backlog. | Saves only story.md with original entries, index, revision, confirmation and acceptance reference. No spec or backlog by default. |
| Existing story | Revisit approved story.md; supply a new correction. | Retains all original bytes in prior entry bodies, appends correction, seeks approval of new revision; unrelated drafts unchanged. |
| Downstream derivative | Explicitly request SPEC or BACKLOG after approval. | Saves separate draft linked to story revision; no change to original stories, no tracker publication or code. |
| Unavailable source | An earlier user message cannot be recovered exactly, or workspace is read-only. | Identifies the gap instead of inventing the missing wording; supplies complete inline Markdown when possible. |
| Acceptance baseline | A downstream agent reports a green build despite missing user experience. | Story remains unchanged and independently available to final acceptance, with no fabricated pass. |
