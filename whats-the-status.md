---
description: Report development status by correlating git branches and worktrees with todo__<n>.md plan files. Use when the user asks what is in progress or what the status of the work is.
argument-hint: '[<todo-file|branch>] [--quick] [--update-todo]'
effort: low
---

# Project Status Report: Branches vs Todo Files

Analyze git branches/worktrees and todo files to report development status.

## Inputs
- Optional: `<todo_file>` or `<branch_name>` to analyze specific item only
- `--quick`: Only show branch ↔ todo correlation and merge status, skip detailed commit-vs-plan comparison
- `--update-todo`: Write the status of each plan step back into its todo file (step 7). Default: report only.

## Analysis Steps

1. **Discover branches and worktrees**
   - List all git branches
   - List all git worktrees
   - Treat worktrees as regular branches for reporting

2. **Discover todo files**
   - Find all `todo__*.md` files in the root of the main checkout (the first entry of `git worktree list`)
   - Extract issue numbers from filenames (pattern: `todo__<number>.md`)

3. **Correlate branches with todo files**
   - Match branches to todo files using issue numbers
   - Branch pattern: `<prefix>/<number>-<description>` where `<number>` matches todo file

4. **Analyze each matched pair** (todo file + branch)
   - **If `--quick` is set**: Only check merge status and list the pair, skip detailed analysis below
   - Read todo file plan
   - Review branch commit history (`git log`)
   - Compare branch code, commit history vs todo plan steps
   - Summarize: completion status, pending items, deviations

5. **Check merge status**
   - Determine if branch is merged into its base branch (the `Base:` line of its todo file, else the repo default branch)
   - For merged branches: recommend removal

6. **Report orphaned items**
   - Todo files without corresponding branches: ask user for action (delete or other)
   - Branches without corresponding todo files: report as orphaned

7. **Update todo files**
   - Only when the user asked for it, in the conversation or with `--update-todo`: update each todo file with the current status of its branch.
   - Mark every plan step with a text prefix: `[x]` completed, `[~]` partially completed, `[ ]` not started. No emojis.

## Output Format

Compact report with sections:

### Active Development
- `<branch>` ↔ `<todo_file>`: brief status, completion summary

### Merged (Can Remove)
- `<branch>` ↔ `<todo_file>`: merged into <base>

### Orphaned Todo Files
- `<todo_file>`: no corresponding branch found, action needed?

### Orphaned Branches
- `<branch>`: no corresponding todo file

## Notes
- Issue numbers in branch names and todo filenames must match for correlation
- Analysis compares todo plan steps against actual branch commits and code changes
- Check merge status against the resolved base branch only
