# TC-US-XX

## 1. User Story Context

- US ID: `US-XX`
- Story Title: `<title>`
- Source File: `docs/sprints/<initiative>/sprint-XX.md` or `docs/sprints/<initiative>/US-XX.md`
- Related Requirements/Design:
  - `<path-1>`
  - `<path-2>`

## 2. Acceptance Criteria

| AC ID | Description |
|---|---|
| AC-01 | `<criterion>` |

## 3. Risk Assessment

| Risk ID | Description | Impact (1-3) | Likelihood (1-3) | Score | Priority | Mitigation via TC |
|---|---|---|---|---|---|---|
| R-01 | `<risk>` | 3 | 2 | 6 | P1 | `TC-US25-SEC-004` |

## 4. Traceability Matrix

| AC ID | Related TC IDs | Coverage Types | Highest Priority |
|---|---|---|---|
| AC-01 | `TC-US25-FUNC-001, TC-US25-NEG-002` | `FUNC, NEG` | P0 |

## 5. Test Cases

| TC ID | AC IDs | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate |
|---|---|---|---|---|---|---|---|---|
| TC-US25-FUNC-001 | AC-01 | FUNC | P0 | `<explicit system state>` | `<valid input>` | `1) ... 2) ...` | `<success observable in UI/API/state>` | Yes (E2E) |
| TC-US25-NEG-002 | AC-01 | NEG | P1 | `<explicit system state>` | `<invalid input>` | `1) ... 2) ...` | `<validation/error surfaced and no side effect>` | Yes (API) |
| TC-US25-BND-003 | AC-02 | BND | P1 | `<explicit system state>` | `<min/max>` | `1) ... 2) ...` | `<boundary handled and persisted correctly>` | Yes (API) |
| TC-US25-RCV-004 | AC-02 | RCV | P1 | `<service/network unstable>` | `<retry scenario>` | `1) ... 2) ...` | `<recover or fail gracefully without data loss>` | No |

## 6. Non-Functional (Only If Applicable)

| NFR Type | Scenario | Expected |
|---|---|---|
| PERF | `<load/latency case>` | `<threshold>` |
| SEC | `<authz/input tampering>` | `<blocked + logged>` |
| COMP | `<device/browser/os>` | `<consistent behavior>` |
| I18N | `<locale/timezone/content length>` | `<correct format/rendering>` |

## 7. Execution Checklist

- [ ] All ACs mapped to TCs
- [ ] P0/P1 complete
- [ ] Risk score and priority are consistent
- [ ] Preconditions reproducible
- [ ] Expected results observable
- [ ] Assumptions documented

## 8. Open Questions and Assumptions

- Assumptions:
  - `<assumption-1>`
- Open Questions:
  - `<question-1>`
