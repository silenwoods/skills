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
- Priority Rule: `P0 > P1 > P2 > P3`

## 4. Environment and Data

- Environment: `<dev/staging/prod-like>`
- Build/Commit: `<sha/tag>`
- Dependencies: `<db, mq, third-party>`
- Test Accounts/Data Sets:
  - `<dataset-1>`

## 5. Traceability Matrix

| AC ID | Acceptance Criterion | Related TC IDs | Priority |
|---|---|---|---|
| AC-01 | `<criterion>` | `TC-SPXX-FUNC-001` | P0 |

## 6. Test Cases

| TC ID | US ID | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate |
|---|---|---|---|---|---|---|---|---|
| TC-SPXX-FUNC-001 | US-XX | FUNC | P0 | `<state>` | `<input>` | `1) ...` | `<observable outcome>` | Yes (API) |
| TC-SPXX-NEG-002 | US-XX | NEG | P1 | `<state>` | `<invalid input>` | `1) ...` | `<error + no side effect>` | Yes (Integration) |
| TC-SPXX-BND-003 | US-YY | BND | P1 | `<state>` | `<boundary values>` | `1) ...` | `<boundary behavior>` | Yes (API) |

## 7. Entry and Exit Criteria

- Entry Criteria:
  - Story acceptance criteria finalized.
  - Environment reachable and seed data ready.
- Exit Criteria:
  - All P0/P1 passed.
  - No unresolved Critical/High defects for this sprint scope.

## 8. Defect and Evidence Rules

- Defect Format: `<ID, severity, steps, expected, actual, logs/screenshots>`
- Evidence Location: `<link/path>`

## 9. Open Questions and Assumptions

- Assumptions:
  - `<assumption-1>`
- Open Questions:
  - `<question-1>`
