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

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket;
   - merges the integration branch tip into its own branch before reporting done

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**. Have it report the integration branch tip before and after the merge, and record that `<before>..<after>` range against the ticket: it is the ticket's net contribution, conflict resolution included, whether or not the merge was a fast-forward.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency. For larger specs (e.g., > 5 tickets), after the first 1–2 foundational tracer-bullet tickets merge into the integration branch, run an **Architecture-only** `code-review` checkpoint before fanning out the rest of the frontier; if it reports `Redesign needed`, pause new dispatches and run the redesign flow in step 7 first.

7. Once all tickets are complete, call the Skill tool with `code-review` (with the **Architecture** axis enabled) on the integration branch. If the diff is too large for one reviewer to read (as a rough guide, over 1500 changed lines or 40 files by `git diff --shortstat` against the branch the integration branch was cut from), also pass **shards**: one per ticket, each the ticket reference plus its recorded range from step 5.
   - If the **Architecture** axis reports `Redesign needed`: stop patching. Run `architect` (with `principle-redesign-from-first-principles`) against the integration branch and the review findings to pick a new shape. If the redesign changes the spec's external contract, confirm with the user first. Execute the redesign in fresh **implementer subagent**(s) (split into sequential units if too large for one context window), removing accumulated workarounds before fixing any remaining Standards/Spec findings.
   - Otherwise (`Clean` or `Patchable`), fix all issues raised by the code review, calling the Skill tool with `principle-fix-root-causes` when fixing issues or failures:
     - If the review was **not** sharded, fix everything in a single fresh **implementer subagent**.
     - If the review **was** sharded, dispatch at least one fresh **implementer subagent** per ticket that has findings, running in parallel in separate worktrees and merged back via **merger subagent**s (same worktree and merge flow as steps 4 and 5). Split a ticket's findings across more subagents if a single ticket still has too much work for one context window. Handle any cross-ticket findings (`Whole spec` or `Architecture` `Patchable` items) in a fresh **implementer subagent** after the per-ticket fixes merge.

8. If a draft PR exists, mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch.

9. Clean up all **implementer subagent** worktrees.
