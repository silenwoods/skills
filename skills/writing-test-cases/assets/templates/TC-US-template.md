# TC-US-XX

_Use this file for test cases scoped to a single user story._

## 1. Document Control

- US ID: `US-XX`
- Story Title: `<title>`
- Source File: `<path/to/source.md>`
- Version: `v1.0`
- Author: `<name>`
- Reviewer: `<name>`
- Updated At: `<YYYY-MM-DD>`

## 2. Related Context

- Related Requirements/Design:
  - `<path-1>`
  - `<path-2>`

## 3. Acceptance Criteria

| AC ID | Description |
|---|---|
| AC-01 | `<criterion>` |
| AC-02 | `<criterion>` |

## 3.1 Non-Functional Requirements (Optional)

| NFR ID | Description | Measurable Target |
|---|---|---|
| NFR-01 | `<requirement>` | `<objective threshold or compliance criterion>` |

## 4. Risk Assessment

| Risk ID | Description | Impact (1-3) | Likelihood (1-3) | Score | Priority | Mitigation via TC |
|---|---|---|---|---|---|---|
| R-01 | `<risk>` | 3 | 2 | 6 | P1 | `TC-USXX-NEG-002` |

**Priority Overrides** (record when business priority intentionally differs from score mapping):
- _None, or e.g.: R-02 overridden from P2 to P1 because regulatory deadline requires early validation._

## 5. Traceability Matrix

| Req ID (AC/NFR) | Related TC IDs | Coverage Types | Highest Priority |
|---|---|---|---|
| AC-01 | `TC-USXX-FUNC-001, TC-USXX-NEG-002` | `FUNC, NEG` | P0 |
| AC-02 | `TC-USXX-BND-003, TC-USXX-RCV-004` | `BND, RCV` | P1 |
| NFR-01 | `TC-USXX-PERF-010` | `PERF` | P1 |

## 6. Test Cases

| TC ID | Req IDs (AC/NFR) | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate |
|---|---|---|---|---|---|---|---|---|
| TC-USXX-FUNC-001 | AC-01 | FUNC | P0 | `<explicit system state>` | `<valid input>` | `1) ... 2) ...` | `<success observable in UI/API/state>` | Yes (E2E) |
| TC-USXX-NEG-002 | AC-01 | NEG | P1 | `<explicit system state>` | `<invalid input>` | `1) ... 2) ...` | `<validation/error surfaced and no side effect>` | Yes (API) |
| TC-USXX-BND-003 | AC-02 | BND | P1 | `<explicit system state>` | `<min/max>` | `1) ... 2) ...` | `<boundary handled and persisted correctly>` | Yes (API) |
| TC-USXX-RCV-004 | AC-02 | RCV | P1 | `<service/network unstable>` | `<retry scenario>` | `1) ... 2) ...` | `<recover or fail gracefully without data loss>` | No |

## 7. Non-Functional (Only If Applicable)

| NFR ID | NFR Type | Scenario | Expected |
|---|---|---|---|
| NFR-01 | PERF | `<load/latency case>` | `<numeric threshold>` |
| NFR-02 | SEC | `<authz/input tampering>` | `<blocked + logged>` |
| NFR-03 | COMP | `<device/browser/os>` | `<consistent behavior>` |
| NFR-04 | A11Y | `<keyboard nav/screen reader/color contrast/ARIA>` | `<WCAG 2.1 AA compliant>` |
| NFR-05 | I18N | `<locale/timezone/content length>` | `<correct format/rendering>` |

## 8. Execution Checklist

- [ ] All in-scope requirements (AC/NFR) mapped to TCs
- [ ] No fabricated requirements; every TC maps to documented AC/NFR IDs
- [ ] P0/P1 complete
- [ ] Risk score and priority are consistent
- [ ] Every P0/P1 risk links to at least one mitigating TC
- [ ] NFR expectations are measurable (threshold/objective criteria present) or explicitly marked as open question
- [ ] Placeholder tokens (for example `XX`) replaced with real IDs
- [ ] Preconditions reproducible
- [ ] Expected results observable
- [ ] At least one `[SMOKE]` tagged case per critical-path AC
- [ ] State-modifying tests include cleanup notes
- [ ] Assumptions documented

## 9. Open Questions and Assumptions

- Assumptions:
  - `<assumption-1>`
- Open Questions:
  - `<question-1>`
