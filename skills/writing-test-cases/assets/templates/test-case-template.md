---
test_id: TC-<DOMAIN>-<NNN>
title: <Brief description of what behavior is verified>
feature: <capability domain, e.g. authentication>
component: <sub-module>
covers:
  - story: US-XXX
    acceptance_criteria: [AC-1, AC-3]
    superseded_by: US-ZZZ          # only if this story's behavior was replaced by a newer story
  - story: US-ZZZ
    acceptance_criteria: [AC-1]    # current governing story
requirement_links:
  - REQ-001
test_level: unit | integration | e2e | manual
test_type: functional | regression | smoke | security | performance | usability
priority: high | medium | low
risk_level: high | medium | low
automation_status: automated | manual | planned
status: draft | active | deprecated | archived
change_type: added | modified | deprecated | archived
owner: <name>
created_date: YYYY-MM-DD
last_updated: YYYY-MM-DD
tags:
  - login
  - password
suite_membership:
  - smoke
  - regression
design_technique: EP | BVA | decision-table | state-transition | BDD | exploratory
---

# TC-<DOMAIN>-<NNN> <Test Title>

## 1. Objective

What behavior is verified, what rule is protected, what risk is mitigated.

## 2. Preconditions

- System state / data prerequisites
- Feature flags (if applicable)
- Dependencies on other components

## 3. Test Data

| Case | Input | Description |
|------|-------|-------------|
| 1 | `value_a` | Equivalence class / boundary description |
| 2 | `value_b` | Equivalence class / boundary description |

## 4. Test Steps

1. Step description (action)
2. Step description (action)
3. Observe result

## 5. Expected Result

- Objective, observable assertions (not "works correctly")
- Include specific status codes, messages, or state changes

## 6. Postconditions / Cleanup

- System state after test execution
- Required cleanup actions
- Impact on subsequent test execution order: Yes / No

## 7. Automation Notes (optional)

- Script path:
- CI execution:
- Assertion method:

## 8. Flaky Risk (optional)

- Unstable dependencies (network/async/third-party): Yes / No
- If yes, stabilization strategy:
- Owner:
- Target fix date:

## 9. Change Log

| Date | Version | Change | Related Story |
|------|---------|--------|---------------|
| YYYY-MM-DD | v1 | Initial version | US-102 |
