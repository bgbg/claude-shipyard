---
description: Write an implementation plan (todo__<n>.md) from a GitHub issue or a task description, without changing code. Use when the user asks to plan an issue or a task.
argument-hint: '<issue|output-file> [--base <branch>] [--branch <name>] [--no-tree] [--short] [--regenerate]'
---

# Plan work on a task

Create a concise, implementation-ready plan. Do not change any existing code.

## Branch Strategy Detection
Before generating, determine branch strategy:
- Branch name: user-specified `--branch <name>`, or auto-generate as `[fix|develop|feature]/<issue-number>-<kebab-description>` (the same pattern as `/git-work-on-issue`)
- Worktree: default ON unless `--no-tree` specified
- Base branch: resolve in priority order: explicit `--base <branch>` argument → repo default branch (typically `main`). Always record the resolved base in the plan.
- If branch/worktree preference is clear: include "Branch Strategy" section in plan
- If unclear: omit section, add Open Question Q0 asking about it with options and implications

## Issue Mode (`--from-issue <number|url>` or positional number)
1. **Fetch** issue data (`gh issue view <issue> --json number,title,state,body,comments`) and add "planning" label (non-blocking)
2. Verify issue is open. Abort if closed.
3. **Check for existing plan** (from fetched comments, newest-first). With `--regenerate`, skip this step: ignore plan comments and any existing todo file, and write a new plan in step 4.
   - **Found**: Copy to `todo__<issue-number>.md`, append any comments on open questions. Do not regenerate. Exit.
   - **Not found**: Check for existing `todo__<issue-number>.md`. If exists, ask user whether to regenerate or keep.
4. Only if no existing plan: analyze issue content and generate plan
5. **Write** `todo__<issue-number>.md` (absolute path, in the root of the main checkout (the first entry of `git worktree list`), not in the issue's worktree). Make sure `todo__*.md` is listed in `$(git rev-parse --git-common-dir)/info/exclude`

## General Mode
1. First argument = output file path
2. Generate plan using entire project as context
3. **Write** specified output file (absolute path)

## Short Mode (`--short`)
For trivial issues, called by `/git-work-on-issue --skip-plan`. Write only: Title, Branch Strategy, Acceptance Criteria, and Open Questions only if a choice with two or more options exists. Skip the other sections. The Acceptance Criteria are required because the `/git-pre-pr` gate needs them.

## Post-Generation
If steps include sub-issues, offer to create them via `gh issue create` and update plan with actual numbers.

## Plan Structure

Required sections:
1. **Title**: one-line goal. Good: "Multi-worker deployment (#311)". Bad: "Implementation Plan: Issue #311"
2. **Branch Strategy** (if determined; otherwise capture as Q0). Must include three lines: `Branch: <name>`, `Worktree: <yes|no>`, `Base: <branch>`. The `Base:` line is required so `/plan-ok` knows what to fork the worktree from.
3. **Issue Summary** (issue mode only)
4. **Assumptions**: key assumptions affecting scope/design
5. **Open Questions**: Q0 for branch strategy if needed, then Q1, Q2... Each with up to 3 options (A/B/C) with 1-2 sentence implications. "No questions" if none.
6. **Approach**: rationale, alternatives briefly noted
7. **Steps**: numbered, outcome-focused. For complex tasks, break into sub-issues.
8. **Acceptance Criteria** (required): a checklist where every item is a falsifiable statement that names its verification method — the test to run, the command/`/run` steps to execute, or the manual check. In issue mode, carry these down from the issue's spec/acceptance criteria (set by `/milestone-plan`); if the issue has none, write them and note the gap. These are what `/milestone-run` verifies the PR against before merge — not optional.

Optional (add only if they reduce ambiguity): Scope/Non-Goals, Requirements/Constraints, Risks/Mitigations, Dependencies, Deliverables, Rollout/Backout.

## Arguments (from $ARGUMENTS)
- `<output-file>`: Output path (general mode)
- `--from-issue <number|url>` or `<number>`: GitHub issue
- `--no-tree`: Record `Worktree: no` (default: `Worktree: yes`)
- `--branch <name>`: Custom branch name
- `--short`: Short plan for trivial issues (see Short Mode)
- `--regenerate`: Write a new plan even if a plan comment or `todo__<issue-number>.md` exists, and overwrite the todo file. Callers use it when the existing plan is stale (wrong base, missing acceptance criteria, issue changed).
- `--base <branch>`: Base branch to fork from. Resolution order: this flag → repo default branch.

## Style
- Expert audience, crisp, skimmable. Bullets over paragraphs. Backticks for code.
- Numbered flat lists over nested bullets. No time estimates or emojis.
- Written for the user who reviews the plan and the agent that implements it: explicit, self-contained steps, consistent terminology.
- Sub-issues: basic markdown only for `gh issue create` compatibility.
