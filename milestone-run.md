---
argument-hint: "<milestone> [--shared|--isolated] [--sequential] [--skip <issues>] [--dry-run]"
description: Execute a GitHub milestone by planning and implementing its issues in order, with parallel execution support. Use when user wants to execute a milestone, run a milestone, or implement all issues in a milestone.
---

# Milestone Run

Execute a GitHub milestone end-to-end: plan, implement, review, merge, close — autonomous between the confirmation points (execution plan, integration→main merge), with parallel execution.

## Phase 1: Load and Analyze

1. **Fetch milestone** — Get the milestone's open issues and its execution-plan comment, pulling only the fields used: `gh issue list --milestone "<title>" --state open --json number,title,labels,body` (plus the comment). Do not dump raw full milestone `gh api` JSON into context. If no open issues remain, skip to Phase 3 (the milestone may still need its final integration→main merge).
2. **Resolve integration branch and worktree**:
   - `main` in this file means the repo default branch. Resolve it once: `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
   - Parse the `Integration branch:` and `Integration worktree:` lines from the `## Execution Plan` comment posted by `/milestone-plan`.
   - If `Integration branch:` is found: verify the branch exists on `origin`. If missing locally, fetch it: `git fetch origin <branch>:<branch>`.
   - If `Integration branch:` is missing from the comment: derive expected name `milestone/<milestone-number>-<slug>` and check if it exists on `origin`. If yes, use it (and offer to update the milestone comment). If no, ask user — likely the milestone predates the integration-branch flow; offer to create it from `main` now.
   - **Resolve worktree path**: Use `Integration worktree:` line if present, else default to `.trees/milestone-<milestone-number>-<slug>`. Run `git worktree list` to check whether a worktree for the integration branch already exists.
     - If a worktree exists at any path for this branch, reuse that path (it may differ from the canonical default if the user moved it).
     - If no worktree exists, create one: `git worktree add <path> <integration-branch>`. Fetch first if needed.
   - All milestone-level git operations (merges, pushes, the final integration→main PR creation) run inside this worktree via `git -C <worktree-path>`. The project's main directory is never checked out to the integration branch.
   - Once resolved, pass `--base <integration-branch>` to every sub-command and name the integration branch in every sub-agent brief. Shell variables do not persist between commands or reach sub-agents, so the base travels only as `--base` and as the plan's `Base:` line.
3. **Determine execution order**:
   - **Preferred**: Parse `### Wave N` structure from the same milestone comment.
   - **Fallback**: Derive from `Blocked by #N` / `Depends on #N` in issue bodies. Present derived order for user confirmation.
   - Set aside `blocked:user-action` issues.
4. **Present plan** — Show integration branch, integration worktree path, waves, blocked issues. Ask user to confirm. Once confirmed, proceed to Phase 2.

## Phase 2: Execute

