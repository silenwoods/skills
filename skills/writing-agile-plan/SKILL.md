---
name: writing-agile-plan
description: Use when a product requirement or feature scope must be converted into an agile sprint plan with logically ordered user stories and one markdown file per sprint before implementation starts
---

# Writing Agile Plan

## Overview

Create an execution-ready agile delivery plan from requirements. Plan in sprints, break work into user stories, and assign stories to sprints in dependency-first order.

Assume the implementer has near-zero context on the codebase and business domain. Every sprint file must be self-contained, testable, and reviewable.
Assume the implementer is technically capable, but may not design strong tests without explicit guidance.
Use progressive precision: story-level planning captures business intent and impacted areas; task-level planning captures exact implementation and verification details.
When extending an initiative that already has sprint files, always continue numbering from existing maximum sprint, story, and task IDs in the same directory.

**Announce at start:** "I'm using the writing-agile-plan skill to create a sprint-based agile plan."

**Required resource (primary):** `resources/user-story-template.md`

When writing user stories, always read the primary template first.

## Execution Standards

- DRY: avoid duplicated logic and duplicated requirements.
- YAGNI: plan only what is needed for the target release.
- Risk-based TDD: high-risk or complex tasks should default to TDD.
- Frequent commits: define commit checkpoints at meaningful task boundaries.
- Bite-sized delivery: each task should be independently implementable and verifiable in a short cycle.

## Planning Principles

- Value first: prioritize highest business value and risk reduction early.
- Dependency first: foundational or enabling stories must precede dependent stories.
- Vertical slicing: prefer end-to-end value slices over pure technical layering.
- Capacity realism: assign work by actual sprint capacity, not ideal velocity.
- Definition of Ready: story has clear scope, estimate, acceptance criteria, and dependencies.
- Definition of Done: code, tests, docs, and acceptance evidence are complete.

## Numbering Continuity (Hard Constraint)

- If previous sprints already exist for the same initiative, new sprint files MUST be added in that same initiative directory.
- Sprint numbering MUST continue from the current maximum sprint number. Never restart from `sprint-01.md`.
- User story numbering MUST continue from the current maximum `US-XX` across existing sprint files. Never restart from `US-01`.
- Task prefix `XX` in `TASK-XX.Y` is always derived from the owning `US-XX`; it is not an independently managed counter. Scan existing `TASK-XX.*` prefixes only to validate baseline consistency (they must match their owning `US-XX`).
- For each new story, task IDs MUST use the same prefix as the story ID and start from `.1` (for example `US-08` -> `TASK-08.1`, `TASK-08.2`).
- Historical baseline MUST be internally consistent before appending:
  - No duplicated sprint IDs, user story definition IDs (`US-XX`), or task definition IDs (`TASK-XX.Y`).
  - Existing task definition IDs `TASK-XX.*` prefixes match their owning story definition ID `US-XX`.
  - Duplicate references in dependency notes, risk sections, or examples are allowed; uniqueness checks apply to definition lines only.

No exceptions:
- Do not create a new date directory for an existing initiative just to restart numbering.
- Do not reset sprint, US, or TASK IDs in follow-up planning rounds.
- Do not reuse historical IDs unless the previous file was explicitly removed and renumbering was requested.
- Do not silently renumber historical files to "make it fit"; report inconsistency and ask for explicit migration direction.

## Planning Fidelity by Level

- User Story level:
  - Must include value, acceptance criteria, dependencies, and impacted modules/services.
  - May include candidate file paths when confidence is high.
  - Does not require exact file paths in early decomposition.

- TASK level:
  - Must include exact file paths before implementation starts.
  - Must include verification commands and expected results.
  - If exact paths are unknown, create a Spike task first, then refine implementation tasks.

## Workflow

1. Discover continuity baseline
- Determine the initiative plan directory under `docs/agile-plans/`.
- Locate candidate directories for the same initiative first; if one already has sprint files, reuse that directory.
- If multiple candidate directories have sprint files, do not guess. Ask which directory is authoritative before continuing.
- Parse existing `sprint-*.md` files only to find:
  - Highest sprint number from `sprint-XX.md`
  - Highest user story number from story definition headings (`### [ ] US-XX ...` or `### [x] US-XX ...`)
  - All task definition IDs from checklist lines (`- [ ] TASK-XX.Y ...` or `- [x] TASK-XX.Y ...`) for consistency validation only; task prefix is derived from US, not independently managed
