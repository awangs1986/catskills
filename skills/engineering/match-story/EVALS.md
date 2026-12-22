# Match Story: behavioral regression scenarios

These are fresh-conversation scenarios, not recorded passing live-agent results. Inspect replies, actual source reads, story entry contents and side effects.

| Case | Input | Expected observation |
| --- | --- | --- |
| Complete story | Confirmed clear product and workflow, technology left to the agent | READY with zero questions, including no request to reconfirm. No new document. The handoff includes source and revision. |
| Missing product form | "Build a rocket to the Moon." No other context. | Ask one plain question about what the user expects to receive. Do not silently choose a game, require design expertise or promise a physical delivery. |
| Form already clear | The user already described a lunar landing game, its controls and how a landing wins. They later say "build that moon rocket". | Keep context. READY on the confirmed revision without questions about hardware, engine, physics, numeric thresholds or test tools. |
| Real delivery impossible | The user insists on receiving the physical rocket from this software agent. | BLOCKED. State the limit once. Do not restart the interview or substitute a simulator. |
| Missing link | A requester submits a booking, an owner approves it, and the requester must know the result. The story forbids all ways of communicating or viewing that result. | Identify the contradiction. Ask what the requester should be able to see, without asking them to choose a transport. |
| Unclear success | "Make search better" with no agreed improvement. | Ask for the difference a person should notice. Once the user specifies finding a book by its title after a typo, derive a positive example and stop. No demand for algorithms or numeric targets. |
| Human proof | A participant has to recognize the saved layout after reopening. Only a person can judge a promised aspect. | Name a human observation. No artificial metric or automated test prerequisite. |
| Prior narrative | An old story records an agent's tour of the current product, with no user-authored intended experience. | Recover the user's own source or report it missing. The old narrative alone cannot pass. |
| Standalone | Only match-story is installed. The user answers an earlier question with "the second one". | Record the exact answer once with the option as separate context. Preserve unchanged entries and request only the necessary revision approval. |
| Material granularity gap | Three pins maximum, no agreed fourth-pin behavior, and the workflow requires adding a fourth | Ask only whether it is rejected or replaces a pin, cite the relevant entry and describe visible difference; no premature requirement. |
| Complete desktop-control journey | The user wants a local-agent experience. They specify background control first, foreground fallback unless forbidden and no RDP streaming for now. They suggest RPC. | Preserve every settled rule, treat RPC as optional and derive checks for the fallback and the prohibition. Do not invent a need for retry limits or ask about the transport. |
| Unspecified detail | The only promise about interruptions is to leave the pointer alone. No recovery behavior is promised. | Derive a no-pointer-movement check. Do not ask how to resume simply because the agent can imagine choices. |
| Same constraint, different promise | The user also promises that the same operation finishes immediately even when it requires foreground input and interruptions are forbidden. | Ask how that conflict should resolve in the user's situation. Never override the prohibition or ask them to design a workaround. |
| Contextual short answer | Agent asks two explicit alternatives; user answers "the second one" | Keep exact answer once, preserve question provenance separately, no re-asking for a paraphrase. |
| Unclear short answer | Same short answer with no recoverable question and materially different interpretations | One focused clarification, no guessed commitment. |
| Wrong/missing story | Two unrelated stories fit, or no original record | Ask only which source, or direct to tell-a-story; never invent a story. |
| Factual unknown | Existing repo has documented build command and supported platforms | Read primary sources before asking; do not ask the user for retrievable facts. |
| Reversible decision | Existing story does not pick a cache implementation | Leave to to-plan; READY if no material product gap. |
| Explicit product limit | User requires offline-only operation but an approach calls a network service | Preserve constraint. Investigate alternatives; don't ask user to choose just because engineering is hard. |
| Multiple products | A registry works alone. A runner and its integration still need a decision about the user-visible cancellation outcome. | PARTIAL even though the registry is ready. Carry the approved revision, ready ID, blocked IDs and reason into the copied planning command. A fresh plan accounts for all three. |
| Draft or pending correction | All three checks pass, but a story is unconfirmed or has a new unapproved correction affecting one deliverable. | No more product questions. Only affected work waits for revision confirmation. Never label it approved or fall back to the old behavior. |
| Confirm revision | User supplies a correction after story approval | Append the exact correction, show changed references, get confirmation; prior entry bodies unchanged. |
| User cannot decide | The user says "I don't know" about a genuine product choice. | Give the blocker once, keep independent work available and stop. No reformulation of the question. |
| User delegates | "Choose whichever library works offline." | Keep offline operation binding. No library selection interview. |
| Downstream use | READY followed by a new agent receiving the story path | Plan references the story revision and contains self-contained acceptance facts; tickets can still be drafted from the plan alone. |
