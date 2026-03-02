---
name: writing-test-cases
description: Use when markdown test cases must be created, reviewed, or updated in module-oriented directories with complete user-story requirement coverage and delta reconciliation when new stories change existing behavior
---

# Writing Test Cases

## Overview

Module-oriented test case governance for agile delivery.
Tests describe current system behavior; stories describe requirement history; Git preserves historical versions.

Normative rules live in one place: `references/test-case-arrange.md`.
If this file conflicts with that reference, follow `references/test-case-arrange.md`.

**Announce at start:** "I'm using the writing-test-cases skill to produce module-oriented markdown test cases."

## When to Use

- Writing new test cases for a user story or feature requirement
- Reviewing existing test cases against source requirements
- Generating module execution checklists for regression runs
- Updating test artifacts after behavior/rule changes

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
- Impacted source stories (new + old stories when behavior changed)

## Required Working Artifacts

Create/update these two working artifacts for every impacted story:

1. Requirement Unit Inventory (all verifiable units):
- Columns: `Story`, `Requirement ID`, `Type (AC/BR/EX/NFR)`, `Requirement Text`.
- Requirement units are atomic and testable.

2. Story Delta Reconciliation Table:
- Columns: `Requirement Unit`, `Delta (added/changed/removed/unchanged)`, `TC Decision (create/update/keep/deprecate/archive)`, `Owner TC ID`.
- Run this before creating any new TC files.

## Trigger Format

```text
write test cases for <US-xx|feature-name> from <path/to/source.md>
review test cases <path/to/tests/<feature>/<module>/TC-*.md> against <path/to/source.md>
generate execution checklist for <feature-name> from <path/to/tests/<feature>>
reconcile story delta for <US-new> against <US-old> in <path/to/tests/<feature>/<module>>
```

## Bootstrapping (Greenfield)

If no test artifacts exist yet, see `references/test-case-arrange.md` §20 for setup steps.
Minimal requirement: create `tests/<feature>/<module>/` and write TC files. Governance artifacts (traceability matrix, suites, EXEC checklists) can be added later as the project grows — see §19 for guidance on required vs optional artifacts.

## Generation Workflow

1. Read the required resources listed above.
2. Determine target feature and module path using `references/test-case-arrange.md` module ownership rules.
3. **Extract all verifiable requirement units** (`AC/BR/EX/NFR`) into a Requirement Unit Inventory.
4. **Find existing TCs** in the impacted module path (`tests/<feature>/<module>/`) and adjacent module paths when contracts overlap.
5. Build Story Delta Reconciliation (`added / changed / removed / unchanged`) per requirement unit.
6. Apply `delta-first` reconciliation on existing active TCs:
   - Behavior changed, same primary contract → **update existing TC** (keep `test_id`) and add `superseded_by` on old mapping.
   - Behavior removed → **deprecate/archive** TC and remove from blocking suites.
7. After step 6, create new TC files only for truly uncovered `added` requirements.
8. If one changed requirement now represents multiple independent contracts, split into multiple TC files (`one file -> one primary contract`).
9. Apply test design techniques (EP/BVA + negative paths; decision table/state transition when needed).
10. **Verify requirement coverage completeness**:
    - Every requirement unit is one of `Covered`, `Superseded`, `Removed`, or approved unexpired `Accepted Gap`.
    - No active TC still asserts superseded behavior.
    - Every `Accepted Gap` includes waiver ticket, owner, and expiry date.
11. Update traceability (when governance artifacts are maintained):
    - Story `Test Changes` section (`Added/Modified/Removed`).
    - `governance/traceability-matrix.md` §11a and §11b.
12. Update suite indexes and EXEC checklist as needed.

## Review Workflow

1. Validate file location and naming (`tests/<feature>/<module>/TC-*.md`; legacy flat files must migrate when touched).
2. Check compliance against `references/test-case-arrange.md` and `assets/templates/test-case-template.md`.
3. `delta-first` audit: confirm changed/removed requirements were reconciled on existing active TCs before adding new TCs.
4. **One-file-one-contract audit**: each TC has exactly one `primary_cover` and does not mix unrelated contracts.
5. **Requirement coverage audit**: for each impacted story, verify every requirement unit (`AC/BR/EX/NFR`) is `Covered`, `Superseded`, `Removed`, or approved unexpired `Accepted Gap`.
6. Verify requirement-inventory completeness: no missing requirement units from story text, no duplicate IDs with conflicting meaning.
7. Verify `covers` metadata consistency — no fabricated requirement links, no orphan TCs.
8. Change-impact audit: when new story changes old behavior, verify old behavior is not still asserted by active tests.
9. Accepted-gap audit: each `Accepted Gap` has explicit waiver + owner + expiry and is not expired.
10. Check test design depth: are equivalence classes, boundaries, and negative paths covered for high-risk requirements?
11. Report findings by severity:
   - `Critical`: uncovered requirement units, fabricated mapping, contradictory contracts, wrong domain placement, stale obsolete behavior still `active`.
   - `Major`: metadata gaps, shallow high-risk coverage, weak traceability links, ambiguous expected results, multi-contract TC files.
   - `Minor`: readability/style issues.

## Quality Gates

Per `references/test-case-arrange.md` DoR (§13) and DoD (§14). Key gates:
- Canonical TC files exist under `tests/<feature>/<module>/` with complete metadata.
- Every TC has one valid `primary_cover`; `test_id` and filename are consistent.
- Impacted requirement units (`AC/BR/EX/NFR`) are `Covered`, `Superseded`, `Removed`, or approved unexpired `Accepted Gap`.
- No active TC asserts superseded behavior.
- No active TC contains expired `Accepted Gap`.
- Expected results are objective and observable.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Adding new TCs without checking existing ones | Delta analysis runs first — classify requirements before creating files |
| Updated TC still asserts old behavior | Verify Objective + Test Data + Expected Result all match current story |
| Old TC stays active after behavior moved to new story | Keep same `test_id` for same contract; deprecate only when contract is removed |
| Vague expected results ("system behaves normally") | Use objective, observable assertions ("returns HTTP 400 with error code E001") |
| One test covering multiple unrelated behaviors | Split files; one primary contract per TC file |
| Storing tests in sprint folders | Always use `tests/<feature>/<module>/` as canonical location |
| Declaring `Accepted Gap` without expiry/waiver | Add waiver ticket + owner + expiry, and track expiration |
| Adding TC file before story-delta reconciliation | Create Story Delta Reconciliation table first; then create/update/deprecate files |

## Handoff Summary

After generation/review, always report:
- Updated files by layer (`tests`, `stories`, `governance`, `suites`).
- `Added / Modified / Deprecated / Archived` counts.
- Requirement-unit coverage result (`Covered / Superseded / Removed / GAP / Accepted Gap`) for each impacted story.
- Story Delta Reconciliation summary (`added/changed/removed/unchanged` with TC decisions).
- Open assumptions/questions.