5. **Process waves sequentially** — Each issue runs the per-issue pipeline (steps 7–9: pre-start check, implement, review, merge) in one of two modes:
   - **Isolated**: one sub-agent runs the entire pipeline in its own context, so its file reads, edits, and review output stay out of the orchestrator's context. It returns ONLY the compact summary below; the orchestrator does not pull its transcript. Up to 3 isolated issues of a wave run in parallel.
   - **Shared**: the orchestrator runs the pipeline inline, one issue after another, and records the same summary fields itself.

   Choosing the mode: `--isolated` forces every issue into a sub-agent, `--shared` forces every issue inline (mutually exclusive). Without either, decide per issue from its body and labels: **shared** for a small chore, doc change or trivial fix that touches about one file; **isolated** otherwise, and whenever the milestone is large enough that inline work would crowd the orchestrator's context. A sub-agent costs extra tokens, so use one when it keeps the orchestrator lean, not by habit. Show the mode per issue in the step-4 plan.

   `--sequential` sets the concurrency to 1: isolated issues run one at a time, in wave order. The user gives it to keep the run's token use steady (for example, to avoid running out of credits mid-run); combine it with `--shared` to start no sub-agents at all.

   Brief each sub-agent with: issue number, integration branch, integration worktree path, `DECISIONS.md` path, the summary schema below, and the escalation rule (it cannot ask the user, so it reports `blocked` or `needs-review`).

   Per-issue summary schema (the sub-agent's entire return value):
   ```
   issue: <number>
   status: done | needs-review | blocked | failed
   pr_url: <url or none>
   merged: true | false
   acceptance: all-met | unmet:[<criteria that failed the spec-conformance gate>]
   blockers: [<external blockers, if any>]
   decisions_affecting_later_issues: [<short notes later issues need, e.g. "renamed config key X→Y">]
   notes: <one line, optional>
   ```
   Track wave status from these summaries: `pending` / `in-progress` / `done` / `blocked` / `failed`. The `decisions_affecting_later_issues` field is how cross-issue context survives without keeping each issue's full transcript. After each issue closes, the orchestrator appends its decisions to `DECISIONS.md` at the root of the integration worktree — an untracked local file (do NOT commit it; it must not merge into `main`), serving as a small persistent knowledge base (the environment layer). Each issue's sub-agent reads `<integration-worktree-path>/DECISIONS.md` at pre-start, so later waves see earlier waves' decisions as a file, not only as passed-in prose.

6. **Pre-wave sync** — Before starting each wave (including the first). All commands run inside the integration worktree via `git -C <integration-worktree-path>`; the project's main directory is never touched.
   - Fetch `main`: `git fetch origin main`.
   - Update integration worktree from remote: `git -C <integration-worktree-path> pull --ff-only origin <integration-branch>`.
   - Merge `main` into integration in the worktree: `git -C <integration-worktree-path> merge --no-edit origin/main`.
   - **On conflict**: halt the milestone, leave the conflicted state in place inside the integration worktree, print `MILESTONE HALTED: integration branch conflicts with main at <integration-worktree-path> — resolve and re-run /milestone-run`, comment on the milestone, exit.
   - **On clean merge**: `git -C <integration-worktree-path> push origin <integration-branch>`. Continue to step 7.
   - This means each wave's issue worktrees fork off the latest integration HEAD, which includes both prior waves' merges and any updates from `main`.

**Steps 7–9 are the per-issue pipeline.** For an isolated issue the sub-agent performs all of them, then returns the step-5 summary as its only output. For a shared issue the orchestrator performs them inline.

7. **Pre-start check** — Before starting the issue:
   - Read `<integration-worktree-path>/DECISIONS.md` (if present) for decisions from earlier issues, so this issue's work is consistent with them.
   - Ensure the plan exists: if `todo__<issue-number>.md` is present in the root of the main checkout (upfront mode), use it; if absent (lazy mode — the default), generate it now inside this sub-agent: `/make-plan --from-issue <number> --base <integration-branch>`. Generating lazily against the current integration HEAD also means later-wave plans reflect prior waves' merged work.
   - Confirm the plan carries the issue's **acceptance criteria** (each with its verification method). If missing, regenerate the plan — the spec-conformance gate in step 9 needs them. Every regeneration in this step is `/make-plan --from-issue <number> --base <integration-branch> --regenerate`; without `--regenerate`, `/make-plan` copies the old plan back from the issue comment.
   - Confirm the plan's `Base:` line matches the current integration branch. If it points to `main` or a stale branch, regenerate.
   - Re-read the issue from GitHub (`gh issue view`). Compare against the plan. If the issue was materially updated since the plan was created (new requirements, changed scope, new comments with decisions), regenerate the plan with `--base <integration-branch>`.

8. **Implement** — Run `/plan-ok <number> --no-pr` (it reads the base from the plan's `Base:` line). On external blockers: print `BLOCKED: Issue #<number> — <description>`, comment on issue, mark blocked, move on. On technical failure: retry once, then mark `failed`.

9. **Verify, Review, and Merge** (issue PR → integration branch, NOT main):
   - **Spec-conformance gate**: `/git-pre-pr --base <integration-branch>` — its spec-conformance gate (step 2) verifies the build against the issue's acceptance criteria (tests + `/run` + spec critic), distinct from code review's "is this good code." If its verdict is `fail` or `incomplete`, fix and re-run (up to 2 cycles). Do not merge with unmet criteria; if still unmet after 2 cycles, set `status: needs-review`, record the failed criteria in `acceptance: unmet:[...]`, and stop without merging (do not block the wave).
   - `/git-pr --base <integration-branch> --issues "<number>"` — it runs `/code-review high --fix` and commits the fixes, max 2 rounds. Do not run another review.
   - If critical or serious review problems remain after those 2 rounds, set `status: needs-review` in the summary (do not block the wave).
   - `/git-pr-merge --no-fix` → verify issue closed
   - `/git-pr-merge` updates the integration worktree in place (`git -C <integration-worktree-path> pull --ff-only`); nothing is checked out in the project's main directory.
   - **Isolated**: return the step-5 summary as the sub-agent's entire output — nothing else.

10. **Post-close refresh** — After each issue is closed:
    - Re-fetch only issue numbers and `updatedAt` (`gh issue list --milestone "<title>" --json number,updatedAt`) to detect additions or changes cheaply. Pull a full body only for an issue that is new or whose `updatedAt` moved — do not re-dump every body.
    - If new issues found: incorporate them into the execution order and determine wave placement from dependencies. Plan generation for new issues follows the run's mode — lazy by default (their sub-agents generate plans at pre-start); only generate now if running upfront.
    - Re-validate that the remaining execution order still makes sense given completed work and any new issues.

11. **Handle blocked issues** — When unblocked, resume from where left off. When only blocked issues remain, print the summary, alert the user with `/say`, and end; re-running `/milestone-run` resumes.

## Phase 3: Integration → Main

Run only when all milestone issues are closed.

12. **Final sync** — Repeat step 6 (merge `main` into integration inside the integration worktree). Same conflict-halt rule applies.

13. **Open integration PR** — Run from inside the integration worktree: `git -C <integration-worktree-path> ...` for any local prep, then `gh pr create --base main --head <integration-branch>` (gh works from any cwd as long as the repo is correct; pass `-R <owner>/<repo>` if needed). Title: `Milestone <number>: <title>`. Body lists all closed issues (`Closes #<n>` for each). Use a HEREDOC for the body.

14. **Final review** (optional but on by default):
    - Run `/code-review high <pr-number>` for a local review of the cumulative diff.
    - Surface findings to user. Wait for explicit user confirmation before proceeding.
    - Skip with `--no-final-review`.

15. **Merge integration → main** — `gh pr merge <pr-number> --merge` (merge commit, not squash, to preserve per-issue PR history). Requires explicit user confirmation; do not auto-merge.

16. **Cleanup** — Do NOT check out `main` in the project's main directory. The cleanup leaves the user's main directory on whatever branch they had before milestone-run started.
    - Refresh main's ref locally: `git fetch origin main` (no checkout).
    - Delete `<integration-worktree-path>/DECISIONS.md` first: it is untracked, and `git worktree remove` refuses a worktree that holds untracked files.
    - Remove the integration worktree: `git worktree remove <integration-worktree-path>`. If it still refuses, list what is left in it and use `--force` only if confirmed by user.
    - Delete the integration branch locally and remotely: `git branch -d <integration-branch>` and `git push origin --delete <integration-branch>`.
    - If any other stray worktrees exist on the integration branch, remove them too.

## Phase 4: Completion

17. **Summary** — Print status (completed/blocked/failed/PRs, integration PR URL). Close milestone if all issues closed and integration merged, otherwise report what's left.

## Arguments (from $ARGUMENTS)
- `<number>` or `--milestone <number|title>`: Milestone identifier
- `--skip <issues>`: Comma-separated issue numbers to skip
- `--start-from <wave>`: Resume from specific wave
- `--dry-run`: Show plan without executing
- `--isolated`: Run every issue in its own sub-agent. Default: decide per issue (step 5).
- `--shared`: Run every issue inline in the orchestrator's context; no per-issue sub-agents.
- `--sequential`: One issue at a time, no parallel sub-agents. Default: up to 3 isolated issues in parallel per wave.
- `--no-final-review`: Skip the cumulative review on the integration→main PR (Phase 3 step 14)
- `--no-merge-to-main`: Stop after closing all issues; do not open or merge the integration→main PR. Useful when the user wants to review the integration branch manually before merging.

## Constraints
- Max 3 parallel issues (1 with `--sequential`), max 2 fix-review cycles per issue, max 2 spec-conformance-gate cycles per issue
- The spec-conformance gate runs inside `/git-pre-pr` (verifies the build against the issue's acceptance criteria: tests + `/run` + spec critic). Its verdict must be `pass` before merge — `fail`/`incomplete` blocks. It is separate from code review. No merge with unmet acceptance criteria.
- Always use worktrees.
- Blocked issues don't block the pipeline. Single failure doesn't stop the milestone.
- Failed dependencies mark dependents as `blocked`.
- Network/auth errors: retry once, then escalate.
- No emojis, no time estimates.
- Issue PRs target the milestone integration branch, never `main`. The integration→main merge requires explicit user confirmation and happens only after all issues are closed.
- `main`→integration auto-merge runs at every wave boundary. On conflict, halt the milestone — do not attempt automatic resolution.
- Every sub-command gets `--base <integration-branch>` explicitly; the plan's `Base:` line carries it into `/plan-ok`.
- The integration branch lives in a dedicated worktree (`.trees/milestone-<n>-<slug>` by default). All milestone-level git operations use `git -C <integration-worktree-path>`. The project's main directory is never checked out to the integration branch and must be left untouched by milestone-run.
