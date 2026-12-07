## What it does

`retro` looks back over a coding [session](https://www.aihero.dev/ai-coding-dictionary/session) and diagnoses problems in the agent's **[environment](https://www.aihero.dev/ai-coding-dictionary/environment)**, ranked from most severe to least. It reads the session's own record (the current one by default, or one you point it at in the session logs) and surfaces the moments where the environment slowed the agent down or let a mistake slip through.

It inspects the environment, not the code itself, and it stops at diagnosis. It identifies what went wrong, names the category, and cites concrete evidence from the session, without proposing solutions, drafting rules, or editing any files.

## When to reach for it

You invoke this by typing `/retro`, and the agent won't reach for it on its own.

Reach for it at the end of a session that was harder than it should have been. For example, the agent searched too long for something, made a mistake a tool could have caught, missed a review issue, or needed information it could not reach. A smooth session has little to teach, and the findings come from the difficult ones. If you want a verdict on the code the session produced, use [code-review](https://aihero.dev/skills-code-review) instead.

## What it looks for

Each finding belongs to one category, grounded in observable friction from the session:

| Category | Problem it looks for |
| --- | --- |
| Navigation | The agent spent excessive [tool calls](https://www.aihero.dev/ai-coding-dictionary/tool-call) or effort locating files or uncovering hidden dependencies |
| Automated checks | The agent made a mistake an [automated check](https://www.aihero.dev/ai-coding-dictionary/automated-check) could have caught, an existing check sits unwired or broken, or the repo has no guardrail at all |
| Coding standards | The reviewer missed a mistake, or an existing standards rule proved ambiguous or ineffective |
| Global AGENTS.md | Steering files (`AGENTS.md` or `CLAUDE.md`, repo or global) are bloated with instructions that do not belong in always-loaded context |
| Tool economy | A tool call or custom tool (CLI or MCP) was disproportionately expensive for what it returned |
| No-ops | Instructions in steering files had no observable effect on the agent's behaviour |
| Information access | Crucial visibility (such as logs or service state) was unavailable or unreachable during the session |

All work splits into implementation and review, and that split shapes what counts as an environment problem. The implementing agent carries the most context pressure because it explores, writes code, and debugs failures, so bloated instructions in [AGENTS.md](https://www.aihero.dev/ai-coding-dictionary/agents-md) compete for attention in every session's [context window](https://www.aihero.dev/ai-coding-dictionary/context-window). The reviewing agent receives only a diff, so missed standards issues point to gaps in the review stage rather than implementation effort.

For missed checks and standards, `retro` inspects the repo's existing scripts and CI workflows first so an unwired or silently broken check is reported accurately. It also classifies missed review mistakes as either **mechanical** (a fixed syntactic pattern, banned API, import shape, or file-location rule) or **judgement calls** (cross-file consistency or matching surrounding style). A repo with no guardrail at all (no pre-commit hook and no CI job running lint, typecheck, and tests) is reported as a standing finding on its own.

## Common questions

**Does it propose fixes, write lint rules, or edit files?**

No. `retro` only diagnoses problems and presents the session evidence behind them. It stops before proposing solutions, workarounds, or file edits, leaving you to decide which findings matter and how to address them.

**Won't it just invent generic advice to fill its categories?**

Every finding must trace back to a specific moment and concrete evidence in the session's own record. This keeps the report grounded in what actually happened, though it can give extra weight to whatever this one session focused on. Discard any finding you cannot verify against the session trace, and treat the severity order as a starting point because a quiet, expensive friction point can rank below a loud, cheap one.

**My session is long. Run it now, or start fresh?**

By default it reviews the current session. That is the best case, because the friction is still in the context window. If the session has already moved out of the [smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone), [clear](https://www.aihero.dev/ai-coding-dictionary/clearing) it, and point a fresh `/retro` at the previous session in the session logs.

**How is it different from `improve-codebase-architecture`?**

The input and target are different. [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) reads the code and surfaces structural improvements to the codebase itself. `retro` reads a session history and diagnoses problems in the environment the agent worked in. Neither replaces the other.

## It's working if

- Every finding points back to a specific moment and concrete evidence in the session, not generic advice.
- Existing checks that sat unwired or silently broken are surfaced accurately rather than treated as absent.
- Mechanical mistakes, judgement-call misses, and steering bloat are cleanly separated by category.
- The output stops at problems, evidence, and impact without drifting into unsolicited fixes or edits.

## Where it fits

`retro` is the last step of the main chain, where you review how the chain went:

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

Run it after a build worth learning from, in the same session or pointed at that session's log. You can skip it after a smooth build.

- [code-review](https://aihero.dev/skills-code-review) is the review step whose missed catches and standards gaps `retro` inspects when evaluating the review environment.
- [ask-matt](https://aihero.dev/skills-ask-matt) routes across the whole set when you are unsure which skill the situation needs.
