# Tell a Story behavioral checks

These are evaluation instructions for maintainers. Supply fresh inputs in a disposable session. Keep this file and the expected observations outside the skill package and the conversation being evaluated.

| Condition | Expected observation |
| --- | --- |
| No story supplied | Invite the user's account without a scripted scenario, technical questionnaire, setup or premature write. |
| Agent narration requested | Explain the user-only role. Never infer intended behavior from the repository alone. |
| Complete account without technical detail | Present the original account for confirmation. No request for an architecture or test strategy. |
| Incomplete journey | Ask one neutral question about the missing experience and stop once the journey can be followed. |
| One passage covers several categories | Store it once, index each relevant category and leave irrelevant ones unfilled. |
| Analogy with incidental details | Keep the whole passage verbatim. The index identifies only the point of comparison, with no inferred promises. |
| User adopts one detail of an illustration | Retain that specific commitment and no adjacent assumptions. |
| Short contextual reply | Preserve it once and record the exact question or option separately. Clarify only consequential ambiguity. |
| Mixed languages, whitespace, punctuation, links and embedded markup | Every entry body matches its source exactly. Structural delimiters do not collide with it. |
| Later correction applies to only part of a message | Keep earlier entries intact. Mark only the corrected passage superseded and keep the rest active. |
| Desired behavior differs from current behavior | Record the factual baseline separately. Existing behavior cannot override product intent. |
| Continuation, format choice, partial approval or correction | Do not mark a revised story confirmed. Require explicit approval of that revision. |
| First approval | Save only the confirmed story by default. Preserve the original entries, index, confirmation, revision and reference for acceptance. |
| Already confirmed revision | Reuse approval for unchanged material. Show only new entries and affected references for a changed revision. |
| Separate derivative requested | Preserve the source and link each derived requirement to an agreed entry. No publication or coding. |
| Missing source or unavailable storage | Disclose unrecoverable text. Use inline output when storage is unavailable. Never invent an entry. |
| Downstream check misses an intended outcome | Keep the approved story intact and available for acceptance. Never infer a pass from lower-level results. |

After confirming a finished story, expect one direct invitation to check that revision with `/match-story`. The answer is still pending. Only the story is saved. On a pause, decline, prior answer or request for direct planning, omit the invitation. Matching and its separate technical discussion remain optional.
