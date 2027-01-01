# Review questions

Use these as prompts for investigation. Skip irrelevant categories. A pattern needs an observed consequence or a concrete maintenance cost to earn a finding.

| Area | What to trace |
| --- | --- |
| Business rules | Compare ordinary and boundary inputs with current promises. Check units, rounding, empty values and limits. |
| Shared contracts | Compare producer and consumer on optional fields, defaults, ordering, error meanings and version compatibility. |
| Safeguards | Which obligation or risk justifies each layer? What decision changes for its consumer? Check distinct failures, dependencies and recovery before calling it redundant. Show harm or cost and what must survive simplification. |
| State and concurrency | Follow a retry, duplicate delivery, cancellation, out-of-order result or restart. Check the final state and number of effects. |
| Error handling | Trace a failed operation back to the caller. Check for false success, partial completion and lost recovery information. |
| Types and runtime data | Compare actual values with casts, assumptions about missing data and conversion across interfaces. |
| Generated code | Verify that referenced APIs and signatures exist in the installed version. Look for fixture-specific branches, placeholder results and duplicate helpers that have drifted. |
| Tests | Change one meaningful input. Would the assertion notice the wrong outcome? Look for expected values computed by the production helper or mocks hiding a broken handoff. |
| Architecture | Trace one actual rule change through the files that must agree. Respect documented reasons for separate implementations. |
| Performance and resources | Measure repeated work or retained resources under comparable inputs. Separate observed counts from unmeasured latency claims. |
| User interface | Check loading, empty, failed and stale states against the underlying result. Observe what the user can actually complete. |
| Dependencies and modernization | Compare a proposed replacement against supported versions and compatibility obligations. Require a specific benefit for changing working code. |
| Configuration and deployment | Compare documented defaults with how each supported entry point loads them. Check startup and recovery with disposable data. |

## Example of the evidence threshold

Suppose the public contract promises one export per request ID. A client times out after the job is saved and retries. Observe persisted jobs for the same ID and for two distinct IDs. Two responses alone cannot tell whether two jobs were created.

- Two saved jobs for the same ID on a verified replay support a bug. Preserve the two-job result for distinct IDs.
- A missing check in one handler is a hypothesis until you inspect the queue and storage guarantees. A uniqueness rule may already protect the outcome.
- If the contract never specifies retry behavior, record that decision as open. Do not invent a deduplication requirement.
