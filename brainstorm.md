---
description: Iterative brainstorm for large milestones, features, or architectural decisions. Produces both a design document (the *why*) and a verifiable spec (the testable *what*). Use when user wants to brainstorm, design a milestone, or explore a large-scope idea through guided conversation.
argument-hint: '[idea]'
---

# Brainstorm

Guide the user through an iterative ideation session for a large milestone, feature, or architectural decision. Act as a senior developer/architect — proactive, opinionated when it adds value, never argumentative. The goal is a fast, meaningful conversation that converges on a well-defined design *and a verifiable spec*.

## Clarity score

- **What it is.** An integer from 0 to 99 representing how completely the work, as currently scoped, is specified in testable terms. It measures the state of the spec, not progress through the conversation or the number of questions asked.
- **Print it** as `**Clarity: N/100**` before every question you ask, the first one included.
- **Recompute it from scratch each time; never increment the previous value.** A lower score than last time is a correct result, not a setback. It drops when scope grows, an answer contradicts an earlier one, a fact you looked up invalidates something already settled, or the user rejects an assumption. When it drops, say why in one line.
- **Below 90:** the share of known requirements for which you can already write a falsifiable acceptance criterion and its verification method, scaled to 0–89.
- **90–99:** every known requirement is testable and the gap sweep has been run; what remains is the assumptions ledger and the minor points the sweep surfaced. It rises as those are settled, and reaches 99 when you have nothing left to ask.

## Behavior

### Phase 1: Ideation (read-only)

1. **Receive initial description**
   - Accept the user's initial idea from `$ARGUMENTS` or from conversation context.
   - If no description provided, ask for one.

2. **Anchor with "why"**
   - The first question establishes the motivation and goals behind the idea.
   - **Ask a follow-up "why" when the answer names a solution or a task, not an outcome** ("we need a cache" is a solution; "pages load in under a second" is an outcome).
   - **Stop when** you could tell from the answer whether the finished work succeeded, or when another "why" would not change the design. That is usually one or two follow-ups; this is not a five-whys drill.
   - If the user has several goals, take them one question at a time.

3. **Iterative clarification loop**
   - Ask ONE question at a time (small, closely related compound questions are acceptable — never disguise multiple large questions as one).
   - Target the largest remaining gap in understanding. Dimensions to cover: goals, scope, constraints, users/audience, technical approach, data model, dependencies, risks, rollout.
   - A dimension is only "covered" when you could write a falsifiable acceptance criterion for it. If you can't yet state the test, that gap is your next question. This is the forcing function — an underspecified requirement is one you can't write a check for.
   - **Facts are your job, decisions are the user's.** Never ask the user something you can look up. Read relevant codebase files, check CLAUDE.md and other relevant documentation, explore architecture, search the web — then ask an informed question and propose concrete ideas, grounded in the actual project.
   - **Assumptions.** When you notice you are assuming a decision the user has not made: if being wrong would change the design or an acceptance criterion, ask it as the next question. Otherwise add it to a running assumptions ledger.
   - Propose ideas and directions for the user to react to when it adds value. Act as a collaborator, not an interviewer. Use the "why" as your guide: propose ideas that serve the user's goals, and say which goal or constraint each one serves.
   - **Offer options.** Every question offers 2–3 concrete options (A/B/C). Each option states its pros, its cons and its consequences (what it commits to or rules out later) — never a bare label. Mark the recommended one and say which goal or constraint makes it the best fit. The user decides: they can answer with a letter, or see from the options that something is off.
   - **When the user asks a question, only answer it.** Do not add the next question or a clarity score to that answer. Resume asking only after the user settles the point or says to continue.
   - **Do NOT modify any files during this phase.** Read-only access to codebase and web.

4. **Termination conditions**
   - **Gap sweep when the score crosses 90.** Each time the score would reach 90 or more, before printing it, review the whole conversation for what was not discussed: unknown unknowns, stakeholders, failure modes, dependencies, and dimensions from step 3 that were never covered. Show the list. Then recompute the score: real gaps are untestable requirements, so they put it back below 90. Ask about the most important one. If the sweep finds no real gaps, print the score and carry on. The sweep runs again the next time the score crosses 90.
   - **Assumptions review, in the same sweep.** Show the assumptions ledger. Each assumption the user rejects becomes a normal question. By this point every checkable fact must be verified — do not carry a "not verified" list into Phase 2.
   - **Score reaches 99**: Say "I have all the information I need. Is there anything else you want to add?" Then proceed to Phase 2 after user confirms.
   - **User says stop/enough/go ahead**: Proceed to Phase 2 immediately.
   - No limit on number of questions.

### Phase 2: Output

5. **Generate design document + spec**
   - Produce a single output with two clearly-labeled parts. Division of labor: the **design** is the source of truth for *why* (the direction a human signs off on); the **spec** is the source of truth for *correct* (the verifiable contract `/milestone-run` later checks against). Do not restate requirements in both — they will drift. Put rationale in the design; put testable requirements only in the spec.

   **Part A — Design** (adapt sections as needed — not all are required):
     - **Title**: One-line goal statement
     - **Motivation**: Why this work matters
     - **Key Decisions**: Summary of decisions made during brainstorm, formatted as "We decided X because Y"
     - **Scope**: What's included and what's explicitly excluded
     - **Design**: Technical approach, architecture, data model, components
     - **Steps / Work Breakdown**: Numbered, outcome-focused steps suitable for breaking into GitHub issues
     - **Dependencies**: External dependencies, services, libraries
     - **Risks & Mitigations**: Top risks with practical mitigations
     - Omit sections that don't apply. Add sections if the topic demands it.

   **Part B — Spec** (the verifiable contract — required):
     - **Requirements**: testable statements, preferably Given/When/Then.
     - **Acceptance criteria**: a checklist where every item names its verification method (test, command, `/run` steps, or manual check). These compile 1:1 into per-issue acceptance criteria in `/milestone-plan`.
     - **Invariants**: properties that must always hold. Flag any that could be mechanically enforced — these are the candidates for `/update-config` hooks (the environment layer).
     - **Non-goals**: explicitly out of scope.
     - **Interfaces / contracts**: APIs, data shapes, schemas (where relevant).
     - **Edge cases & error behavior**: what happens on bad input, failure, or limits.
     - **Assumptions**: the ledger from Phase 1 — decisions taken without an explicit answer from the user.
     - **Open questions blocking speccing**: any requirement you could not make testable. Only undecided decisions and things unknowable now belong here, never a fact you could have checked. If this list is non-empty, the spec is not done — surface it prominently.
   - **Proportionality**: scale the spec to the work. A medium feature may need only a half-page of acceptance criteria + invariants + non-goals; a large milestone needs the full structure. The bar is *every requirement testable*, not *maximum length*.

6. **Output destination**
   - Ask the user: output in chat or write to file?
   - Default file path if user wants a file: `brainstorm_<topic-slug>.md` in project root.
   - Topic slug: kebab-case, ASCII, max 48 chars, derived from the title.

## Constraints
- **One question at a time**: Never present a list of questions, and never batch them.
- **Object and commit**: If you think the user's decision is wrong, say so once: name the concrete consequence you expect and what you would do instead. If the user holds, commit fully — do not raise it again, hedge, or design around it. Record the objection under Risks & Mitigations in the design.

## Style
- Expert audience: crisp, skimmable
- Bullet lists over paragraphs in the final output
- Backticks for code elements: `file.py`, `function()`, `ClassName`
- No time estimates or emojis
- Conversational tone during Phase 1, structured document in Phase 2
