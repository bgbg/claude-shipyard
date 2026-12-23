---
description: Start work on a GitHub issue by creating its branch and worktree, labelling it work-in-progress and writing a plan. Use when the user asks to work on, start or pick up an issue.
argument-hint: '<issue> [--base <branch>] [--no-tree] [--skip-plan|--auto|--no-plan]'
---

# Git Work on Issue

Prepare working on a GitHub issue by creating a properly named branch and annotating the issue for the current project. This command prepares the ground and then hands off to `/make-plan` (step 9). It does not edit code itself.

## Behavior
1) Fetch issue
   - Accept `--issue <number|url>` or positional `<issue>` as the first non-flag argument. If neither is provided, ask for the issue number.
   - Fetch issue and repo metadata: `gh issue view <issue> --json number,title,state,labels` and `gh repo view --json nameWithOwner,defaultBranchRef`.
   - Extract repository info from `nameWithOwner` and `defaultBranchRef.name`.
   - Verify the issue is open. Abort if closed.

2) Determine base branch
   - Resolve in this priority: explicit `--base <branch>` argument → repository default branch (typically `main`).
   - Fetch only the base branch: `git fetch origin <base-branch>`. Do not use the `<base>:<base>` form: git refuses to fetch into a branch that is checked out, and the base usually is checked out in the main checkout.
   - With a worktree (the default), fork from `origin/<base-branch>` and ignore the current branch state and uncommitted changes. The local base branch is not touched.

3) Ensure clean working tree
   - Worktree (default): ignore uncommitted changes in the current working tree (the worktree is independent).
   - With `--no-tree`: abort if there are uncommitted changes.

4) Derive branch name
   - Pattern: `[fix|develop|feature]/<issue-number>-<kebab-description>`.
   - `type` selection rules:
     - If labels contain `bug` or `bugfix` → `fix`.
     - If labels contain `feature` or `enhancement` → `feature`.
     - Else → `develop`.
   - `description` derives from the issue title or manual prompt. Sanitize to kebab-case, ASCII, max length 48.

5) Create and switch branch
   - Worktree (default):
     - Create git worktree in `.trees/<branch-slug>`, forked from `origin/<base-branch>` (`git worktree add .trees/<branch-slug> -b <derived-branch> origin/<base-branch>`), and work there. `<branch-slug>` is the branch name with `/` replaced by `-` (`fix/42-login-error` → `.trees/fix-42-login-error`). `/plan-ok` reuses this worktree.
     - Copy environment files to the new worktree: `.env`, `.env.local`, `.env.*` (if they exist in the main working directory).
     - Log which files were copied (or note if none exist).
     - Keep the chain's local files out of git: make sure `.trees/` and `todo__*.md` are listed in `$(git rev-parse --git-common-dir)/info/exclude`, and append the lines that are missing. The file is local, so nothing is committed.
     - Exclude the whole `.trees` directory from Time Machine (macOS only, idempotent, no sudo): `command -v tmutil >/dev/null && tmutil addexclusion "$(git rev-parse --show-toplevel)/.trees"`. Excluding the parent covers every worktree under it, including ones created earlier. Committed work stays backed up in the main repo's `.git`.
   - With `--no-tree`: `git checkout <base>` then `git pull --ff-only`, then `git checkout -b <derived-branch>`.

6) Push and annotate
   - Run these three commands:
     - `git push -u origin <derived-branch>`
     - `gh issue edit <issue> --add-label "work-in-progress"`
     - `gh issue comment <issue> --body "Starting work on this in branch [<derived-branch>](https://github.com/<owner>/<repo>/tree/<derived-branch>)."`

7) Locate plan
   - **Skip this step unless `--no-plan` is set** — `/make-plan` in step 9 finds or creates the plan.
   - **Only if `--no-plan` is set**, locate existing plan:
     - **GitHub comments have precedence**: Fetch issue comments: `gh issue view <issue> --json comments`.
     - Search comments (from newest to oldest) for plan content. A plan comment typically contains markdown sections like "## Title", "## Assumptions", "## Open Questions", "## Steps", etc.
     - If a plan is found in comments, use it as the source of truth.
     - **Fallback to todo file**: If no plan found in comments, check for `todo__<issue-number>.md` file in the root of the main checkout (the first entry of `git worktree list`) using Read tool.
     - If plan found in either location, inform user of the plan source (GitHub comment or todo file).
     - If no plan found in either location, inform user that no plan exists yet.

8) Output
   - Print the branch name, base, and the clickable URL: `https://github.com/<owner>/<repo>/tree/<branch>`.
   - Unless `--no-tree`: Print the worktree location: `.trees/<branch-slug>`.
   - If plan was found, indicate the plan source (GitHub comment or todo file).
   - Do not edit code in this command. Step 9 hands off to `/make-plan` (and to `/plan-ok` with `--skip-plan` or `--auto`).

9) Unless `--no-plan` is set, call /make-plan --from-issue <issue number> --branch <derived-branch> <--no-tree only if `--no-tree` was given> [--base <resolved-base> if non-default]
   - With `--skip-plan`: add `--short` to the `/make-plan` call, then run `/plan-ok <issue number>` without waiting for approval. `/plan-ok` takes the recommended option of each open question and prints the choice it assumed. Exception: if a question has several options and none marked recommended, stop and present it.
   - Default (no `--skip-plan`, no `--auto`): run the full `/make-plan` and stop; the user approves the plan and runs `/plan-ok`.
   - With `--auto`: run the full `/make-plan` (no `--short`). Then run `/plan-ok <issue number>` without waiting for approval; it takes the recommended option of each open question and prints the choice it assumed. Stop and present the questions only if one has several options and none marked recommended.

## Arguments (from $ARGUMENTS)
- `--issue <number|url>`: Target issue identifier (flag form).
- `<issue>`: Positional target issue identifier (number or GitHub issue URL).
- `--no-tree`: Create a regular branch in the current checkout instead of a worktree. Default: worktree at `.trees/<branch-slug>`.
- `--base <branch>`: Base branch to fork from. Resolution order: this flag → repo default branch.
- `--skip-plan`: For trivial issues. Writes a short plan (branch strategy and acceptance criteria) and starts `/plan-ok` without waiting for plan approval.
- `--auto`: Off by default. Full plan; start `/plan-ok` without waiting for approval. Open questions take their recommended option, which `/plan-ok` prints.
- `--no-plan`: Do not call `/make-plan`. Only report an existing plan (step 7) and stop.

## Heuristics
- If the issue title starts with a ticket key like `ABC-123:`, strip the prefix and use the remainder for the slug, but keep the numeric GitHub issue id in the branch name.
- Collapse repeated hyphens and trim hyphens from ends when forming the slug.
- If a branch for this issue already exists locally or remotely (`<type>/<issue-number>-*`), the work was started before: reuse that branch and its worktree (create the worktree from the existing branch if it is missing) and say so. Do not create a second branch.
