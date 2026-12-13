---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along Standards and Spec by default, with an optional Architecture axis (against /architect) when explicitly requested. Runs active axes in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Review of the diff between `HEAD` and a fixed point the user supplies, along two default axes plus one optional third axis:

- **Standards** *(default)*: does the code conform to this repo's documented coding standards?
- **Spec** *(default)*: does the code faithfully implement the originating issue / spec?
- **Architecture** *(optional)*: does the system shape hold up against the `architect` skill, or are workarounds stacking on the wrong design? Enable only when the caller or user explicitly requests it (e.g., `/implement-spec`).

All active axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window. If the caller explicitly requests a single axis (e.g., Architecture-only checkpoint), run only that sub-agent.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is against the merge-base). Also note the list of commits via `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn the sub-agents in parallel

Issue all sub-agent calls together, in the foreground, and aggregate the reports they return.

**Standards sub-agent prompt** should include:

- The full diff command and commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

**Spec sub-agent prompt** should include:

- The diff command and commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

**Architecture sub-agent prompt** *(only when the Architecture axis is enabled)* should include:

- The full diff command and commit list.
- Any relevant ADRs / architecture docs in the repo, plus the spec (if available, for boundary context).
- The brief: "Read the `architect` skill at `~/.agents/skills/architect/SKILL.md` (and any principles it references that apply), then review the system shape of this change against it — NOT local code smells (another reviewer handles those). Judge only structural issues introduced or amplified by this diff, not pre-existing legacy debt. Inspect both the diff and commit history for repeated workarounds stacking on the wrong shape. End with a verdict: `Clean`, `Patchable`, or `Redesign needed`. If `Redesign needed`, state what is broken in the current shape (rather than proposing local patches or a new design) and explicitly require stopping and escalating to the user before any further patching or redesign. Under 400 words."

**When the caller passes shards.** A caller whose diff is too large for one sub-agent (e.g. `/implement-spec`) may pass **shards** at whatever granularity it chose: each a label, a diff scope (one or more ranges or path filters), and the ticket(s) or spec section it covers, together covering the whole diff. Never shard on your own; without shards from the caller, run this step as written above. With shards:

- **Standards**: one sub-agent per shard, with the same prompt but that shard's diff scope in place of the full diff.
- **Spec**: one sub-agent per shard, with that shard's diff scope and its ticket(s) (or the part of the spec it covers) in place of the full diff and spec. Add one **global Spec** sub-agent given the full spec, the commit list, and `git diff --stat <fixed-point>...HEAD` only, with the brief: "Report (a) requirements in the spec that no commit or changed file appears to address, and (b) behaviour that two shards each implement half of, or both implement. Quote the spec line for each finding. Under 400 words."
- **Architecture**: never sharded, since system shape only shows across the whole change. Run its one sub-agent with `--stat` and the commit list in place of the full diff, and tell it to read hunks on demand.

### 5. Aggregate

Present the active reports under `## Standards`, `## Spec`, and (when run) `## Architecture` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the axes are deliberately separate (see _Why separate axes_).

When sharded, group each axis's findings under `### <shard label>` sub-headings, with the global Spec report under `### Whole spec`. Drop exact duplicates only.

End with a one-line summary: total findings per active axis, the worst issue _within each axis_ (if any), and the Architecture verdict (`Clean` / `Patchable` / `Redesign needed`) if run — when `Redesign needed`, stop immediately, report what is broken in the current shape, and wait for the user to intervene (do not patch or start a redesign unilaterally). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why separate axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**
- Code that meets the spec and looks locally clean, but only by stacking workarounds on a broken shape → **Standards pass, Spec pass, Architecture fail.**

Reporting them separately stops one axis from masking the other.
