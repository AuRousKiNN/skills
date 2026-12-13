---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Start every subagent with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. In every dispatch brief (for ticket implementation or review fixes), explicitly specify the verification scope for that round (targeted or full); the brief's verification scope takes precedence over any literal full-suite command in a ticket's acceptance criteria. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - reads and follows the `tdd` skill (via `<skills>` or `~/.agents/skills/tdd/SKILL.md`) to build the ticket;
   - strictly follows the verification scope in its brief — normally **targeted tests** (scoped to the ticket) and fast incremental compile/static checks, never unilaterally running the full test suite or repo-wide gates inside an individual worktree (full-suite runs belong on the integration branch); if the repo's test runner has a flag to reject full-suite fallback, enable it and pass an explicit filter when needed;
   - merges the integration branch tip into its own branch, commits all changes so `git status --short` is clean, and posts its branch name, commit SHA, changed files, and verification results to the coordinator before ending its turn.

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**. Have it report the integration branch tip before and after the merge, and record that `<before>..<after>` range against the ticket: it is the ticket's net contribution, conflict resolution included, whether or not the merge was a fast-forward.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency. For larger specs (e.g., > 5 tickets), after the first 1–2 foundational tracer-bullet tickets merge into the integration branch, run an **Architecture-only** `code-review` checkpoint before fanning out the rest of the frontier; if it reports `Redesign needed`, pause all new dispatches, stop immediately, report what is broken in the current shape to the user, and wait for user intervention.

7. Once all tickets are complete and merged onto the integration branch, run the repo's full test suite and full static/lint gates on the integration branch before starting the first `code-review`. Then read and follow `code-review` (project `.agents/skills/code-review/SKILL.md` if present, otherwise `~/.agents/skills/code-review/SKILL.md`, with the **Architecture** axis enabled) on the integration branch. If the diff is too large for one reviewer to read (as a rough guide, over 1500 changed lines or 40 files by `git diff --shortstat` against the branch the integration branch was cut from), also pass **shards** sized to your judgement: use the recorded ticket ranges from step 5 as building blocks, grouping small or closely related tickets into one shard and splitting any oversized ticket by directory or module so each shard is cohesive and comfortable for one reviewer while together covering the full diff. Give each shard a label, its diff scope (one or more ranges or path filters), and the ticket reference(s) it covers.
   - If the **Architecture** axis reports `Redesign needed`: **stop immediately** — do not patch, do not dispatch fix subagents, and do not start a redesign on your own. Present the review report (highlighting what is broken in the current shape) to the user and wait for explicit user intervention (e.g., whether to run `/architect` or take another direction).
   - Otherwise (`Clean` or `Patchable`), fix all issues raised by the code review, reading and following `principle-fix-root-causes` (via `<skills>` or `~/.agents/skills/principle-fix-root-causes/SKILL.md`) when fixing issues or failures:
     - Dispatch each fix **implementer subagent** with the verbatim review report (or its file pointer) and the spec/ticket pointers so it derives the root-cause fix directly against the spec and findings—never translate findings into prescribed edits, step-by-step instructions, or target signatures.
     - If the review was **not** sharded, fix everything in a single fresh **implementer subagent**.
     - If the review **was** sharded, group the findings by size and file overlap to choose how many fresh **implementer subagent**s to dispatch: combine small or overlapping findings into one subagent, and parallelize independent larger groups across separate worktrees merged back via **merger subagent**s (same worktree and merge flow as steps 4 and 5). Handle any cross-cutting findings (`Whole spec` or `Architecture` `Patchable` items) in a fresh **implementer subagent** after those fixes merge.
   - After merging an intermediate review-fix round onto the integration branch, prefer the repo's incremental / affected-scope checks (with automatic fallback to full runs when infrastructure, config, or build metadata changes trigger it) for a fast regression before re-reviewing rather than forcing a full run on every intermediate round.
   - Once the final review passes and before closing tickets or marking a PR ready in step 8, run the full test suite and repo-wide static/lint gates one final time if any new commits or code changes landed since the last passing full run (skip repeating them when no code changes occurred since that full green run).

8. If a draft PR exists, mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch.

9. Clean up all **implementer subagent** worktrees.
