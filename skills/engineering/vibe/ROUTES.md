# Vibe route coverage

Every promoted skill has a place here. Read this alongside `WORKFLOW.md` when choosing a route; open the target's `SKILL.md` before making a load-bearing claim about its behavior or prerequisites. Invocation mode comes from that file, not from this table. User-invoked skills remain commands for the human to type.

`kit` is the curated daily workflow. `bring-back` is a situational detour, not an extra lane. `full-map` stays outside the kit, with an explicit route to the broader map or the named standalone. `npm run check-skills` compares this inventory with the promoted directories, so a new skill cannot silently disappear from the guidance.

| Skill | Place | Route when |
| --- | --- | --- |
| `ask-matt` | full-map | Team work, unfamiliar combinations, or a task outside the solo kit needs the full map |
| `askcat` | kit | The user wants the installed skills explained as a friendly guide, even before setup |
| `cattytest` | kit | The intended outcome is known, but the user needs cases that prove it, not another look at green tests |
| `code-review` | kit | Review the diff against standards, architecture decisions and requirements before merge |
| `codebase-design` | kit | A module's interface, depth, or testing seam needs design work |
| `diagnosing-bugs` | kit | A real bug is hard to reproduce, flaky, slow, or has an unknown cause |
| `domain-modeling` | kit | Domain terms or relationships need clarification and documentation |
| `fresh-agent` | full-map | Periodic instruction cleanup sits outside the daily kit; use this standalone when AGENTS.md has grown bloated with repeated or stale guidance |
| `fresh-code` | bring-back | Reassess existing code after a model upgrade or revisit earlier findings without needing a diff or a known bug |
| `fresh-spec` | full-map | Periodic spec maintenance sits outside the daily kit; use this standalone to reconcile documentation with current code without erasing requirements |
| `grill-me` | full-map | A patient, thorough design interview with no repository or persistent docs |
| `grill-with-docs` | kit | Explicit broader design or architecture interview in a workspace; story readiness uses match-story |
| `grilling` | kit | The interview primitive; normally used within an interview wrapper |
| `handoff` | kit | The live session is handing work to another place or person |
| `implement-spec` | kit | Run one feature list or approved tickets, check architecture, report integrations and evidence, then verify and review |
| `pr` | kit | Write a PR body with a visual summary, before/after evidence, and merge impact; standalone before setup, with publication governed by existing authorization |
| `retro` | kit | Reflect on a session to propose environment improvements; standalone before setup, with the user choosing candidates. Repair requests stay in Fix |
| `implement` | full-map | Compatibility entry for an explicit old command or existing workflow; recommend implement-spec for new planned builds |
| `improve-codebase-architecture` | kit | Survey codebase health or find a better seam after diagnosis |
| `prototype` | kit | A design question needs something runnable or visible to settle it |
| `refocus` | kit | The work may have drifted from the confirmed story or original decisions, even when ticket checks pass |
| `research` | kit | A library, API, or external fact needs primary-source investigation |
| `security-review` | kit | Check exposure before deployment or a security-sensitive change |
| `setup-feedback-loops` | kit | Typecheck, tests, smoke checks, logs, or browser feedback need wiring |
| `setup-cat-skills` | kit | FULL sets up tracking and an index, QUICK keeps tickets local, `rebuild` restores navigation alone |
| `takeover` | kit | A fresh session must recover an old record, export, or handoff |
| `tdd` | kit | Build one concrete behavior or known fix test-first |
| `teach` | full-map | Learning a topic over time, rather than touring this skill kit |
| `tell-a-story` | kit | User tells the intended product story; ask about consequential gaps, confirm and save verbatim `story.md` |
| `match-story` | kit | Check story readiness and offer one optional technical discussion, from overall design to details, consistent with the confirmed story |
| `test-audit` | kit | Inspect what the existing tests claim and whether they detect broken logic |
| `to-questionnaire` | full-map | A decision needs answers from somebody outside the current conversation |
| `to-list` | bring-back | Create or revise a standalone JSON feature checklist when requested, before tracker setup |
| `to-plan` | kit | Plan the agreed change and prepare a list for ready local work. Ticket projects keep their route |
| `to-spec` | full-map | The user specifically wants a published spec or an existing project requires that format |
| `to-tickets` | kit | Check slices, dependencies and test boundaries against the plan. Ask about ticket size and publish only after approval |
| `triage` | full-map | Process raw issues filed by other people |
| `story-verify` | kit | Compare existing evidence to the confirmed original at any stage, read-only |
| `verify` | kit | Walk already-agreed criteria against the running product and collect evidence |
| `vibe` | kit | Find the next command, resume in-flight work, or learn the first-run sequence |
| `wait-what` | kit | Rephrase a message with the missing context, without requiring project setup |
| `wayfinder` | bring-back | Unresolved decisions span sessions, for a new product or a project split |
| `wizard` | full-map | A human-only provisioning or dashboard step needs a guided procedure |
| `writing-for-agents` | full-map | Write or improve skills, project instructions, and agent-facing documentation |

## Optional work is not missing work

`in-progress`, `misc`, and `deprecated` are not part of the promoted kit. The handbook names beta `setup-ts-deep-modules` for a specific situation. Confirm a beta's files are actually installed before recommending it, say it is beta, and keep its original invocation policy. `implement-spec`, `pr`, and `retro` are promoted skills. A file in this checkout is not proof it is installed in the user's harness. Do not silently promote the other experimental or misc skills into the everyday flow.

When a user names another available skill directly, explain that it sits outside the curated kit and read its own instructions before advising them. When it is unavailable, say what you could and could not verify; absence from the model's implicit skill list is not evidence that a user-invoked command is missing.
