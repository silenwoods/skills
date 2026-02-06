---
name: writing-agile-plan
description: Use when a product requirement or feature scope must be converted into an agile sprint plan with logically ordered user stories and one markdown file per sprint before implementation starts
---

# Writing Agile Plan

## Overview

Create an execution-ready agile delivery plan from requirements. Plan in sprints, break work into user stories, and assign stories to sprints in dependency-first order.

Assume the implementer has limited context. Every sprint file must be self-contained, testable, and reviewable.

**Announce at start:** "I'm using the writing-agile-plan skill to create a sprint-based agile plan."

**Required resource (primary):** `writing-agile-plan/resources/user-story-template.md`
**Fallback resource (repo-level):** `docs/user-story-template.md`

When writing user stories, always read the primary template first.

## Planning Principles

- Value first: prioritize highest business value and risk reduction early.
- Dependency first: foundational or enabling stories must precede dependent stories.
- Vertical slicing: prefer end-to-end value slices over pure technical layering.
- Capacity realism: assign work by actual sprint capacity, not ideal velocity.
- Definition of Ready: story has clear scope, estimate, acceptance criteria, and dependencies.
- Definition of Done: code, tests, docs, and acceptance evidence are complete.

## Workflow

1. Clarify scope
- Summarize goal, constraints, non-goals, and release objective.
- List assumptions and unresolved questions.

2. Build backlog as user stories
- Decompose requirements into small, testable user stories.
- Every story MUST follow `writing-agile-plan/resources/user-story-template.md`.
- Use unique IDs such as `US-01`, `US-02`.
- Write acceptance criteria in Given/When/Then format.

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
- Committed User Stories (full content using `writing-agile-plan/resources/user-story-template.md`)
- Story Dependency Notes
- Test and Acceptance Plan
- Risks and Mitigations
- Sprint Exit Criteria

## Example Output

Reference implementation:
- `writing-agile-plan/examples/2026-02-06-checkout-notifications/sprint-01.md`
- `writing-agile-plan/examples/2026-02-06-checkout-notifications/sprint-02.md`
- `writing-agile-plan/examples/2026-02-06-checkout-notifications/README.md`

## Quality Checks Before Handoff

- Every sprint has its own `.md` file.
- Every user story follows `writing-agile-plan/resources/user-story-template.md` exactly.
- Story order is dependency-correct and sprint allocation is capacity-realistic.
- Every sprint has clear, testable outcomes.

## Handoff Summary

After generating sprint files, report:
- Number of sprints
- Story count per sprint
- Major dependencies and risks
- Recommended Sprint 1 kickoff focus
