---
description: Create a GitHub Pull Request for the current branch with a generated title and body, then run code review. Use when the user asks to open or create a PR.
argument-hint: '[--base <branch>] [--issues "1,2"] [--comment] [--no-code-review]'
---

# Git PR

Create a well-formed GitHub Pull Request for the current project, ensuring the branch is pushed, title and body are set, and an existing draft PR is reused.

## Behavior
1) Ensure remote and push (attempt fast path)
   - Attempt `git push -u origin <branch>` if no upstream; otherwise `git push`.
   - On failure, fix the cause and push again: behind the remote → `git pull --rebase`; a failing git hook → fix what it reports.
   - Stop and print the exact git error only for what you cannot resolve yourself (a rebase conflict that needs a decision, missing permissions).

2) Detect an existing PR (best-effort)
   - Query `gh pr view --json number,state,url,headRefName,baseRefName,isDraft` for the branch.
   - If an open PR exists and is not draft, print URL and exit.
   - If an open PR exists and is draft, note it for later processing and continue to step 3.
   - If this lookup errors (e.g., no PR found, fork nuance), proceed to create a PR.

3) Title and body generation
   - Generate title:
     - Use the plan title (`todo__<issue-number>.md` in the root of the main checkout) or the issue title. Without either, summarize the commits in `<base>..HEAD` in one line.
     - If branch name matches pattern `feature/123-foo` or `fix/456-bar`, extract issue number for later use
   - Generate body:
     - Write it from the plan (`todo__<issue-number>.md`, when there is one) and the diff `<base>...HEAD`: a few bullets on what changed and why, then how it was verified (the acceptance criteria and their results, when a plan exists). Do not paste the commit messages.
     - No emojis in the PR body.
     - **Issue linking**: The PR body includes a `Closes #<issue-number>` footer, so merging the PR closes the issue:
       - If `--issues` parameter provided: add `Closes #<number>` for each issue
       - Otherwise, infer issue number from branch name (e.g., `feature/123-add-auth` → `Closes #123`)
       - If no issue number can be determined, open the PR without an issue link and say so in the output.

4) Create PR (bias for action)
   - Resolve base branch in this priority: explicit `--base <branch>` argument → repo default branch.
   - Execute `gh pr create` with generated `--title`, `--body`, `--base <resolved-base>`. Set `--head` for forks if needed.
   - On failure, read the `gh` error, fix what you can (push the branch, correct the base) and retry once. Otherwise print the error verbatim and stop.
   - Print resulting PR URL.

5) Post-create actions:
   - If an existing draft PR was detected in step 2: `gh pr ready <pr-number>`
   - Remove `planning` label from linked issue(s): `gh issue edit <issue-number> --remove-label "planning"`
   - If `--comment` flag provided: `gh issue comment <issue-number> --body "<summary with PR link>"`
     - Generate the summary from commit messages without calling any tools
   - All of these are non-blocking — if any fail, log the error and continue

6) Code review (on by default, skip with `--no-code-review`)
   - This is the only place in the workflow that runs code review. `/plan-ok`, `/issues-run` and `/milestone-run` rely on it.
   - Run `/code-review high <pr-number> --fix`. It reviews in chat and applies the fixes to the working tree.
   - Re-run the tests, then commit and push the fixes.
   - If the review found critical or serious problems, run one more round. Maximum 2 rounds.

## Arguments (from $ARGUMENTS)
- `--issues "123,456"`: Explicitly specify issue numbers to close (adds `Closes #<number>` footers to PR body). If not provided, infers from branch name pattern (e.g., `feature/123-add-auth` → issue #123).
- `--base "<branch>"`: Target branch to merge into. Resolution order: this flag → repo default branch.
- `--comment`: Add a summary comment to linked issue(s) with PR details. (default: skip)
- `--no-code-review`: Skip the code review after PR creation.
