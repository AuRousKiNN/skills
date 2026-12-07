---
name: retro
description: "Conduct a retrospective on a coding session."
disable-model-invocation: true
---

The user has asked for a **retrospective**. Diagnose **problems** in the coding agent's **environment** from the session, grounded in concrete evidence. Report problems and evidence only, without proposing solutions, fixes, or edits.

## Steps

1. Read the primary sources for the session the user specifies. This may mean searching through session logs on this machine. If the user doesn't specify a session, default to the current one.

2. Look for concrete environment problems in these categories:

- **Navigation**: Where did the agent struggle to locate the right files or uncover hidden dependencies between files? _Use when_ the session spent excessive effort searching for a piece of information.
- **Automated checks**: What mistakes did the agent make that an automated check (linting, typing, tests, filesystem linters) could have caught? Read the repo's own check commands first (`package.json`/build-tool `lint`/`check` scripts, CI workflows) so an existing check that sits unwired or silently broken is identified accurately. A repo with no **guardrail** (no pre-commit hook and no CI job running its lint/typecheck/test command) is itself a finding: an un-linted repo is a standing missed opportunity, not a neutral default. _Use when_ the agent made a checkable mistake, or the repo has no guardrail at all.
- **Coding standards**: What mistakes did the **reviewer agent** miss, and are they **mechanical** (a fixed syntactic pattern, banned API, import shape, file-location rule) or **judgement calls** (cross-file consistency, matching surrounding style)? Note any existing standards rule that proved ambiguous or ineffective. _Use when_ the reviewer agent failed to catch a mistake.
- **Global AGENTS.md**: Where are steering files (`AGENTS.md`/`CLAUDE.md`, repo or global) bloated with instructions that do not belong in always-loaded context? _Use when_ `AGENTS.md` or `CLAUDE.md` is particularly large in the repo or the user's global scope.
- **Tool economy**: Which tool calls were disproportionately expensive for what they returned, and which custom tools (CLIs, MCPs) were token-inefficient? _Use when_ the agent made expensive or wasteful tool calls.
- **No-ops**: Which instructions in steering files had no observable effect on the agent's behavior? _Use when_ steering files are large and unwieldy.
- **Information access**: What crucial information was unavailable or unreachable to the agent during the session? _Use when_ missing visibility blocked or slowed the agent.

3. Present the findings to the user in order of severity. For each finding, state the category, what went wrong, concrete evidence from the session, and its impact. Report problems and evidence only; stop before proposing fixes, workarounds, or edits.

## Reference

### Implementation vs Review

All work goes through two stages: implementation and review. The implementation agent has the most **context pressure**, because it is responsible for exploration, writing code, and debugging failures.

The review agent has the least context pressure, because it receives a diff and needs no exploration, code writing, or debugging.

This distinction helps explain why instructions loaded into every implementation session cause context bloat, and why missed review issues are an environment failure in the review stage.
