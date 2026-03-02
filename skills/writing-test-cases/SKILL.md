---
name: writing-test-cases
description: Use when markdown test cases must be created, reviewed, or updated with module-oriented storage and user-story traceability
---

# Writing Test Cases

## Overview

Module-oriented test case governance for agile delivery.
Tests describe current system behavior; stories describe requirement history; Git preserves historical versions.

Normative rules live in one place: `references/test-case-arrange.md`.
If this file conflicts with that reference, follow `references/test-case-arrange.md`.

## When to Use

- Writing new test cases for a user story or feature requirement
- Reviewing existing test cases against source requirements
- Generating module execution checklists for regression runs
- Updating test artifacts after behavior/rule changes
- Sprint test planning: deciding what to test and at what level

## When NOT to Use

- Writing automated test code (unit tests, integration tests in code) — use IDE/TDD workflow
- Exploratory testing sessions — use session-based notes
- Performance/load test scripts — use tool-specific formats (JMeter, k6, etc.)
- Test cases that already exist and haven't changed — don't regenerate

## Required Inputs

Read these before any generation/review:
- Rule summary (single source of truth): `references/test-case-arrange.md`
- Test case template: `assets/templates/test-case-template.md`
- Module execution checklist template: `assets/templates/EXEC-module-template.md`

## Trigger Format

```text
write test cases for <US-xx|feature-name> from <path/to/source.md>
review test cases <path/to/tests/<feature>/TC-*.md> against <path/to/source.md>
generate execution checklist for <feature-name> from <path/to/tests/<feature>>
```

## Operating Rules

- Organize test assets by capability/domain, not by sprint folder.
- One `test_id` maps to one markdown file.
- One test file verifies one primary behavior contract (`one TC -> one primary requirement`).
- Run `delta-first` analysis before creating new TC files: reconcile changed/removed behavior on existing active TCs first.
- If the primary contract is unchanged but behavior changed, keep the same `test_id` and update that file.
- `Done` stories are historical records; do not rewrite old requirements.
- Story/sprint files are traceability links (`Added/Modified/Removed`), not full test-body storage.
- Keep lifecycle states explicit (`draft`, `active`, `deprecated`, `archived`).
- Coverage target is full story requirements (`AC/BR/EX/NFR`), not AC-only.
- New stories that change existing behavior must trigger delta analysis and TC updates before adding new files.
- Do not mix independent module contracts in one TC file; split by primary contract boundary.
- Enforce `Definition of Ready` and `Definition of Done` as defined in `references/test-case-arrange.md`.
- Apply risk-based test pyramid: prefer unit/integration for fast feedback, keep E2E focused on critical flows.
- Flaky tests are defects; quarantine and assign owner/date for stabilization.

## Generation Workflow

1. Read the required resources listed above.
2. Determine target feature/domain.
3. **Extract all verifiable requirement units** from the story (`AC/BR/EX/NFR`) as atomic items.
4. **Find existing TCs** in `tests/<feature>/` and traceability matrix §11a that already cover these requirement units.
5. Build story delta (`added / changed / removed / unchanged`) per requirement unit.
6. Apply `delta-first` reconciliation on existing active TCs:
   - Behavior changed, same primary contract → **update existing TC** (keep `test_id`) and add `superseded_by` on old mapping.
   - Behavior removed → **deprecate/archive** TC and remove from blocking suites.
7. After step 6, create new TC files only for truly uncovered `added` requirements.
8. If one changed requirement now represents multiple independent contracts, split into multiple TC files (`one file -> one primary contract`).
9. Apply test design techniques (EP/BVA + negative paths; decision table/state transition when needed).
10. **Verify requirement coverage completeness**:
   - Every requirement unit has at least one active TC or explicit `Superseded` status in matrix.
   - No active TC still asserts superseded behavior.
11. Update traceability:
   - Story `Test Changes` section (`Added/Modified/Removed`).
   - `governance/traceability-matrix.md` §11a (requirement coverage) and §11b (story change log).
12. Update suite indexes and EXEC checklist as needed.

## Review Workflow

1. Validate file location and naming (`tests/<feature>/TC-*.md`, suite/governance paths).
2. Check compliance against:
   - `references/test-case-arrange.md`
   - `assets/templates/test-case-template.md`
3. `delta-first` audit: confirm changed/removed requirements were reconciled on existing active TCs before adding new TCs.
4. **One-file-one-contract audit**: each TC has exactly one `primary_cover` and does not mix unrelated contracts.
5. **Requirement coverage audit**: for each impacted story, verify every requirement unit (`AC/BR/EX/NFR`) has at least one active covering TC or explicit `Superseded` status.
6. Verify `covers` metadata consistency — no fabricated requirement links, no orphan TCs.
7. Change-impact audit: when new story changes old behavior, verify old behavior is not still asserted by active tests.
8. Check test design depth: are equivalence classes, boundaries, and negative paths covered for high-risk requirements?
9. Report findings by severity:
   - `Critical`: uncovered requirement units, fabricated mapping, contradictory contracts, wrong domain placement, stale obsolete behavior still `active`.
   - `Major`: metadata gaps, shallow high-risk coverage, weak traceability links, ambiguous expected results, flaky/non-deterministic definitions, multi-contract TC files.
   - `Minor`: readability/style issues.

## Quality Gates

- Canonical test files exist under `tests/<feature>/`.
- `test_id` and filename are consistent and unique.
- Every TC has one valid `primary_cover`.
- Metadata is complete and lifecycle state is valid.
- Requirement links are explicit, non-fabricated, and point to valid story requirement units.
- Impacted story requirement units (`AC/BR/EX/NFR`) are fully covered or explicitly superseded.
- No unresolved `**GAP**` rows for impacted stories (or approved, unexpired accepted-gap waiver).
- Story change log + matrix + suites + module execution checklist are aligned.
- DoR/DoD checks are satisfied for changed tests.
- Expected results are objective and observable (no vague "works correctly").
- Test design techniques applied: equivalence partitioning, boundary values covered.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Only adding new TCs without checking existing ones | Delta analysis runs first — classify added/changed/removed/unchanged requirements |
| Updated TC still asserts old behavior | After modifying TC, verify Objective + Test Data + Expected Result all match current story |
| Changed behavior creates a new TC while old TC remains active | Keep same `test_id` for same contract; deprecate/split only when contract boundary changes |
| Old story's matrix row still shows "Covered" after behavior change | Mark as `Superseded by US-xxx` in §11a |
| Copying full test body into story files | Only put `Added/Modified/Removed` Test ID links in stories |
| Vague expected results ("system behaves normally") | Use objective, observable assertions ("returns HTTP 400 with error code E001") |
| One test covering multiple unrelated behaviors | Split files; keep one primary contract per TC file |
| Generating tests by gut feeling | Apply equivalence partitioning + boundary analysis systematically |
| Storing tests in sprint folders as current truth | Always use `tests/<feature>/` as canonical location |

## Handoff Summary

After generation/review, always report:
- Updated files by layer (`tests`, `stories`, `governance`, `suites`).
- `Added / Modified / Deprecated / Archived` counts.
- Requirement-unit coverage result (`Covered / Superseded / GAP/Accepted Gap`) for each impacted story.
- Coverage/suite impact summary.
- Open assumptions/questions.
