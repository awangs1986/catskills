# Upstream synchronization

- Source: https://github.com/mattpocock/skills
- Original shared baseline: `c55ee46073ed923f86ce59a5eb3b6d895095d1b7` (v1.2.3).
- Current upstream release: v1.3.1.
- Synchronized through: `4588b32ecab9ecc9fc8cc6b6c5e7d675b6004b0d`, inspected 2026-10-06.

The promoted collection contains 27 inherited skills and 12 fork additions, 39 total. Upstream graduates `implement-spec`, `pr`, and `retro` are included. `resolving-merge-conflicts` is archived in `skills/deprecated/` and excluded from installation and the plugin. The new upstream experimental `chief-of-staff` is outside this update's promoted and previously inherited scope.

Inherited instructions and human docs incorporate the upstream changes. Local conversation style, host-neutral skill invocation, language policy, plugin naming, and the fork's single-ticket verification, test-audit, security-review, and Checks run integration remain in force. The fork-only skill implementations are preserved; `vibe` and `askcat` receive discovery and routing updates so they describe the current set.

New projects use `GLOSSARY.md` / `GLOSSARY-MAP.md`. The setup/domain adapter retains configured legacy `CONTEXT.md` sources and explains how older skill references resolve to the current glossary. A project migration is separate from updating this skill collection.

For the next update, compare upstream changes from the synchronized commit above, rather than overwriting the entire fork. Check all graduated/retired routes, docs, invocation metadata, catalogs, plugin entries, and generated posters. Preserve the fork-only implementations and validate their content against the starting snapshot.

## Installation and validation

The canonical installation commands and repository metadata now point to `awangs1986/catskills`. Local Claude Code, Codex, and Pi installations link to this checkout, including `askcat`, `vibe`, and the newly promoted commands. Previous installation entries were backed up before relinking.

- `npm run check-skills`: 39 promoted skills, all invariants hold.
- `npm test`: 39 tests pass, including the Askcat picker routes for `implement-spec`, `pr`, and `retro`.
- `npm run check-plugin-version` and `git diff --check`: pass.
- English and Chinese catalog order and invocation groups agree; all 39 promoted skills resolve to the current checkout in all three local harnesses.
- Both regenerated workflow posters were visually inspected. These checks do not claim a live agent conversation evaluation.
- Claude Code 2.1.291: the marketplace manifest passes strict validation. Plugin validation passes with one warning about root `CLAUDE.md` not loading as installed project context; `claude plugin validate . --strict` fails because it treats that warning as an error. The same warning occurs on the unchanged starting snapshot. Keep `CLAUDE.md` for work in this repository; portable skill-local instructions carry the shipped context.

## Earlier fork follow-up on implementation

This revision introduced `/implement-spec` for planned builds, including a graph with one ticket. At that point the default route started at `/to-spec`. The old implementation command remained available for explicit existing calls, outside Vibe's curated kit.

The spec orchestrator now runs the fork's integrated quality loop: final typecheck and full suite, `verify` across the spec and every ticket, `test-audit`, and `code-review` with conditional security review. Repair loops, the Claims list, acceptance evidence, and the Checks run ledger precede tracker close-out. Preserve these additions and existing explicit approval requirements during the next upstream sync.

Both READMEs, routers, related docs, and generated workflow posters recommend this route. Validation: 47 tests pass, all 39 promoted skills satisfy the catalog and routing checks, conversation blocks and plugin versions agree, and both posters were visually inspected. This does not claim a live agent conversation evaluation.

## Current fork workflow

Keep the discussion and code available through `/to-plan`. The resulting file alone must support `/to-tickets` in a fresh session. Preserve the pre-design scope check, one section per deliverable and observable evidence for every affected path. Keep earlier plans with global tables usable. Keep technical review with the agent. Preserve explicit project approvals and the user's approval to publish the breakdown. For ticketed work, carry forward confirmed and agent-selected public test boundaries without asking again. Use the same plan and approved tickets with `/implement-spec`. A separate specification remains optional.

The fork adds 13 skills to the 27 inherited ones. The curated kit still has 28 skills. It includes `to-plan`, with `to-spec` available on the full map. Preserve this distinction when refreshing upstream prompts and docs.
