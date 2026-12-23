---
description: Implement an approved plan, from branch and worktree setup through the work to the pre-PR check and the PR. Use when the user approves a plan or says to start implementing it.
argument-hint: '[<issue|plan-file>] [--no-pr] [--no-code-review]'
---

# Plan OK

Start implementing the plan, adhering to it and the user's instructions.

## Behavior

### 1) Determine plan source
- `--file <path>`: explicit plan file
- `--issue <number|url>`: GitHub issue
- `<argument>`: smart detection — numeric = issue number, contains "github.com" = issue URL, otherwise = file path
- No arguments: ask user

### 2) Fetch plan content
- `todo__<N>.md` files live in the root of the main checkout (the first entry of `git worktree list`), not in the issue's worktree.
- **File (preferred)**: Read locally. Extract issue number from `todo__<N>.md` filename. Do NOT fetch from GitHub.
- **Issue**: Use local `todo__<issue-number>.md` if exists. Otherwise fetch from issue comments (newest-first, look for plan sections). Abort if no plan found.

### 3) Parse and validate
- **Branch strategy**: Extract from "## Branch Strategy" section. Read `Branch:`, `Worktree:`, and `Base:` lines. If missing and not in Open Questions, abort: "Cannot proceed - plan must specify branch name and worktree preference"
- **Base branch resolution**: Use the plan's `Base:` line if present. If missing, fall back to the repo default branch. Do not silently default to `main` if the plan was generated with a non-default base.
- **Open questions**: If "No questions", proceed. A question with one option left is answered: proceed. A question with several options left and one marked recommended: take the recommended option and print one line per such question with the choice assumed, then proceed. Several options left and none marked recommended: present to user and wait.
- **Contradictions**: Answers take precedence over plan text — update plan silently. If answers contradict each other, ask user.

### 4) Post plan to GitHub
- `gh issue edit <issue-number> --add-label "work-in-progress" --remove-label "planning"`
- `gh issue comment <issue-number> --body "<plan>"` (heredoc)

### 5) Setup branch and worktree
Use the resolved base branch from step 3.

**Worktree (`Worktree: yes`, or no `Worktree:` line)**: Check `git worktree list`. If exists for branch (`/git-work-on-issue` normally created it), switch to it. Otherwise create at `.trees/<branch-slug>` (the branch name with `/` replaced by `-`), forked from the resolved base: `git worktree add <path> -b <branch-name> origin/<base>`. Fetch the base first if needed: `git fetch origin <base>`. After creating it, set it up as `/git-work-on-issue` step 5 does: copy `.env`, `.env.local` and `.env.*` from the main checkout if they exist (log which), list `.trees/` and `todo__*.md` in `info/exclude`, and exclude `.trees` from Time Machine (`command -v tmutil >/dev/null && tmutil addexclusion "$(git rev-parse --show-toplevel)/.trees"`, run from the main checkout).

**No worktree (`Worktree: no`)**: Checkout the resolved base, fast-forward, then create the new branch off it. If the branch already exists, just check it out.

### 6) Work
- Implement the plan. Test as you go and fix errors as they appear.
- Commit and push after completing steps or significant milestones.
- Done when every item in the plan's Acceptance Criteria passes its named verification. Run each one before finishing.
- Work through ordinary errors (failing tests, timeouts, tool errors). Stop for the user only when a step needs something only they can supply, such as credentials or a product decision the plan leaves open.

### 7) Review step
- Skip this step if `--no-pr` is set.
- `/git-pre-pr --base <resolved-base>` → `/git-pr --base <resolved-base>` (omit `--base` if it equals the repo default). Pass `--no-code-review` through to `/git-pr` if set.
- `/git-pr` runs the code review and applies the fixes. Do not run another review here.

## Arguments (from $ARGUMENTS)
- `--file <path>`: Plan file path
- `--issue <number|url>`: GitHub issue
- `<argument>`: Positional with smart detection (numeric/URL/path)
- `--no-code-review`: Open the PR without code review (passed through to `/git-pr`)
- `--no-pr`: Stop after step 6. `/issues-run` and `/milestone-run` use this because they run the pre-PR gate, the PR and the review themselves.
