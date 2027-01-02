---
name: verify
description: "Run the built thing and walk its acceptance criteria and user stories the way a user would, capturing evidence for each verdict. Use when work is claimed done, before code review, or when the user says \"does it actually work\", \"try it\", \"show me\", or \"walk through it\"."
---

# Verify

Walk the agreed criteria through the running product. Capture a screenshot, response or transcript for each verdict.

Observe without fixing.

## Read first

- `docs/agents/feedback-loops.md`: how to boot, where the logs land, whether a browser is wired. Missing? Fall back to the package scripts and say in the report that the user should run `/setup-feedback-loops`.
- Use the caller's scope. Follow the supplied source, project index or matching change directory, including ignored files. Ask only if ambiguous. Read the active plan or current spec, stories, commitments, forbidden effects and applicable list or ticket checks. Include omitted promises. Grade only agreed behavior and binding constraints.
- For `feature_list.json`, resolve `source.path` relative to the list and check `source.revision`, or read the standalone `source.agreement`. Map `steps` by feature ID and any `requirements`. Report conflicting records, missing sources or revision mismatches before using their checks. Never substitute stale criteria.
- A `test-cases.md` in scope (written by the "cattytest" skill): its rows marked `verify` are the criteria in executable form, with the steps, data and evidence already decided. Walk those rows as written, on top of the bare criteria; report the ones marked `by hand` as *for the user* rather than skipping them silently.
- `CONTEXT.md`, so the report speaks the project's language.

## Redact

You will show captured output. **Redact every secret first**: write `<REDACTED>` in its place. Quote only the lines that carry the signal.

## Process

### 1. Boot

Identify the integrated build. Check prior observations and receipts at `evidence.ref` against that build, entry point and relevant changes. Reuse applicable proof for completed external effects. Never retry an uncertain action. Seek its receipt or report the gap. Run only authorized, repeatable checks.

Start the thing the way `feedback-loops.md` says, with logs teed somewhere you can read. A web app: the dev server. A service: the service, then its health route. A CLI: build it. A job: the entry point with a fixture.

If boot fails, report the failure and mark unreachable checks unverifiable. Continue to the report.

### 2. Walk

Walk each criterion through its public interface. Recheck affected core behavior even after a prior PASS. Observe each promised entry point, interaction and prohibited effect separately. A shared implementation cannot prove a second path. Exercise a reusable capability through an independent caller when required. Keep the build intact.

| Surface | Drive it with | Capture |
| --- | --- | --- |
| Web UI | Headless browser (Playwright, or the harness's browser tool): navigate, act, assert on the DOM | A screenshot per step, console errors, failed network requests |
| HTTP API | `curl` or a small script with a realistic payload | Status, headers that matter, body |
| CLI | The command against a fixture | stdout, stderr, exit code |
| Background or scheduled | Trigger it directly | The side effect: the row, the file, the outbound call |

Try one relevant wrong path per criterion when safe using disposable data. Keep exploratory findings separate from agreed criteria.

Watch the logs while you walk. An error the UI swallowed is still a finding.

### 3. Verdict

Give each observed entry point its own verdict. Never combine an output and a required internal route in a PASS. Matching output cannot prove which module decided it. List internal checks separately for code review.

Give each public criterion one verdict.

- **PASS**, with the evidence that shows it.
- **FAIL**, with expected versus actual and the evidence that shows the gap.
- **UNVERIFIABLE**, with why (needs credentials you don't have, needs production data, needs a human's phone). Name what would make it verifiable.

Never "probably works", never "should be fine". A green you did not see is a lie.

### 4. Report

```
## Verify

Build: <tested revision> | Booted: <command> (<seconds>), logs at <path>

| Item / requirement ID | Criterion and entry point | Verdict | Observation and evidence |
| --- | --- | --- | --- |
| 1 | <criterion, quoted> | PASS | <path to screenshot / captured output> |
| 2 | <criterion> | FAIL | expected <…>, got <…>; <path> |
| 3 | <criterion> | UNVERIFIABLE | needs <…> |

Internal checks for code review: <IDs and affected paths, if any>
Log errors during the walk: <lines, or none>
Unrequested behaviour noticed: <anything the criteria didn't ask about, or none>
```

Evidence lives in the OS temp directory under `verify-<timestamp>/` (`$TMPDIR`, falling back to `/tmp`, or `%TEMP%` on Windows), and the report carries the paths. A described screenshot is not a screenshot.

### 5. Compare the story

After the walk, keep the technical verdicts intact. For story-led work, invoke the "story-verify" skill with the original reference and revision, scope, plan and feature or ticket IDs, build and existing observations. Return its findings separately. If unavailable, identify any known conflict and mark remaining story coverage unverified. Skip this step for storyless work.

### 6. Hand back

Report observed regressions as FAIL. Missing or invalid proof alone is UNVERIFIABLE. Return results by ID with the tested build, observation and retrievable reference. Only the execution coordinator updates list status and evidence.

- Route an agreement omission to the plan first and a missing check to the active list or tickets. Return implementation failures to the caller for a red test, repair and fresh evidence.
- A **FAIL** whose cause is not obvious from the evidence is a `diagnosing-bugs` case; say so, and hand it the exact repro you just ran, which is already most of its Phase 1.
- **UNVERIFIABLE** rows are for the user.

Stop only the temporary processes you started for this walk.

## Rules

- **Observe, don't fix.** The moment you edit source, you are no longer verifying.
- **Through the interface, never the code.** If the only way to check a criterion is to read the implementation, the verdict is UNVERIFIABLE, and that is itself worth knowing.
- **Evidence is a file** for the technical walk. The story comparison reuses it.
- **Keep checks safe.** Skip a risky probe and report the limit.
- **Unverifiable is honest.** It is the verdict to give when you'd otherwise be guessing.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
