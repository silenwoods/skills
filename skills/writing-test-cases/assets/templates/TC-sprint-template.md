# TC-sprint-XX

## 1. Document Control

- Sprint: `sprint-XX`
- Source File: `docs/sprints/<initiative>/sprint-XX.md`
- Version: `v1.0`
- Author: `<name>`
- Reviewer: `<name>`
- Updated At: `<YYYY-MM-DD>`

## 2. Scope

- In Scope:
  - `<US-xx summary>`
- Out of Scope:
  - `<items>`

## 3. Test Strategy

- Levels: `API / Integration / E2E / Manual`
- Focus Risks:
  - `<risk-1>`
  - `<risk-2>`
- Priority Rule:
  - Risk score = `Impact (1..3) x Likelihood (1..3)`
  - `7-9 => P0`, `5-6 => P1`, `3-4 => P2`, `1-2 => P3`

## 4. Environment and Data

- Environment: `<dev/staging/prod-like>`
- Build/Commit: `<sha/tag>`
- Dependencies: `<db, mq, third-party>`
- Test Accounts/Data Sets:
  - `<dataset-1>`

## 5. Risk Assessment

| Risk ID | Description | Impact (1-3) | Likelihood (1-3) | Score | Priority | Related TC IDs |
|---|---|---|---|---|---|---|
| R-01 | `<risk>` | 3 | 2 | 6 | P1 | `TC-SP02-NEG-002` |

## 6. Traceability Matrix

| AC ID | Acceptance Criterion | Related TC IDs | Coverage Types | Highest Priority |
|---|---|---|---|---|
| AC-01 | `<criterion>` | `TC-SP02-FUNC-001, TC-SP02-NEG-002` | `FUNC, NEG` | P0 |

## 7. Test Cases

| TC ID | AC IDs | US ID | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate |
|---|---|---|---|---|---|---|---|---|---|
| TC-SP02-FUNC-001 | AC-01 | US-25 | FUNC | P0 | `<explicit system state>` | `<input>` | `1) ... 2) ...` | `<observable success in UI/API/state>` | Yes (API) |
| TC-SP02-NEG-002 | AC-01 | US-25 | NEG | P1 | `<explicit system state>` | `<invalid input>` | `1) ... 2) ...` | `<error surfaced and no side effect>` | Yes (Integration) |
| TC-SP02-BND-003 | AC-02 | US-26 | BND | P1 | `<explicit system state>` | `<boundary values>` | `1) ... 2) ...` | `<boundary handled and persisted correctly>` | Yes (API) |

## 8. Entry and Exit Criteria

- Entry Criteria:
  - Story acceptance criteria finalized.
  - Environment reachable and seed data ready.
- Exit Criteria:
  - All P0/P1 passed.
  - No unresolved Critical/High defects for this sprint scope.

## 9. Defect and Evidence Rules

- Defect Format: `<ID, severity, steps, expected, actual, logs/screenshots>`
- Evidence Location: `<link/path>`

## 10. Open Questions and Assumptions

- Assumptions:
  - `<assumption-1>`
- Open Questions:
  - `<question-1>`
