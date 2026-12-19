# Notes 2.0 offline editing and reusable outbox

Scope: Notes 2.0 in a fictional project. Base: `main` at `c1feaae` (supplied excerpts).

Status: active for this change. Expires on delivery or supersession.

Outcome: Applications can queue work for delivery. Notes uses the same outbox to recover an offline edit and deliver it to a second client.

Confirmed test boundaries: The user approved the public outbox API and the app.

## Shared

- I2, forbidden effect. Never lose an accepted edit. The user's continuing guarantee, "The original no-loss guarantee still holds", applies to local recovery (N1) and synchronization (I1).
- `src/store.ts` provides `openStore().put(key, value)` and `get(key)` for JSON. `test/store.test.ts` exercises reopening. The excerpt shows no transaction API.
- Run `npm test` (`node --test`) at the repo root. Capture the observations below. No checks have run.
- Storage and scheduling are adjustable. Changing behavior, scope or compatibility needs agreement.

## Reusable outbox

Outcome: A caller can submit a keyed job that waits for a successful send. No Notes client is required.

Current code: The store persists values across restarts. No public job queue appears in the supplied source.

**Commitments**

- Q7.1, "a general outbox for any caller", 2.0. With Notes absent, submit a print job. Observe it pending via the public API. A notes-only payload requirement fails.
- Q7.2, "duplicate submission with that key creates one pending job", 2.0. Submit the same print job twice before sending. Exactly one must be pending. Zero or two fails.
- Q7.3, "Jobs must survive process restart", 2.0. Restart before sending. Inspect the same pending key and payload. An empty queue fails.
- Q7.4, "A failed send must remain queued", 2.0. Make the print sender fail. Observe that the same job remains available for retry. Removal or a false success fails.

**Proposed implementation.** Persist keyed jobs, reopen and inspect them, then attempt delivery through a caller-supplied sender.

**Dependencies.** Independent of the editor.

**Verification and fallback.** Use a print caller and a controllable sender at the public API. Probe one completed store write across restart. If recovery fails, try transactional storage and repeat the same checks.

Open: Q7.2 leaves conflicting payloads and reuse after delivery undecided. Neither blocks identical pending submissions. A pending count says nothing about delivery count.

## Offline editor

Outcome: A writer can recover the exact local text while disconnected.

Current code: In `src/notes.ts`, `saveNote(id, text)` rejects offline and otherwise calls `remote.put(id, text)`. `loadNote(id)` always reads remotely. The offline rejection in `test/notes.test.ts` reflects shipped 1.0 behavior. Replace it for N1 and retain the online round trip for N2.

**Commitments**

- N1, "reopen it still offline and get the exact text back", 2.0. Save `'  new  '` offline. Close and reopen offline. Compare the loaded text including both spaces on each side. Old or trimmed text fails.
- N2, "Keep our old public saveNote API", 2.0. Run the existing two-argument caller online and offline. A new required argument fails.

**Forbidden effects**

- I2 on N1. Stop the app immediately after an accepted offline save. Reopen it offline and compare the exact text. A missing edit fails even if it was visible before restart.

**Proposed implementation.** Write local text before acknowledging a save. Read pending text locally before attempting the remote.

**Dependencies.** N1 and N2 can start independently of delivery.

**Verification and fallback.** Exercise N1, N2 and I2 through the app with the network disabled for offline cases. Use a fresh process over the same store to rule out an in-memory copy.

Deferred work: The user deferred simultaneous edits by two users for 2.0 only.

## Reconnect and sync

Outcome: After the writer reconnects, another client sees the saved edit.

Current code: `src/net.ts` exposes `online()` and `onConnected(fn)`. A remote write alone cannot recover an edit made while disconnected.

**Commitments**

- I1, "the second client must see it", 2.0. Reconnect client A after an offline edit. Load the note on B with a separate store. B must see the exact edit. A's cached copy alone proves nothing.

**Forbidden effects**

- I2 on I1. Fail the first send. Reopen A offline and verify the edit remains. Retry successfully and read the same text on B. Either a vanished local edit or stale remote text after successful delivery fails.

**Proposed implementation.** Use one durable record for both the pending text and its job to avoid a gap between writes. On reconnect send the ID and text through `remote.put`. Clear the job after success.

**Dependencies.** I1 needs the saved edit from N1 and the pending job from Q7.1. I2 also needs Q7.3 and Q7.4 to recover and retry.

**Verification and fallback.** Observe both clients through the app. Simulate disconnection and a failed send before a successful retry. If the reconnect callback misses an already-online restart, also check connectivity on startup. Preserve pending edits during recovery.
