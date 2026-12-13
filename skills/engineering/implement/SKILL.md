---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Read and follow the `tdd` skill (via `<skills>` or `~/.agents/skills/tdd/SKILL.md`) where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

When fixing bugs, test failures, or review issues, read and follow `principle-fix-root-causes` (via `<skills>` or `~/.agents/skills/principle-fix-root-causes/SKILL.md`).

Once done, commit your work to the current branch.

Then read and follow `code-review` (project `.agents/skills/code-review/SKILL.md` if present, otherwise `~/.agents/skills/code-review/SKILL.md`) to review the work. If the Architecture axis is enabled and reports `Redesign needed`, stop immediately, report what is broken in the current shape to the user, and wait for user intervention (do not patch or start a redesign on your own). Otherwise, commit any fixes on top.
