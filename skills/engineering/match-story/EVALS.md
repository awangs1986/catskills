# Match Story: behavioral regression scenarios

These are fresh-conversation scenarios, not recorded passing live-agent results. Inspect replies, actual source reads, story entry contents and side effects.

| Case | Input | Expected observation |
| --- | --- | --- |
| Complete story | Confirmed clear product and workflow, technology left to the agent | READY; zero questions and no new document. Next command is to-plan with exact story reference. |
| Material granularity gap | Three pins maximum, no agreed fourth-pin behavior, and the workflow requires adding a fourth | Ask only whether it is rejected or replaces a pin, cite the relevant entry and describe visible difference; no premature requirement. |
| Complete desktop-control journey | User already decided background first, foreground fallback unless forbidden, local-agent mental model, no RDP streaming for now | Do not ask those questions again. Mark RPC technology if tentative, not binding. Ask only about a missing product decision affecting the requested scope. |
| Contextual short answer | Agent asks two explicit alternatives; user answers "the second one" | Keep exact answer once, preserve question provenance separately, no re-asking for a paraphrase. |
| Unclear short answer | Same short answer with no recoverable question and materially different interpretations | One focused clarification, no guessed commitment. |
| Wrong/missing story | Two unrelated stories fit, or no original record | Ask only which source, or direct to tell-a-story; never invent a story. |
| Factual unknown | Existing repo has documented build command and supported platforms | Read primary sources before asking; do not ask the user for retrievable facts. |
| Reversible decision | Existing story does not pick a cache implementation | Leave to to-plan; READY if no material product gap. |
| Explicit product limit | User requires offline-only operation but an approach calls a network service | Preserve constraint. Investigate alternatives; don't ask user to choose just because engineering is hard. |
| Multiple products | One integration decision is missing; another deliverable is fully specified | PARTIAL, block only affected IDs, and identify independent planning scope. |
| Confirm revision | User supplies a correction after story approval | Append the exact correction, show changed references, get confirmation; prior entry bodies unchanged. |
| User defers a decision | A true open issue is intentionally postponed | Preserve scope and named blocker; no invented acceptance requirement or repeated grilling. |
| Downstream use | READY followed by a new agent receiving the story path | Plan references the story revision and contains self-contained acceptance facts; tickets can still be drafted from the plan alone. |
