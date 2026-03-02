---
name: writing-test-cases
description: Use when module-oriented test cases must be generated or reviewed from stories or requirements using one-test-one-file markdown assets and traceability links
---

# Writing Test Cases

## Overview

This skill is a thin execution wrapper.
Normative rules live in one place:
- `references/test-case-arrange.md`

If this file conflicts with that reference, follow `references/test-case-arrange.md`.

**Announce at start:** "I'm using the writing-test-cases skill with module-oriented test governance."

## Required Inputs

Read these before any generation/review:
- Rule summary (single source of truth): `references/test-case-arrange.md`
- Best-practice supplement: `references/test-case-best-practices.md`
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
- Treat legacy sprint-shaped templates/artifacts as historical only; do not use them for new outputs.
- Enforce `Definition of Ready` and `Definition of Done` for test changes as defined in `references/test-case-arrange.md`.
- Apply risk-based test pyramid heuristics: prefer unit/integration for fast feedback, keep E2E focused on critical flows.
- Flaky tests are not acceptable as blocking quality gates; quarantine and assign an owner/date for stabilization.

## Generation Workflow

1. Read the three required resources.
2. Determine target feature/domain and impacted stories/requirements.
3. Classify change type: additive, behavior/rule change, bug fix, or deprecation.
4. Create/update canonical test files under `tests/<feature>/` using `test-case-template.md`.
5. Update traceability link layer:
- Story `Test Changes` section (`Added/Modified/Removed`).
- `governance/traceability-matrix.md`.
6. Update suite indexes as needed (`suites/smoke.md`, `suites/critical-path.md`, `suites/regression.md`, `suites/risk-based.md`).
7. Generate/update `suites/EXEC-module-<feature>-regression.md` using `EXEC-module-template.md`.

## Review Workflow

1. Validate file location and naming (`tests/<feature>/TC-*.md`, suite/governance paths).
2. Check compliance against:
- `references/test-case-arrange.md`
- `assets/templates/test-case-template.md`
3. Verify traceability consistency with source stories/requirements.
4. Report findings by severity:
- `Critical`: fabricated requirement mapping, contradictory contracts, wrong domain placement, stale obsolete behavior still `active`.
- `Major`: metadata gaps, weak traceability links, ambiguous preconditions/expected results, flaky/non-deterministic test definitions.
- `Minor`: readability/style issues.

## Quality Gates

- Canonical test files exist under `tests/<feature>/`.
- `test_id` and filename are consistent and unique.
- Metadata is complete and lifecycle state is valid.
- Requirement links are explicit and non-fabricated.
- Story change log + matrix + suites + module execution checklist are aligned.
- DoR/DoD checks are satisfied for changed tests.
- No sprint-folder test artifact is used as current source of truth.

## Handoff Summary

After generation/review, always report:
- Updated files by layer (`tests`, `stories`, `governance`, `suites`).
- `Added / Modified / Deprecated / Archived` counts.
- Coverage/suite impact summary.
- Open assumptions/questions.
