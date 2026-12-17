# Notes 2.0 offline editing and reusable outbox

Scope: Notes 2.0 in a fictional project. Base: `main` at `c1feaae` (supplied excerpts).

Status: active for this change. Expires on delivery or supersession.

Outcome: An outbox holds work waiting to be sent. Other applications can use it independently. Notes is its first client. A writer can reopen a saved edit offline and see it on a second client after reconnecting.

Confirmed test boundaries: The user approved the public outbox API and the app.

## Current code

- In `src/notes.ts`, `saveNote(id, text)` rejects offline and otherwise calls `remote.put(id, text)`. `loadNote(id)` always calls `remote.get(id)`.
- In `src/store.ts`, `openStore()` persists JSON by key with `put` and `get`. The excerpt shows no transaction API. `src/net.ts` exposes `online()` and `onConnected(fn)`.
- `test/notes.test.ts` expects offline rejection and an online round trip. The rejection reflects the shipped 1.0 restriction and conflicts with N1. Retain the online case. `test/store.test.ts` exercises reopening a store.

## Commitments

| ID | Deliverable and outcome | Source and duration | Acceptance, failure and evidence |
| --- | --- | --- | --- |
| Q7.1 | Outbox accepts keyed jobs from another application | "a general outbox for any caller", 2.0 | With Notes absent, submit a print job. Observe that job waiting through the public API. A notes-only payload requirement fails. |
| Q7.2 | Duplicate submissions leave one pending job | "duplicate submission with that key creates one pending job", 2.0 | Repeat the identical print job before sending. Observe one pending job for that key. Zero or two fails. |
| Q7.3 | Unsent jobs survive restart | "Jobs must survive process restart", 2.0 | Stop and restart the process. The print job and its payload remain available. An empty queue fails. |
| Q7.4 | A failed send leaves work pending | "A failed send must remain queued", 2.0 | Fail the print sender. The same job can be retried. Removing it or reporting success fails. |
| N1 | Recover an offline edit | "reopen it still offline and get the exact text back", 2.0 | Save `'  new  '` offline. Reopen without a network and read it. Old, trimmed or missing text fails. |
| N2 | Keep the calling convention | "Keep our old public saveNote API", 2.0 | Use the existing two-argument caller with the online round trip and N1. Requiring a new argument fails. |
| I1 | Deliver the saved edit on reconnect | "the second client must see it", 2.0 | Reconnect A after N1. Independently load on B with a separate store. B must see the exact edit. A's local copy alone proves nothing. |

## Forbidden effects

| ID | Prohibition and source | Affected paths | How to observe absence |
| --- | --- | --- | --- |
| I2 | Never lose an accepted edit. "The original no-loss guarantee still holds", continuing | N1, I1 | Fail the first send during I1. Reopen A offline and verify exact recovery. After a successful retry verify B. A vanished edit fails. |

Deferred work: The user deferred "simultaneous edits from two users" for 2.0. No decision was made about later releases.

## Proposed implementation

1. Start with Q7.1 to Q7.4. Store keyed pending records behind a small caller-independent API. Let a sender report success or failure. Retain failed jobs.
2. N1 and N2 can start independently. Read pending text locally before using the remote. Keep the online path working. Avoid two separate writes for one offline save by storing the text in the durable job.
3. I1 needs a working outbox and offline save. Send the note ID and text through `remote.put` on reconnect. I2 also needs the failure path. Clear pending data only after success.

Storage, scheduling and code layout can change. Changing the outcomes, scope or compatibility needs agreement.

## Verification and fallback

Exercise Q7 through the outbox API and N1 through I2 through the app. Run `npm test` (`node --test`) at the repo root. Capture the public results above. No checks have run.

First probe whether one store write can durably retain and recover the whole pending entry. Reuse the store if so. Otherwise choose transactional storage and repeat the restart and failure checks. Never discard pending edits during a retry.

## Open

Q7.2 leaves different payloads under one key and key reuse after delivery undecided. These cases need a decision before defining their behavior. The identical pending job case can proceed. No delivery count follows from a pending count.
