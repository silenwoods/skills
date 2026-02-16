# TC-US-XX

_Use this file for test cases scoped to a single user story. If a scenario spans multiple user stories, move it to `TC-sprint-xx.md`._

## 1. Document Control

- US ID: `US-XX`
- Story Title: `<title>`
- Module/Feature: `<module / capability>`
- Source File: `<path/to/source.md>`
- Version: `v1.0`
- Author: `<name>`
- Reviewer: `<name>`
- Updated At: `<YYYY-MM-DD>`
- Test Phase: `<Smoke/Functional/Integration/System/Regression/UAT>`
- Test Environment: `<iOS 18 / Android 15 / API staging / Web Chrome 122>`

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

| TC ID | Title | Req IDs (AC/NFR) | Type | Priority | Preconditions | Test Data | Steps | Expected Result | Automation Candidate | Keywords/Tags |
|---|---|---|---|---|---|---|---|---|---|---|
| TC-USXX-FUNC-001 | `<Allow valid user to complete login>` | AC-01 | FUNC | P0 | `<explicit system state>` | `<valid input>` | `1) ... 2) ...` | `<success observable in UI/API/state>` | Yes (E2E) | `auth, login, happy-path` |
| TC-USXX-NEG-002 | `<Reject invalid input and keep state unchanged>` | AC-01 | NEG | P1 | `<explicit system state>` | `<invalid input>` | `1) ... 2) ...` | `<validation/error surfaced and no side effect>` | Yes (API) | `auth, invalid-input, state-integrity` |
| TC-USXX-BND-003 | `<Handle boundary values at min/max limits>` | AC-02 | BND | P1 | `<explicit system state>` | `<min/max>` | `1) ... 2) ...` | `<boundary handled and persisted correctly>` | Yes (API) | `boundary, validation, limits` |
| TC-USXX-RCV-004 | `<Recover gracefully after transient failure>` | AC-02 | RCV | P1 | `<service/network unstable>` | `<retry scenario>` | `1) ... 2) ...` | `<recover or fail gracefully without data loss>` | No | `resilience, retry, network` |

## 7. Non-Functional (Only If Applicable)

| NFR ID | NFR Type | Scenario | Expected |
|---|---|---|---|
| NFR-01 | PERF | `<load/latency case>` | `<numeric threshold>` |
| NFR-02 | SEC | `<authz/input tampering>` | `<blocked + logged>` |
| NFR-03 | COMP | `<device/browser/os>` | `<consistent behavior>` |
| NFR-04 | A11Y | `<keyboard nav/screen reader/color contrast/ARIA>` | `<WCAG 2.1 AA compliant>` |
| NFR-05 | I18N | `<locale/timezone/content length>` | `<correct format/rendering>` |

## 7.1 Execution Records (Optional, Fill During Test Run)

| TC ID | Actual Result | Execution Result | Defect ID (if Fail) | Evidence / Attachment | Executor | Executed At |
|---|---|---|---|---|---|---|
| TC-USXX-FUNC-001 | `<actual observed behavior>` | Pass | `-` | `<path/to/screenshot-or-log>` | `<name>` | `<YYYY-MM-DD HH:mm>` |

## 8. Execution Checklist

- [ ] All in-scope requirements (AC/NFR) mapped to TCs
- [ ] No fabricated requirements; every TC maps to documented AC/NFR IDs
- [ ] P0/P1 complete
- [ ] Risk score and priority are consistent
- [ ] Every P0/P1 risk links to at least one mitigating TC
- [ ] NFR expectations are measurable (threshold/objective criteria present) or explicitly marked as open question
- [ ] Placeholder tokens (for example `XX`) replaced with real IDs
- [ ] `Module/Feature` and `Test Environment` are filled or explicitly marked `N/A`
- [ ] Every case in this file maps only to `US-XX` requirements (no cross-story scenarios)
- [ ] Preconditions reproducible
- [ ] Expected results observable
- [ ] At least one case per critical-path AC tagged with `Smoke` in `Keywords/Tags`
- [ ] Every test case has a concise, searchable title and 2-5 relevant `Keywords/Tags`
- [ ] If execution records are filled, status uses `Pass/Fail/Blocked/Not Executed/N/A`
- [ ] Failed executions include `Defect ID`; executed P0/P1 cases include evidence path when required
- [ ] State-modifying tests include cleanup notes
- [ ] Assumptions documented

## 9. Open Questions and Assumptions

- Assumptions:
  - `<assumption-1>`
- Open Questions:
  - `<question-1>`