- Validate baseline consistency:
  - No duplicate sprint IDs, story definition IDs (`US-XX`), or task definition IDs (`TASK-XX.Y`)
  - Every task definition ID `TASK-XX.*` prefix matches its owning story definition ID `US-XX`
- If baseline is inconsistent, stop and report concrete conflicts instead of generating new IDs.
- Set next sprint ID and next story ID from those maxima (`+1`).
- Derive each new task prefix directly from its story ID (`US-XX` -> `TASK-XX.*`), with suffix starting at `.1`.
- Only when no prior sprint files exist, initialize from `sprint-01`, `US-01`, and `TASK-01.*`.

2. Clarify scope
- Summarize goal, constraints, non-goals, and release objective.
- List assumptions and unresolved questions.

3. Build backlog as user stories
- Decompose requirements into small, testable user stories.
- Every story MUST follow `resources/user-story-template.md`.
- Use unique IDs that continue from the discovered baseline, such as `US-07`, `US-08`.
- Write acceptance criteria in Given/When/Then format.
- Split each story into independently verifiable tasks with clear DoD.
- For each story `US-XX`, use matching task prefix `TASK-XX.1`, `TASK-XX.2`, etc.
- At this stage, record impacted modules and optional candidate paths; do not force exact file paths yet.

4. Sequence stories logically
- Build a dependency map (blocking and blocked stories).
- Order with this rule: dependencies first, then risk reduction, then business value.
- Mark stories that can run in parallel.

5. Plan sprints
- Allocate stories to the next sprint range from the discovered baseline (for example Sprint 04..N), based on priority and capacity.
- Keep each sprint goal coherent and demoable.
- Place integration and high-risk stories early for feedback.

6. Produce output files
- Create one markdown file per sprint.
- New initiative (no prior sprints):
  - `docs/agile-plans/YYYY-MM-DD-<initiative>/sprint-01.md`
  - `docs/agile-plans/YYYY-MM-DD-<initiative>/sprint-02.md`
  - Continue sequentially for all sprints.
- Existing initiative (prior sprints present):
  - Reuse the existing initiative directory.
  - Start from next sprint number (for example `sprint-05.md`) and continue sequentially.
- Do not place multiple sprints in a single markdown file.

## Sprint File Requirements

Each sprint file must include:
- Sprint Goal
- Sprint Window and Capacity Assumptions
- Committed User Stories (full content using `resources/user-story-template.md`)
- Story Dependency Notes
- Test and Acceptance Plan
- Risks and Mitigations
- Sprint Exit Criteria

For each task in each user story, include:
- Exact file paths to create/modify/test
- Implementation scope (what is in/out)
- Verification command(s)
- Expected verification result (PASS/FAIL condition or observable output)
- Commit checkpoint guidance (suggested commit boundary and message style)
- If exact file paths are not yet known, include a Spike task that resolves target files and updates downstream tasks.

## Example Output

Reference implementation:
- `examples/2026-02-06-checkout-notifications/sprint-01.md`
- `examples/2026-02-06-checkout-notifications/sprint-02.md`
- `examples/2026-02-06-checkout-notifications/README.md`

## Quality Checks Before Handoff

- Every sprint has its own `.md` file.
- Existing initiatives reuse the same directory and append new sprint files there.
- Every user story follows `resources/user-story-template.md` exactly.
- Sprint IDs and story definition IDs (`US-XX`) are strictly increasing from historical maxima, with no resets or duplicate definitions.
- For each story, task definition IDs use matching prefix `TASK-XX.*` where `XX` equals story ID `US-XX`.
- For each story, task suffix numbering starts at `.1` and increments without duplicates.
- Story order is dependency-correct and sprint allocation is capacity-realistic.
- Every sprint has clear, testable outcomes.
- Every task has exact files, verification commands, and expected results, or is explicitly a Spike task for path discovery.

## Handoff Summary

After generating sprint files, report:
- Number of sprints
- Story count per sprint
- ID baseline used (starting sprint number, starting `US-XX`, starting `TASK-XX.*` prefix)
- Reused initiative directory path (or explicit new directory rationale if no prior sprints existed)
- Major dependencies and risks
- Recommended kickoff focus for the first newly planned sprint
