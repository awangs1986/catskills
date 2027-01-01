<!-- cat-skills:quick-local -->
# Local Markdown tickets

This project tracks work in local files. Use the existing project instructions and checks. No external tracker, label setup, domain docs or remote access is required.

## Source and tickets

- Use the current plan at its supplied location or `.scratch/<change>/plan.md`. An existing current spec also works. A single approved small task may carry its complete inline plan in the ticket itself.
- After approval, `/to-tickets` writes one Markdown file per ticket to `.scratch/<change>/issues/<NN>-<slug>.md`. Start at `01`. Preserve existing numbers, checks and comments on reruns.
- Each ticket includes its source and revision when known, the intended result, observable acceptance checks, `Blocked by` with direct ticket IDs or `None`, and `Status` starting at `ready-for-agent`. Use `## Comments` for progress and evidence.

## Local execution

- `/implement-spec` runs approved tickets on one local integration branch. Start each ready ticket from the current integration tip in its own Git worktree and branch. Follow project and host conventions. Preserve existing edits and worktrees.
- The coordinator owns the original tracker files. Mark a claim `in-progress` and record the worker branch and worktree. Pass the source and ticket contents to workers when local files are absent in their worktrees. Never maintain independent status copies.
- On integration, record the commit and report `integrated/total`. A prerequisite is satisfied by verified integration on the branch. Keep skipped or stalled work open. Reconcile prior commits and claims on resume.
- Mark a ticket `done` only after acceptance. Append the integration commit and `Checks run` under `## Comments`. Preserve unfinished work. No remote issues, pushes, pull requests or merge into the default branch are implied.
