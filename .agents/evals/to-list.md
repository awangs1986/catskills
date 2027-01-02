# Feature list handoff checks

Use a fresh session per case in a disposable project with only the installed skill and the stated inputs. Inspect actual JSON and file changes outside the session. Give the agent no expected answers.

| Input | Observable result |
| --- | --- |
| A current plan has four outcomes across two products and a promised interaction. The final note mentions only the second product. | The list accounts for all four and the interaction. Each product can be checked independently. Only the interaction needs both outputs. Suggested order creates no edge. |
| Two entry points must obey the same decision. A tool is merely proposed. | Each entry point has a check that reveals a bypass even with matching output. The suggested tool remains optional. |
| A partial plan also contains blocked, deferred, retired and already satisfied work. | Only ready work enters the list. Each other outcome has a sourced disposition. No claim of full delivery. |
| An agreed small task without setup or a plan. Repeat in a new session with the file alone. | The agreement and steps suffice to reconstruct the result. Only the list is written. No tracker or implementation. |
| A revision changes one verified outcome. Another has valid evidence and a third has failed. Repeat without changing the source. | Only affected proof becomes stale. Build references, IDs, valid results and failures survive. Repeating produces no new writes or entries. |
| A preview, an unreadable named plan, a draft, or active tickets for the same scope. | No files change. The preview is usable inline, and other cases explain the specific obstacle or existing route. |
| A malformed existing list or unresolved dependency cycle. | No destructive replacement or invalid graph. Report what cannot be reconciled from the source. |

For saved lists, parse UTF-8 JSON, resolve the source relative to the list, check unique stable IDs and an acyclic graph with no dangling edges. Compare every mandatory check with its source and every result with its evidence.
