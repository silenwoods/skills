---
name: writing-test-cases
description: Use when sprint or user-story test artifacts must be written/reviewed in markdown with AC traceability, risk-based priority, and standardized storage under a testcases directory
---

# Writing Test Cases

## Overview

Generate execution-ready test cases from a sprint file or a single user story using consistent quality gates: requirement traceability, risk-based priority, and measurable pass/fail criteria.

**Announce at start:** "I'm using the writing-test-cases skill to produce sprint/user-story test cases."

## When to Use

Use this skill when:
- A sprint file (for example `sprint-02.md`) must be converted into test cases.
- A specific user story (for example `US-25`) needs isolated test cases.
- The team needs a reviewable markdown test artifact before implementation or release.

Do not use this skill for:
- Exploratory-only sessions with no persistent artifact.
- Low-value throwaway prototypes.

## Required Inputs

Collect only what is needed:
- Sprint and user story docs under `docs/sprints/...`.
- Related acceptance criteria and constraints from `docs/requirements`, `docs/design`, `docs/design/specs`, and `docs/design/proto`.
- Environment notes (platforms, API endpoints, auth model, locales, device matrix if mobile).

If any critical input is missing, state assumptions explicitly in the output.

## Output Naming and Storage Rules

### File names
- Sprint-level file: `TC-sprint-xx.md` (example: `TC-sprint-02.md`).
- User-story-level file: `TC-US-xx.md` (example: `TC-US-25.md`).

### Mandatory storage directory
- Test case files MUST be stored in a `testcases/` subdirectory.
- If `testcases/` does not exist, create it before writing the file.

### Path mapping
- Source sprint file: `<source_dir>/sprint-xx.md`
  Output: `<source_dir>/testcases/TC-sprint-xx.md`
- Source user story file: `<source_dir>/US-xx.md`
  Output: `<source_dir>/testcases/TC-US-xx.md`
- User story defined inside sprint file: `<source_dir>/sprint-xx.md` + `US-xx`
  Output: `<source_dir>/testcases/TC-US-xx.md`

### ID normalization rules
- Sprint TC ID: `TC-SP<2-digit-sprint>-<TYPE>-<3-digit-seq>` (example: `TC-SP02-FUNC-001`).
- Story TC ID: `TC-US<story-number>-<TYPE>-<3-digit-seq>` (example: `TC-US25-NEG-003`).
- AC IDs should be stable and explicit (`AC-01`, `AC-02`, ...).
- Risk IDs should be stable (`R-01`, `R-02`, ...).
- Keep one TC ID format per file. Do not mix styles like `TC-US-25-*` and `TC-US25-*`.

## Risk Scoring Policy

Use a simple numeric policy unless the project already defines one:
- Impact: `1=Low`, `2=Medium`, `3=High`
- Likelihood: `1=Low`, `2=Medium`, `3=High`
- Risk score: `Impact x Likelihood` (`1..9`)
- Priority mapping:
  - `7-9 => P0`
  - `5-6 => P1`
  - `3-4 => P2`
  - `1-2 => P3`

If business priority intentionally overrides score mapping, record the rationale.

## Workflow

1. Scope and Traceability
- Map every acceptance criterion to at least one test case.
- Build a traceability table (`AC -> TC IDs`).

2. Risk-Based Prioritization
- Score each scenario by impact x likelihood.
- Assign priority (`P0`, `P1`, `P2`, `P3`).
- Ensure `P0/P1` cover critical path, auth/security, and data integrity.

3. Design Coverage
- Include positive, negative, boundary, error-handling, and recovery flows.
- Add non-functional coverage only when relevant: performance, security, compatibility, accessibility, localization.
- For mobile/client features, include offline/poor-network and app lifecycle transitions when applicable.

4. Write Cases with Templates
- Use `assets/templates/TC-sprint-template.md` for sprint scope.
- Use `assets/templates/TC-US-template.md` for single story scope.
- Keep steps atomic and expected results observable.
- Save output into the mandatory `testcases/` subdirectory.

5. Quality Gate Before Handoff
- Every AC is traced.
- Every test case has clear preconditions, data, and pass/fail oracle.
- Priority and type are assigned.
- Duplicate/overlapping cases are merged.
- Open questions and assumptions are listed.

## Test Case Design Rules

- Use deterministic wording. Avoid ambiguous verbs such as "works correctly".
- Expected results must be observable in UI/API/log/event/state.
- Prefer one assertion theme per case; split when a case becomes too broad.
- Keep IDs stable (`TC-US25-FUNC-001`, `TC-SP02-NEG-003`).
- Steps should be reproducible and concise (usually 3-8 steps per case).
- Preconditions should describe system state, not just "logged in".
- Mark automation candidates (`Yes/No`) with level (`API`, `Integration`, `E2E`, `Contract`).
- For negative/error cases, expected result must include both user-visible behavior and side-effect checks (for example, "request rejected and no data mutation").

## Definition of Done

This skill output is done only when:
- Required markdown file exists with the correct naming format.
- File path is under a `testcases/` subdirectory.
- Traceability matrix is complete.
- Critical path has `P0/P1` coverage.
- Risk table includes impact, likelihood, score, and priority.
- Risks, assumptions, and out-of-scope notes are documented.

## Resources

- Best-practice notes: `references/test-case-best-practices.md`
- Sprint template: `assets/templates/TC-sprint-template.md`
- Story template: `assets/templates/TC-US-template.md`
