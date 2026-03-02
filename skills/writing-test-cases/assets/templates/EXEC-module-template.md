# EXEC-module-<feature>-regression

_Module-oriented regression execution checklist. Serves as both ordering index and execution result tracker._

## 1. Document Control

- Feature: `<feature>`
- Module Scope: `<module | multiple-modules>`
- Scope: `<module-only | cross-module>`
- Impacted Stories: `<US-xxx, US-yyy>`
- Delta Summary: `new=<n>, updated=<n>, deprecated=<n>, archived=<n>, unchanged=<n>`
- Coverage Closure Summary: `covered=<n>, superseded=<n>, removed=<n>, accepted-gap=<n>, gap=<n>`
- Requirement Inventory Source: `governance/coverage/requirement-unit-inventory-<story-set>.md`
- Story Delta Source: `governance/coverage/story-delta-reconciliation-<story-set>.md`
- Coverage Closure Source: `governance/coverage/coverage-closure-summary-<story-set>.md`
- Source Test Case Files:
  - `tests/<feature>/<module>/TC-<DOMAIN>-<NNN>.md`
  - `<additional files if cross-module>`
- Included Suites:
  - `<smoke | critical-path | regression | risk-based | other>`
- Version: `v1.0`
- Author: `<name>`
- Reviewer: `<name>`
- Updated At: `<YYYY-MM-DD>`

## 2. Selection and Ordering Rules

- Include only test cases with `status: active`.
- Include only test cases that map to impacted story requirements for this run.
- Ensure changed/removed requirements were reconciled first (delta-first), then include new TCs for added requirements.
- `Delta` column is run-level impact classification (`new|updated|deprecated|archived|unchanged`) and is not required to equal TC metadata `delta`.
- Default scope includes `priority: high` and `priority: medium`.
- `priority: low` cases are optional and should be listed in a separate block when included.
- Global order is strict: `high` block first, then `medium`, then optional `low`.
- Within each block, sort by `Owner File` then `TC ID`.
- Keep exactly one row per `TC ID` (deduplicate by `TC ID`).
- One row represents one TC file (one primary behavior contract).
- Do not keep rows for superseded behavior still marked as `active`.
- If an accepted gap is listed, verify waiver, owner, and expiry are present and unexpired.

## 3. High Priority Block (Execute First)

| Seq | Priority | TC ID | Title | Primary Requirement | Delta | Test Level | Test Type | Owner File | Related Stories | Result | Tester | Date |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | high | `TC-AUTH-010` | `<title>` | `US-203/AC-1` | `updated` | integration | regression | `tests/authentication/login/TC-AUTH-010.md` | `US-203` | | | |

## 4. Medium Priority Block (Execute After High)

| Seq | Priority | TC ID | Title | Primary Requirement | Delta | Test Level | Test Type | Owner File | Related Stories | Result | Tester | Date |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | medium | `TC-AUTH-011` | `<title>` | `US-203/BR-1` | `new` | manual | functional | `tests/authentication/password-policy/TC-AUTH-011.md` | `US-203` | | | |

## 5. Low Priority Block (Optional)

_Use this section only if low-priority cases are explicitly required for this run._

| Seq | Priority | TC ID | Title | Primary Requirement | Delta | Test Level | Test Type | Owner File | Related Stories | Result | Tester | Date |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | low | `TC-AUTH-099` | `<title>` | `US-301/NFR-1` | `unchanged` | manual | usability | `tests/authentication/profile/TC-AUTH-099.md` | `US-301` | | | |

## 6. Execution Summary

| Metric | Count |
|--------|-------|
| Total | |
| Pass | |
| Fail | |
| Blocked | |
| Skipped | |
| Not Run | |

- Execution environment: `<env description>`
- Execution date: `<YYYY-MM-DD>`
- Overall result: `<PASS | FAIL | INCOMPLETE>`
- Notes:

## 7. Requirement Coverage Gate (Impacted Stories)

| Story ID | Requirement ID | Type | Covering Active TC(s) | Status |
|---|---|---|---|---|
| US-203 | AC-1 | AC | `TC-AUTH-010` | `Covered` |
| US-203 | BR-1 | BR | `TC-AUTH-011` | `Covered` |
| US-203 | EX-1 | EX | `-` | `**GAP** / Accepted Gap (waiver + owner + expiry)` |

Gate rule:
- `**GAP**` blocks completion unless converted to approved, unexpired `Accepted Gap`.

## 8. Traceability and Consistency Checks

- [ ] Every checklist row maps to an existing test case file.
- [ ] Every listed test case has `status: active`.
- [ ] Every listed test case has a valid `primary_cover` mapping.
- [ ] Every listed test case filename equals its `test_id`.
- [ ] Every listed test case has `feature`/`module` metadata matching its file path.
- [ ] No duplicate `TC ID` rows.
- [ ] Priority block order is valid (`high -> medium -> low(optional)`).
- [ ] Sorting is deterministic inside each block (`Owner File`, then `TC ID`).
- [ ] Placeholder tokens replaced with real values.
- [ ] Delta-first ordering is respected (changed/removed reconciled before added TCs).
- [ ] Requirement inventory, story delta table, and closure summary are updated for impacted stories.
- [ ] Impacted story requirements have no unresolved `**GAP**` rows (or have valid accepted-gap waivers).
- [ ] Accepted-gap waivers are approved and unexpired as of execution date.
- [ ] No `active` test case still asserts superseded behavior.
- [ ] Execution Summary counts match row-level results.
- [ ] Failed tests have linked defect/issue IDs or follow-up actions.
