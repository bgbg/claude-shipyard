---
description: Merge the PR for the current branch and clean up (issue, todo file, branch, worktree). Also use after a PR was merged on GitHub, to run only the cleanup.
argument-hint: "[--no-fix] [--no-cleanup] [--force-delete]"
---

# Git PR Merge

Take the last created PR for the current branch, merge it, and clean up the branch both locally and remotely.

Assume we are authenticated with GitHub. Run the commands without checking and deal with errors if they occur.

## Behavior

1) Determine the branch to merge, `<branch-name>` (for PR lookup and cleanup steps)
   - If the conversation context makes the branch unambiguous (e.g., a PR was just created or a worktree was used in this session, or branch name is explicitly mentioned), use that branch, even if the current directory has a different branch checked out.
   - Otherwise run `git branch --show-current`.
   - Use this name in later steps (PR lookup, branch deletion, worktree removal). Abort if it is the repo default branch.

2) Fix outstanding review comments (on by default)
   - If the conversation context contains code review comments (e.g., from `/code-review`), fix all of them before merging.
   - Commit and push the fixes.
   - Skip this step if `--no-fix` is passed.

3) Find and merge PR
   - Query `gh pr list --head <branch-name> --state all --json number,state,baseRefName` for the branch from step 1 and take the newest PR.
   - If no PR exists, abort with error message.
   - Capture `baseRefName` — this is the branch the PR merged into (may be `main`, `master`, or a milestone integration branch like `milestone/7-foo`).
   - If the PR is already merged (for example, merged on GitHub), skip step 2 and the merge, and go to the cleanup.
   - Otherwise execute `gh pr merge <pr-number> --merge` to merge the PR.
   - If merge fails, abort with error message.

4) Post-merge cleanup (default behavior)
   - **Update the base branch locally** (the branch the PR was merged into, captured in step 3 as `<baseRefName>`). Do NOT hardcode `main`. The behavior depends on where `<baseRefName>` is currently checked out:
     - Run `git worktree list --porcelain` and look for a worktree whose `branch` is `refs/heads/<baseRefName>`.
     - **If a worktree exists for `<baseRefName>` other than the current one** (e.g. milestone integration worktree): update it in place — `git -C <other-worktree-path> pull --ff-only`. Do NOT attempt `git checkout <baseRefName>` from the current location; that would fail because the branch is checked out elsewhere.
     - **If no other worktree has `<baseRefName>` checked out and the current location is a linked worktree** (`git rev-parse --git-dir` differs from `git rev-parse --git-common-dir`): run `git fetch origin <baseRefName>:<baseRefName>`. Do NOT check out the base inside the issue's worktree; the worktree must stay on `<branch-name>` so the next step finds it.
     - **If no other worktree has `<baseRefName>` checked out and the current location is the main checkout**: run `git checkout <baseRefName>` followed by `git pull --ff-only`.
   - Remove worktrees using the merged feature branch: Run `git worktree list` and parse output to find worktrees on `<branch-name>` (the branch from step 1, not the base), then `git -C <main-checkout> worktree remove <worktree-path>` for each, where `<main-checkout>` is the first entry of `git worktree list` (a worktree cannot be removed from inside itself) (non-blocking; continue if fails or no worktrees found).
   - Delete branches (run in parallel):
     - Delete local merged branch: `git branch -d <branch-name>`
     - Delete remote merged branch: `git push origin --delete <branch-name>`
   - Remove `todo__<issue-number>.md` from the root of the main checkout if present (non-blocking).
   - Remove the `work-in-progress` label from the linked issue: `gh issue edit <issue-number> --remove-label "work-in-progress"` (non-blocking).
   - Close open PR review comment threads: Use `gh api` to resolve any open review comment conversations on the merged PR (non-blocking; continue if none found).
   - Close the linked issue (from the PR body's `Closes #<n>`, else the branch name) if the merge did not: GitHub closes it only when the PR merges into the default branch. `gh issue close <issue-number> --comment "Closed by PR #<pr-number>."`

5) Verify the cleanup
   - Check each item and fix what is left over before reporting:
     - Issue: `gh issue view <issue-number> --json state` is `CLOSED`.
     - Todo file: `todo__<issue-number>.md` is gone from the root of the main checkout.
     - Worktree: `git worktree list` has no entry on `<branch-name>`.
     - Local branch: `git branch --list <branch-name>` is empty.
     - Remote branch: `git ls-remote --heads origin <branch-name>` is empty.
   - Print one line per item (`done` or what remains and why). With `--no-cleanup`, the branch and worktree lines read `kept`.
   - A local branch that `git branch -d` refuses to delete stays unless `--force-delete` was given: report it, do not force it.

## Arguments (from $ARGUMENTS)
- `--no-fix`: Skip fixing review comments before merging.
- `--no-cleanup`: Skip branch deletion (both local and remote).
- `--force-delete`: Force delete local branch even if not fully merged (use `-D` instead of `-d`).

## Error handling
- If PR doesn't exist: abort with "No PR found for branch '<branch-name>'"
- If merge fails: abort with "Failed to merge PR #<number>. Check the PR status and try again."

## Examples
- `git-pr-merge` → merge last PR for current branch and clean up
- `git-pr-merge --no-cleanup` → merge PR but keep branches
- `git-pr-merge --force-delete` → merge PR and force delete local branch

## Heuristics
- This is a fast, script-like action. Minimal validation, maximum speed.
- Use merge strategy (not squash or rebase) to preserve commit history.
- Clean up both local and remote branches by default for hygiene.
