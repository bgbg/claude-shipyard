---
description: Review a plan the user edited, resolving contradictions and checking completeness and coherence. Use when the user says they changed a plan or answered its open questions.
argument-hint: '[<issue|plan-file>] [--proceed]'
---

# Plan Updated

The user edited a plan. Make it coherent again and say whether it is ready to implement.

## Behavior

1) Find the plan
   - From the argument (see Arguments). For an issue, use the local `todo__<issue-number>.md` if it exists, otherwise the newest plan comment on the issue.
   - No argument: the `todo__*.md` file modified in the last 24 hours. If there are several, pick from the conversation and confirm the choice with the user.

2) Reconcile
   - The user's edits take precedence. Where the intent is clear, update the parts that contradict them (Assumptions, Approach, Steps, Acceptance Criteria) without asking.
   - An open question is answered when the user wrote a choice or deleted options until one remains.
   - An open question that still has several options: take the one marked recommended and print one line with the choice assumed. If none is marked, ask.
   - Every choice, written or assumed, must show in the Approach and Steps.
   - Every acceptance criterion must still be falsifiable and name its verification method after the edits.
   - Where an edit is ambiguous or two edits contradict each other, show the lines and ask. Do not proceed until resolved.
   - Flag only what could cause implementation problems. Keep rewording to what the reconciliation needs.

3) Confirm readiness
   - **Ready**: summarize the key changes in 2–3 bullets. With `--proceed`, run `/plan-ok`; otherwise state "Run `/plan-ok` to begin."
   - **Problems remain**: list them by severity (Critical/Major/Minor) with location, description and suggested fix. Do not run `/plan-ok` while any remain, even with `--proceed`.

## Arguments (from $ARGUMENTS)
- `<argument>`: a number is an issue, a `github.com` URL is an issue, anything else is a plan file path. `--file <path>` and `--issue <number|url>` say it explicitly.
- `--proceed`: Run `/plan-ok` when the plan is ready (default: off).
