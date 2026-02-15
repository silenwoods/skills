# TC-sprint-XX

## 1. Document Control

- Sprint: `sprint-XX`
- Source File: `<path/to/source.md>`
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
- NFR Targets (only when in scope):
  - `<NFR-01: measurable target, e.g., p95 latency <= 500ms>`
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
| R-01 | `<risk>` | 3 | 2 | 6 | P1 | `TC-SPXX-NEG-002` |

**Priority Overrides** (record when business priority intentionally differs from score mapping):
- _None, or e.g.: R-02 overridden from P2 to P1 because regulatory deadline requires early validation._

## 6. Traceability Matrix

| Req ID (AC/NFR) | Requirement | Related TC IDs | Coverage Types | Highest Priority |
|---|---|---|---|---|
| AC-01 | `<criterion>` | `TC-SPXX-FUNC-001, TC-SPXX-NEG-002` | `FUNC, NEG` | P0 |
| AC-02 | `<criterion>` | `TC-SPXX-BND-003` | `BND` | P1 |
| NFR-01 | `<measurable non-functional requirement>` | `TC-SPXX-PERF-020` | `PERF` | P1 |

## 7. Test Cases

| TC ID | Req IDs (AC/NFR) | US ID | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate |
|---|---|---|---|---|---|---|---|---|---|
| TC-SPXX-FUNC-001 | AC-01 | US-XX | FUNC | P0 | `<explicit system state>` | `<input>` | `1) ... 2) ...` | `<observable success in UI/API/state>` | Yes (API) |
| TC-SPXX-NEG-002 | AC-01 | US-XX | NEG | P1 | `<explicit system state>` | `<invalid input>` | `1) ... 2) ...` | `<error surfaced and no side effect>` | Yes (Integration) |
| TC-SPXX-BND-003 | AC-02 | US-XX | BND | P1 | `<explicit system state>` | `<boundary values>` | `1) ... 2) ...` | `<boundary handled and persisted correctly>` | Yes (API) |

## 8. Cross-Story Integration Test Cases

_Test cases that verify data flow and interactions across story boundaries within this sprint. Skip this section if no cross-story interactions exist._

| TC ID | Source US IDs | Req IDs (AC/NFR) | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate |
|---|---|---|---|---|---|---|---|---|---|
| TC-SPXX-FUNC-010 | US-XX, US-YY | AC-01 (US-XX), AC-03 (US-YY) | FUNC | P0 | `<state spanning both stories>` | `<input>` | `1) ... 2) ...` | `<end-to-end outcome observable>` | Yes (E2E) |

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

- [ ] All in-scope requirements (AC/NFR) mapped to TCs
- [ ] No fabricated requirements; every TC maps to documented AC/NFR IDs
- [ ] P0/P1 complete
- [ ] Risk score and priority are consistent
- [ ] Every P0/P1 risk links to at least one mitigating TC
- [ ] NFR expectations are measurable (threshold/objective criteria present) or explicitly marked as open question
- [ ] Placeholder tokens (for example `XX`) replaced with real IDs
- [ ] Preconditions reproducible
- [ ] Expected results observable
- [ ] Cross-story integration seams identified and covered (or marked N/A)
- [ ] At least one `[SMOKE]` tagged case per critical-path AC
- [ ] State-modifying tests include cleanup notes
- [ ] Assumptions documented

## 12. Open Questions and Assumptions

- Assumptions:
  - `<assumption-1>`
- Open Questions:
  - `<question-1>`
