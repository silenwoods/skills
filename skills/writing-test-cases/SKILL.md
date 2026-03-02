---
name: writing-test-cases
description: Use when test cases must be created, reviewed, or maintained for sprint stories, features, or requirements in markdown format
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
- Story/sprint files are traceability links (`Added/Modified/Removed`), not full test-body storage.
- Keep lifecycle states explicit (`draft`, `active`, `deprecated`, `archived`).
- Enforce `Definition of Ready` and `Definition of Done` as defined in `references/test-case-arrange.md`.
- Apply risk-based test pyramid: prefer unit/integration for fast feedback, keep E2E focused on critical flows.
- Flaky tests are defects; quarantine and assign owner/date for stabilization.

## Generation Workflow

1. Read the required resources listed above.
2. Determine target feature/domain and impacted stories/requirements.
3. **List all acceptance criteria (ACs)** from each impacted story — this is the coverage target.
4. Classify change type: additive, behavior/rule change, bug fix, or deprecation.
5. **Derive test cases systematically** (see §21 in `test-case-arrange.md`):
   - Map each AC to one or more test cases (BDD mapping).
   - Apply equivalence partitioning and boundary value analysis per AC.
   - For complex rules, use decision tables or state transitions.
6. Create/update canonical test files under `tests/<feature>/` using `test-case-template.md`.
   - Each TC's `covers` metadata must explicitly declare which story/AC it covers.
7. **Verify AC coverage completeness** (see §22 in `test-case-arrange.md`):
   - Every AC must have at least one active TC. Flag gaps before proceeding.
8. Update traceability link layer:
   - Story `Test Changes` section (`Added/Modified/Removed`).
   - `governance/traceability-matrix.md` — update both §10a (AC coverage) and §10b (change log).
9. Update suite indexes as needed.
10. Generate/update `suites/EXEC-module-<feature>-regression.md` using `EXEC-module-template.md`.

## Review Workflow

1. Validate file location and naming (`tests/<feature>/TC-*.md`, suite/governance paths).
2. Check compliance against:
   - `references/test-case-arrange.md`
   - `assets/templates/test-case-template.md`
3. **AC coverage audit**: for each impacted story, verify every AC has at least one active TC with matching `covers` metadata. Report uncovered ACs as Critical.
4. Verify `covers` metadata consistency — no fabricated AC links, no orphan TCs.
5. Check test design coverage: are equivalence classes, boundaries, and negative paths covered?
6. Report findings by severity:
   - `Critical`: uncovered ACs, fabricated requirement mapping, contradictory contracts, wrong domain placement, stale obsolete behavior still `active`.
   - `Major`: metadata gaps, shallow coverage on high-risk ACs (only 1 TC), weak traceability links, ambiguous expected results, flaky/non-deterministic test definitions.
   - `Minor`: readability/style issues.

## Quality Gates

- Canonical test files exist under `tests/<feature>/`.
- `test_id` and filename are consistent and unique.
- Metadata is complete and lifecycle state is valid.
- Requirement links are explicit and non-fabricated.
- Story change log + matrix + suites + module execution checklist are aligned.
- DoR/DoD checks are satisfied for changed tests.
- Expected results are objective and observable (no vague "works correctly").
- Test design techniques applied: equivalence partitioning, boundary values covered.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Copying full test body into story files | Only put `Added/Modified/Removed` Test ID links in stories |
| Keeping obsolete tests as `active` after rule change | Deprecate old, create new test for new behavior |
| Vague expected results ("system behaves normally") | Use objective, observable assertions ("returns HTTP 400 with error code E001") |
| One test covering multiple unrelated behaviors | Split into separate test cases per "one test, one contract" |
| Generating tests by gut feeling | Apply equivalence partitioning + boundary analysis systematically |
| Storing tests in sprint folders as current truth | Always use `tests/<feature>/` as canonical location |
| Skipping suite membership update after adding tests | Update smoke/regression/critical-path suite indexes together with test changes |

## Handoff Summary

After generation/review, always report:
- Updated files by layer (`tests`, `stories`, `governance`, `suites`).
- `Added / Modified / Deprecated / Archived` counts.
- Coverage/suite impact summary.
- Open assumptions/questions.
