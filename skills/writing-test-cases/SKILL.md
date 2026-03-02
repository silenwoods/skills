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
4. Classify change type: `additive`, `behavior-change`, `bugfix`, or `deprecation`.

### Branch by change type:

**If additive** (new feature, no existing behavior changes):
5. Derive new test cases systematically (see §21 in `test-case-arrange.md`).
6. Create new TC files under `tests/<feature>/`.

**If behavior-change** (new story modifies existing behavior — follow §3a in full):
5. **Impact analysis**: scan `tests/<feature>/TC-*.md` and traceability matrix to find existing TCs that cover the changed behavior.
6. **Update affected TCs**: modify Objective/Test Data/Expected Result to reflect new behavior. Append new story to `covers` with `superseded_by` on old entry.
7. **Add new TCs** for any ACs not covered by existing TCs (e.g., new boundary conditions).

**If bugfix**:
5. Find TCs that cover the buggy behavior and fix assertions if they were wrong.
6. Add regression TC for the specific bug scenario.

**If deprecation**:
5. Set `status: deprecated` on affected TCs. Remove from blocking suites.

### Common completion steps (all change types):

8. **Verify AC coverage completeness** (see §22 in `test-case-arrange.md`):
   - Every AC of the new story must have at least one active TC. Flag gaps before proceeding.
   - No active TC should still assert old/superseded behavior.
9. Update traceability link layer:
   - Story `Test Changes` section (`Added/Modified/Removed`).
   - `governance/traceability-matrix.md` — update both §10a (AC coverage + supersede status) and §10b (change log).
10. Update suite indexes as needed.
11. Generate/update `suites/EXEC-module-<feature>-regression.md` using `EXEC-module-template.md`.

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
| Behavior change: only adding new TCs without updating existing ones | **Impact analysis first** — scan existing TCs for old behavior, update them to new behavior (§3a) |
| Behavior change: updated TC still asserts old behavior in Expected Result | After modifying TC, verify Objective + Test Data + Expected Result all reflect new story's rules |
| Behavior change: old story's traceability matrix row still shows "Covered" | Mark old row as `Superseded by US-xxx` in §10a |
| Copying full test body into story files | Only put `Added/Modified/Removed` Test ID links in stories |
| Keeping obsolete tests as `active` after rule change | Update TC to new behavior or deprecate if no longer needed |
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
