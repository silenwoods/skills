# TC-sprint-XX

_Use this file only for cross-user-story and sprint-level test cases. Story-local test cases must live in `TC-US-xx.md` files._

## 1. Document Control

- Sprint: `sprint-XX`
- Module/Feature: `<cross-story capability group or N/A>`
- Source File: `<path/to/source.md>`
- Version: `v1.0`
- Author: `<name>`
- Reviewer: `<name>`
- Updated At: `<YYYY-MM-DD>`
- Test Phase: `<Smoke/Functional/Integration/System/Regression/UAT>`
- Keywords/Tags (File): `<checkout-flow, integration, sprint-xx>`

## 2. Scope

- In Scope:
  - `<US-xx summary>`
- Out of Scope:
  - `<items>`

## 3. Story-Level Test Case Files (Mandatory for Sprint Input)

| US ID | Story Title | Test Case File | Status |
|---|---|---|---|
| US-XX | `<title>` | `testcases-sp-XX/TC-US-XX.md` | `New/Updated/Existing` |
| US-YY | `<title>` | `testcases-sp-XX/TC-US-YY.md` | `New/Updated/Existing` |

## 4. Test Strategy

- Levels: `API / Integration / E2E / Manual`
- NFR Targets (only when in scope):
  - `<NFR-01: measurable target, e.g., p95 latency <= 500ms>`
- Focus Risks:
  - `<cross-story/sprint-level risk-1>`
  - `<cross-story/sprint-level risk-2>`
- Priority Rule:
  - Risk score = `Impact (1..3) x Likelihood (1..3)`
  - `7-9 => P0`, `5-6 => P1`, `3-4 => P2`, `1-2 => P3`

## 5. Environment and Data

- Environment: `<dev/staging/prod-like>`
- Build/Commit: `<sha/tag>`
- Dependencies: `<db, mq, third-party>`
- Test Accounts/Data Sets:
  - `<dataset-1>`

## 6. Risk Assessment

| Risk ID | Description | Impact (1-3) | Likelihood (1-3) | Score | Priority | Related TC IDs |
|---|---|---|---|---|---|---|
| R-01 | `<cross-story/sprint-level risk>` | 3 | 2 | 6 | P1 | `TC-SPXX-FUNC-010` |

**Priority Overrides** (record when business priority intentionally differs from score mapping):
- _None, or e.g.: R-02 overridden from P2 to P1 because regulatory deadline requires early validation._

## 7. Cross-Story / Sprint-Level Traceability Matrix

_If no cross-story/sprint-level requirements exist in this sprint, keep this section and replace data rows with a single `N/A` row._

| Req ID (AC/NFR) | Source US IDs | Requirement | Related Sprint TC IDs | Coverage Types | Highest Priority |
|---|---|---|---|---|---|
| AC-01 | `US-XX, US-YY` | `<cross-story acceptance criterion>` | `TC-SPXX-FUNC-010` | `FUNC` | P0 |
| NFR-01 | `US-XX, US-YY` | `<sprint-level measurable NFR>` | `TC-SPXX-PERF-020` | `PERF` | P1 |

## 8. Sprint-Level Cross-Story Test Cases

_If no cross-story/sprint-level scenarios exist, replace data rows with a single `N/A` row and explain why in Open Questions and Assumptions._

| TC ID | Title | Source US IDs | Req IDs (AC/NFR) | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate | Keywords/Tags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-SPXX-FUNC-010 | `<Complete cross-story flow from US-XX to US-YY>` | US-XX, US-YY | AC-01 (US-XX), AC-03 (US-YY) | FUNC | P0 | `<state spanning both stories>` | `<input>` | `1) ... 2) ...` | `<end-to-end outcome observable>` | Yes (E2E) | `cross-story, integration, critical-path` |
| TC-SPXX-PERF-020 | `<Meet sprint-level performance threshold across stories>` | US-XX, US-YY | NFR-01 | PERF | P1 | `<integrated flow available>` | `<load profile>` | `1) ... 2) ...` | `<measurable threshold met>` | Yes (API) | `performance, cross-story, nfr` |

## 8.1 Execution Records (Optional, Fill During Test Run)

| TC ID | Actual Result | Execution Result | Defect ID (if Fail) | Evidence / Attachment | Executor | Executed At |
|---|---|---|---|---|---|---|
| TC-SPXX-FUNC-010 | `<actual observed behavior>` | Pass | `-` | `<path/to/screenshot-or-log>` | `<name>` | `<YYYY-MM-DD HH:mm>` |

## 9. Entry and Exit Criteria

- Entry Criteria:
  - Story acceptance criteria finalized.
  - Environment reachable and seed data ready.
- Exit Criteria:
  - All P0/P1 passed.
  - No unresolved Critical/High defects for this sprint scope.

## 10. Defect and Evidence Rules

- Defect Format: `<ID, severity, steps, expected, actual, logs/screenshots>`
- Evidence Location: `<link/path>`

## 11. Execution Checklist

- [ ] Every in-scope story has a dedicated `TC-US-xx.md` file
- [ ] This file contains only cross-user-story/sprint-level test cases (no story-local cases)
- [ ] All in-scope cross-story/sprint-level requirements (AC/NFR) mapped to sprint-level TCs
- [ ] No fabricated requirements; every sprint-level TC maps to documented AC/NFR IDs
- [ ] P0/P1 complete
- [ ] Risk score and priority are consistent
- [ ] Every P0/P1 risk links to at least one mitigating TC
- [ ] NFR expectations are measurable (threshold/objective criteria present) or explicitly marked as open question
- [ ] Placeholder tokens (for example `XX`) replaced with real IDs
- [ ] `Module/Feature` and `Environment` are filled or explicitly marked `N/A`
- [ ] Preconditions reproducible
- [ ] Expected results observable
- [ ] Cross-story integration seams identified and covered (or marked N/A)
- [ ] At least one case per critical-path cross-story AC tagged with `Smoke` in `Keywords/Tags` (or explicitly marked N/A when no cross-story AC exists)
- [ ] Every sprint-level test case has a concise, searchable title and 2-5 relevant `Keywords/Tags`
- [ ] If execution records are filled, status uses `Pass/Fail/Blocked/Not Executed/N/A`
- [ ] Failed executions include `Defect ID`; executed P0/P1 cases include evidence path when required
- [ ] State-modifying tests include cleanup notes
- [ ] Assumptions documented

## 12. Open Questions and Assumptions

- Assumptions:
  - `<assumption-1>`
- Open Questions:
  - `<question-1>`
