# Publish notices from the schedule

This fictional [to-plan](../engineering/to-plan.md) example shows why an active revision can have partial readiness. The source excerpts and code descriptions below are supplied for illustration. No checks have run.

Plan revision `r2` replaces `r1` on base `49b81db`. The purpose is to publish a notice from the schedule without changing who controls publication.

**Lifecycle** `active` · **Readiness** `partial` · **Ticket scope** scheduled publication only, subject to the usual approval.

| Outcome | State | Why |
| --- | --- | --- |
| REQ-01 | Satisfied | The manual action was accepted in ticket 18. Recheck it as a regression. |
| REQ-02 | Ready | Staff can schedule an individual notice independently of retries. |
| REQ-03 | Blocked | GAP-01 affects automatic retries only. |
| REQ-05 | Deferred | The user moved the calendar view to a later release. |

## Sources and decisions

| Source | Decisive words |
| --- | --- |
| SRC-01, confirmed request | "Keep manual publishing. Staff should also be able to publish one notice at a scheduled time." |
| SRC-02, follow-up | "This release must retry a failed scheduled delivery. I'll decide the retry limit later. Leave retries out of this batch of tickets." |
| SRC-03, correction | "Move the calendar view to the next release." |
| SRC-04, accepted ADR 6 | "Only the publication service may authorize a notice going live. A rejected notice must stay unpublished." |

In r1, REQ-05 belonged to this release. SRC-03 moves it out of scope, so its old acceptance check no longer applies. The retry limit remains undecided. No new permission to publish tickets was granted. No user-confirmed test boundary is recorded. All verification methods below are proposed.

## Shared decision

**REQ-04, binding decision, SRC-04.** ADR 6 reserves authorization to the publication service across manual, scheduled and retry paths. This keeps the embargo rule in one place.

**REQ-06, forbidden effect, SRC-04.** A rejected notice must stay unpublished across all three paths.

**Guard check.** For each path, trace the actual write to the service decision. Make the service reject an otherwise eligible notice. Check the public feed stays unchanged. Repeat with an allowed notice to show that the observation can detect publication. A caller that invokes the service and ignores rejection fails this check.

<a id="publication-paths"></a>

### Publication paths

At `49b81db`, solid arrows show observed requests and writes. Dashed arrows show proposed requests. The retry entry is blocked. The existing project architecture index links to ADR 6. Keep the accepted diagram there when the authorized update ships.

```mermaid
flowchart LR
    M["Manual action"] -->|request| P["Publication service decides"]
    S["Schedule worker"] -.->|request| P
    R["Retry worker, blocked"] -.->|request| P
    P -->|authorized write| F["Public feed"]
```

## Manual publishing

**REQ-01, commitment, SRC-01.** An editor can publish an eligible notice from the existing action. Ticket 18 records the accepted feed observation. The action in `editor.ts` calls `publication.ts`. Preserve that path.

**Manual check.** Publish from the editor. Confirm the notice appears in the public feed and repeat the Guard check from the editor.

## Scheduled publishing

**REQ-02, commitment, SRC-01.** Staff select one notice and a time. The notice stays unpublished before that time and appears when due if authorized.

The existing job queue accepts a due time and notice ID. Extend its worker in `jobs.ts` to request publication through the same service. Keep scheduling separate from authorization. The queue adapter is adjustable. Copying the embargo rule would require two fixes whenever it changes.

**Due check.** Advance a controlled clock across the chosen time. Observe the feed before and after. Repeat the Guard check through the worker. Recheck the manual action.

**Rollout risk.** Support for the new job type in existing workers is unknown. A mismatch could leave scheduled notices unpublished. Before enabling scheduling, confirm new workers consume existing jobs and old workers cannot claim new jobs they cannot handle. Deploy readers before producers and watch for unhandled due jobs. If they accumulate, stop creating new jobs, retain pending records and restore a compatible worker before resuming. These are engineering precautions.

## Retries and deferrals

**REQ-03, commitment, SRC-02.** A failed scheduled delivery must retry. GAP-01 leaves the retry limit open. Simulate a transient failure, restore delivery and observe the next attempt through the feed. Repeat the Guard check on retry. The final failure check depends on the chosen limit. Keep this work blocked until that decision is available.

**REQ-05, deferred, SRC-03.** Revisit the calendar in the next release. No check or ticket is due now.

## Ticket guidance

**Schedule slice.** Deliver REQ-02 through the existing queue under REQ-04 and REQ-06. Use the Due, Guard and Manual checks. It needs no retry decision or new prerequisite ticket. Keep ticket 18 accepted.

## Coverage

| Source | ID | Design | Check | Ticket guidance or disposition |
| --- | --- | --- | --- | --- |
| SRC-01 | REQ-01 | [Manual publishing](#manual-publishing) | Manual | Satisfied in 18, recheck only |
| SRC-01 | REQ-02 | [Scheduled publishing](#scheduled-publishing) | Due | [Schedule slice](#ticket-guidance) |
| SRC-02 | REQ-03 | [Retries](#retries-and-deferrals) | Recovery, Guard and pending limit check | Blocked by GAP-01 |
| SRC-04 | REQ-04 | [Publication paths](#publication-paths) | [Guard](#shared-decision), trace decision on each path | Apply to schedule, recheck manual, retain for retries |
| SRC-03 | REQ-05 | [Deferrals](#retries-and-deferrals) | Outside delivery | Deferred by SRC-03 |
| SRC-04 | REQ-06 | [Publication paths](#publication-paths) | [Guard](#shared-decision), observe feed on each path | Apply to schedule, recheck manual, retain for retries |

**Coverage audit** · 1 ready · 1 blocked · 1 satisfied · 1 deferred · 0 retired · 2 shared obligations linked to each path · 0 unmapped obligations · 0 unsupported acceptance clauses. GAP-01 blocks REQ-03 only.
