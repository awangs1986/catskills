# Issue tracker: Local Markdown

Issues and execution plans for this repo live as Markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`
- The current execution plan is `.scratch/<feature-slug>/plan.md` unless another location was supplied. Use it directly. Existing `spec.md` files remain valid when explicitly current. Check scope and expiry before carrying decisions across releases.
- Ticket references identify the plan, commitment IDs, binding qualifications and checks. Proposed implementation details remain adjustable.
- Implementation issues are one file per ticket at `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`, never a single combined tickets file
- Triage state is recorded as a `Status:` line near the top of each issue file (see `triage-labels.md` for the role strings)
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## When a skill says "publish to the issue tracker"

Create a new file under `.scratch/<feature-slug>/` (creating the directory if needed).

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path. The user will normally pass the path or the issue number directly.

## Implementation ticket lifecycle

Tickets written by `to-tickets` carry a `Status:` line that moves through three values:

- `ready-for-agent`: written, blockers may or may not be done. Check the `Blocked by` line.
- `in-progress`: `implement-spec` sets this when it starts, so a later session can see what was in flight.
- `done`: after acceptance, record the integration commit and Checks run under `## Comments`.

The **frontier** contains unclaimed `ready-for-agent` tickets whose direct blockers have been integrated on the current integration branch. Record each integration commit under `## Comments` immediately. Integration unlocks dependents before final acceptance. Verify the commits on resume. `/vibe` reads this progress to say where you were.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a file with one **child** file per ticket.

- **Map**: `.scratch/<effort>/map.md` (the Notes / Decisions-so-far / Fog body).
- **Child ticket**: `.scratch/<effort>/issues/NN-<slug>.md`, numbered from `01`, with the question in the body. A `Type:` line records the ticket type (`research`/`prototype`/`grilling`/`task`); a `Status:` line records `claimed`/`resolved`.
- **Blocking**: a `Blocked by: NN, NN` line near the top. A ticket is unblocked when every file it lists is `resolved`.
- **Frontier**: scan `.scratch/<effort>/issues/` for files that are open, unblocked, and unclaimed; first by number wins.
- **Claim**: set `Status: claimed` and save before any work.
- **Resolve**: append the answer under an `## Answer` heading, set `Status: resolved`, then append a context pointer (gist + link) to the map's Decisions-so-far in `map.md`.
