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

1. Clarify scope
- Summarize goal, constraints, non-goals, and release objective.
- List assumptions and unresolved questions.

2. Build backlog as user stories
- Decompose requirements into small, testable user stories.
- Every story MUST follow `resources/user-story-template.md`.
- Use unique IDs such as `US-01`, `US-02`.
- Write acceptance criteria in Given/When/Then format.
- Split each story into independently verifiable tasks with clear DoD.
- At this stage, record impacted modules and optional candidate paths; do not force exact file paths yet.

3. Sequence stories logically
- Build a dependency map (blocking and blocked stories).
- Order with this rule: dependencies first, then risk reduction, then business value.
- Mark stories that can run in parallel.

4. Plan sprints
- Allocate stories to Sprint 1..N based on priority and capacity.
- Keep each sprint goal coherent and demoable.
- Place integration and high-risk stories early for feedback.

5. Produce output files
- Create one markdown file per sprint:
  - `docs/agile-plans/YYYY-MM-DD-<initiative>/sprint-01.md`
  - `docs/agile-plans/YYYY-MM-DD-<initiative>/sprint-02.md`
  - Continue sequentially for all sprints.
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
- Every user story follows `resources/user-story-template.md` exactly.
- Story order is dependency-correct and sprint allocation is capacity-realistic.
- Every sprint has clear, testable outcomes.
- Every task has exact files, verification commands, and expected results, or is explicitly a Spike task for path discovery.

## Handoff Summary

After generating sprint files, report:
- Number of sprints
- Story count per sprint
- Major dependencies and risks
- Recommended Sprint 1 kickoff focus
