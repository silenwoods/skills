# TC-US-XX

## 1. User Story Context

- US ID: `US-XX`
- Story Title: `<title>`
- Source File: `docs/sprints/<initiative>/sprint-XX.md`
- Related Requirements/Design:
  - `<path-1>`
  - `<path-2>`

## 2. Acceptance Criteria

| AC ID | Description |
|---|---|
| AC-01 | `<criterion>` |

## 3. Risk Assessment

| Risk ID | Description | Impact | Likelihood | Priority | Mitigation via TC |
|---|---|---|---|---|---|
| R-01 | `<risk>` | High | Medium | P0 | `TC-USXX-SEC-004` |

## 4. Traceability Matrix

| AC ID | Related TC IDs |
|---|---|
| AC-01 | `TC-USXX-FUNC-001, TC-USXX-NEG-002` |

## 5. Test Cases

| TC ID | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate |
|---|---|---|---|---|---|---|---|
| TC-USXX-FUNC-001 | FUNC | P0 | `<state>` | `<valid input>` | `1) ...` | `<success observable in UI/API/state>` | Yes (E2E) |
| TC-USXX-NEG-002 | NEG | P1 | `<state>` | `<invalid input>` | `1) ...` | `<validation/error + no side effect>` | Yes (API) |
| TC-USXX-BND-003 | BND | P1 | `<state>` | `<min/max>` | `1) ...` | `<boundary handling>` | Yes (API) |
| TC-USXX-RCV-004 | RCV | P1 | `<network/service unstable>` | `<retry scenario>` | `1) ...` | `<recover or fail gracefully>` | No |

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
- [ ] Preconditions reproducible
- [ ] Expected results observable
- [ ] Assumptions documented

## 8. Open Questions and Assumptions

- Assumptions:
  - `<assumption-1>`
- Open Questions:
  - `<question-1>`
