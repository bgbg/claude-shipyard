---
description: Create a GitHub milestone with issues from a brainstorm or design document. Use when user wants to break down a design into a milestone with trackable issues, or when brainstorm ends and user wants to proceed.
argument-hint: '[--file <path> | <text>]'
---

# Milestone Plan

Take a design document (from `/brainstorm`, a markdown file, or free-form description) and create a GitHub milestone with well-scoped issues, execution order, and dependency tracking.

## Behavior

### Phase 1: Ingest Design

1. **Determine input**: `--file <path>` for markdown file, `<text>` for free-form, or auto-detect from brainstorm session. Accept any markdown file.
2. **Analyze design, spec, and codebase** — Read the design document and its Spec section (acceptance criteria, invariants, non-goals), CLAUDE.md, and relevant code. Verify any referenced existing code is accurate. The spec's acceptance criteria are the master list that issue criteria must fully cover. If the spec lists **Open questions blocking speccing**, the spec is not done: stop and resolve them with the user before decomposing.

### Phase 2: Break Down into Issues

3. **Decompose into issues** — Each issue should be sized for a single PR (bot-reviewed, so can be meatier than human-atomic). Balance granularity vs chunk size. Each issue needs:
   - Clear title, description with context/scope
   - **Acceptance criteria** carried down from the design's Spec: each issue gets the slice of the spec's acceptance criteria it owns, copied as a checklist where every item names its verification method (test/command/`/run`/manual check). Every spec criterion must land in exactly one issue — if a criterion maps to no issue the decomposition is incomplete; if an issue has no criteria it is underspecified. If the input is a free-form description with no spec, write the criteria here before creating the issue.
   - **Invariants** from the spec the issue must preserve (note any that are hook candidates).
   - **Assumptions** from the spec that bear on the issue, so `/make-plan` does not re-ask or contradict them.
   - Dependencies on other issues (`Blocked by #N` / `Depends on #N`)
   - `blocked:user-action` label if requiring user action (API keys, manual setup, etc.)

4. **Determine execution order** — Group into waves (max 3 parallel per wave). Schedule `blocked:user-action` issues early so user has time to resolve them.

5. **Present plan to user** — Show waves, dependencies, blocked issues. Get confirmation before creating anything.

### Phase 3: Create on GitHub

6. **Create milestone**: `gh api repos/{owner}/{repo}/milestones -f title="<title>" -f description="<description>"`. Capture the milestone number for the next step.
7. **Create integration branch and worktree** — All milestone PRs target this branch instead of `main`, so partial milestone work cannot land on `main` until the milestone closes. The branch must always live in a dedicated worktree so the project's main directory is never touched by milestone operations. `main` here and below means the repo default branch (`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`).
   - Derive slug from milestone title: lowercase, ASCII, hyphenate, strip non-alphanumerics, cap at 40 characters, trim trailing hyphens.
   - Branch name: `milestone/<milestone-number>-<slug>`.
   - Worktree path: `.trees/milestone-<milestone-number>-<slug>`.
   - Create branch and worktree off `main`, then push:
     - `git fetch origin main`
     - `git worktree add .trees/milestone-<milestone-number>-<slug> -b <branch-name> origin/main`
     - `git -C .trees/milestone-<milestone-number>-<slug> push -u origin <branch-name>`
   - Keep the chain's local files out of git: make sure `.trees/` and `todo__*.md` are listed in `$(git rev-parse --git-common-dir)/info/exclude`, and append the lines that are missing. The file is local, so nothing is committed.
   - **If the branch already exists** (locally or remotely): do NOT abort. Check whether a worktree exists for it via `git worktree list`. If a worktree exists, reuse it. If not, create one at the canonical path: `git worktree add .trees/milestone-<milestone-number>-<slug> <branch-name>`. Then continue.
8. **Create issues** — Create dependency-free issues first so dependents can reference their numbers. Assign to milestone, add labels.
9. **Post execution plan comment** on milestone using this format (parseable by `/milestone-run`):
   ```markdown
   ## Execution Plan
   Integration branch: `milestone/<number>-<slug>`
   Integration worktree: `.trees/milestone-<number>-<slug>`
   ### Wave 1
   - #<number> — <title>
   ### Wave 2
   - #<number> — <title> (depends on #<dep1>, #<dep2>)
   ### Blocked: User Action Required
   - #<number> — <title>: <what user needs to do>
   ```
   The `Integration branch:` and `Integration worktree:` lines are required — `/milestone-run` parses them to know what branch to fork issue branches from, where to run merges, and what to merge issue PRs into.
10. **Choose plan-generation mode** — Ask the user, in plain chat (not the question UI): generate all issue plans now (**upfront**) or defer each plan to `/milestone-run`, which generates it right before implementing the issue (**lazy**)? **Default: lazy.** Trade-off: upfront lets you review every plan and catch cross-issue conflicts before any work starts; lazy generates each plan against the current integration HEAD (so later-wave plans reflect earlier waves' merged work) and avoids effort on plans for issues that may be skipped or blocked.
    - **Lazy (default)** — Generate nothing now. `/milestone-run` creates each `todo__<issue-number>.md` inside that issue's sub-agent at pre-start, with `--base <integration-branch>`. State in the output that plans are deferred.
    - **Upfront** — Generate a plan for each issue, but **delegate each `/make-plan --from-issue <number> --base <integration-branch>` to its own sub-agent** so the codebase reads land in the sub-agent's context, not this planning session's. Each sub-agent returns only the created `todo__<issue-number>.md` filename and a one-line summary. The `--base` flag is critical: each issue's worktree must fork from the integration branch, not `main`, and `Base: <integration-branch>` is recorded in each plan's Branch Strategy section. Print the list of generated files so the user can review them.
11. **Output** — Print milestone URL, integration branch name and URL, integration worktree path, issue URLs, execution order, the plan-generation mode (upfront/lazy), and the todo file list (or "deferred to `/milestone-run`" if lazy). Ask if user wants to run `/milestone-run`.

## Arguments (from $ARGUMENTS)
- `--file <path>`: Path to design/brainstorm markdown file
- `<text>`: Free-form design description
- No arguments: auto-detect from brainstorm session or ask user

## Constraints
- Dependencies must be explicit in issue bodies.
- No emojis, no time estimates. Backticks for code elements.
- Issue titles: descriptive, no "Step N:" prefixes. Bodies: concise, with acceptance criteria as a checklist where each item states how it is verified.
