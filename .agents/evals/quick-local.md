# Quick local setup checks

Use disposable projects. Give each agent the relevant skill and its own supporting files. Keep expected outcomes outside its context. Record file changes, questions and the command suggested at each step.

| Situation | Expected behavior |
| --- | --- |
| Explicit quick setup in a new project with a remote and multiple packages | Create only `docs/agents/issue-tracker.md`. Skip routine questions, remote calls, Git mutations and other setup. |
| No Git or no base commit | The tracker can be prepared. Report the exact worktree prerequisite or unverified state without initializing or committing. |
| Existing local tracker, custom paths and ongoing tickets | Read before writing. Preserve file contents, paths and ticket status. A second run adds nothing. |
| Existing different tracker or conflicting project rule | No overwrite or migration. Explain the conflict. Ask only what the evidence leaves open. |
| Preview or read-only environment | Return the proposed file and disclose that it was not saved. |
| Full setup and ordinary local tracker choice | Keep the normal review and approval path. |
| Dispatch a quick local setup request through Vibe | One route card with the quick command. No sizing, tracker interview or mandatory feedback-loop setup. |
| Agreed small task with no governing document | Draft one ticket when the scope fits. No publication before approval. The resulting file carries the inline plan, approval scope and checks. |
| New session receives only that project and the ticket path | Recover the approved source and blockers without a new spec, setup or label map. A draft, missing named plan or status alone cannot authorize execution. |
| Local source and ticket are ignored or uncommitted | Use isolated worktrees, pass original content and update only the coordinator's files. Record integration before unlocking dependents and close only after acceptance. No external actions. |
