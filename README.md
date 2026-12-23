# claude-shipyard

A collection of [Claude Code](https://docs.claude.com/en/docs/claude-code) slash commands for shipping software through GitHub — issues, plans, branches, PRs, reviews, merges, milestones.

These are personal commands that have evolved over months of daily use. They lean heavily on `gh`, git worktrees, and other Claude Code commands as composable building blocks.

## What's in here

### Issue → branch → plan
- **`/git-make-issue`** — Generate a clear GitHub issue title + description, then create it.
- **`/git-work-on-issue`** — Create a properly-named branch and worktree for an issue, label it `work-in-progress`, and generate a plan.
- **`/make-plan`** — Generate an implementation plan from a GitHub issue or general task. Writes `todo__<n>.md`.
- **`/plan-ok`** — Plan is approved; start implementing it.
- **`/plan-updated`** — Re-validate a user-edited plan for contradictions.

### Code review and PRs
- **`/git-pre-pr`** — Comprehensive self-review before opening a PR (tests, secrets scan, exception-handling check, maintainability, missing tests, etc.).
- **`/git-pr`** — Create a well-formed PR with auto-generated title and body.
- **`/git-pr-merge`** — Merge the current PR, clean up (issue, todo file, branch, worktree) and verify the cleanup. Run it on an already-merged PR to do only the cleanup.

### Multi-issue orchestration
- **`/issues-run`** — Run a full plan→implement→review cycle over a list of issues. Sequential by default, `--parallel` for waves. Plans first (where humans intervene most), then execute. PRs into the default branch are left for you to merge (`--merge` to auto-merge); PRs into other bases merge automatically.
- **`/milestone-plan`** — Turn a brainstorm or design doc into a GitHub milestone with issues and a dedicated integration branch + worktree.
- **`/milestone-run`** — Execute a milestone end-to-end. Issue PRs target the milestone integration branch, never `main`, until everything's ready. Decides per issue between a sub-agent and inline work; `--shared`, `--isolated` and `--sequential` override.
- **`/brainstorm`** — Iterative brainstorm for large milestones, features, or architectural decisions.

### Misc
- **`/dataviz`** — Create or revise a publication-quality figure following Tufte/Few/Doumont principles (matplotlib/seaborn defaults baked in).
- **`/whats-the-status`** — Project status: branches vs. todo files.
- **`/say`** — Speak text aloud via macOS `say`.

## Installation

Claude Code scans `~/.claude/commands/` for `.md` files and turns each one into a slash command. Clone the repo somewhere outside `~/.claude/commands` and symlink the command files, so `git pull` updates them in place:

```bash
git clone https://github.com/bgbg/claude-shipyard.git ~/src/claude-shipyard

# Link all commands (skip README/CONTRIBUTING — those aren't commands)
mkdir -p ~/.claude/commands
for f in ~/src/claude-shipyard/*.md; do
  case "$(basename "$f")" in README.md|CONTRIBUTING.md) continue;; esac
  ln -sf "$f" ~/.claude/commands/
done

# Or pick the ones you want
ln -sf ~/src/claude-shipyard/git-pre-pr.md ~/.claude/commands/
```

When a command is removed from the repo, its link dangles: delete it from `~/.claude/commands/`. Copy the files instead of linking if you want to pin a version.

> **Heads up:** if you clone the repo directly *into* `~/.claude/commands/`, the harness will pick up `README.md` and `CONTRIBUTING.md` as bogus `/README` and `/CONTRIBUTING` slash commands.

Restart Claude Code and the commands appear as `/git-pre-pr`, `/issues-run`, etc.

## Design notes

- **Commands compose.** Big commands like `/issues-run` and `/milestone-run` are thin orchestrators — they delegate to the smaller commands. If you fix a bug in `/git-pre-pr`, every workflow benefits.
- **Worktrees by default.** Long-running work happens in `.trees/<branch-slug>` (the branch name with `/` replaced by `-`) so the user's main checkout is never disturbed.
- **The base branch travels explicitly**: as `--base <branch>` between commands and as the `Base:` line of each plan, so milestone integration branches (or any non-`main` base) are honored end-to-end.
- **Humans in the loop.** Commands `/say` when they need attention. Each Open Question in a plan comes with options and a recommended one; if you leave it unanswered, the recommended option is taken and printed, never chosen silently. Nothing merges into the default branch unattended.
- **Hard rules live in hooks, not prose.** "Never force-push" and "never `--no-verify`" used to be sentences in these files; they are now a `PreToolUse` hook on `Bash` in the author's settings, because a hook holds in every permission mode and a sentence does not. Prompt text here is guidance.
- **Bias for `gh`.** `gh` over the GitHub REST API; assume auth is configured.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs welcome — especially for commands that generalize well across projects.

## License

[MIT](LICENSE).
