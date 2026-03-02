---
test_id: TC-<DOMAIN>-<NNN>
title: <Brief description of what behavior is verified>
feature: <capability domain, e.g. authentication>
component: <sub-module>
primary_cover:
  story: US-XXX
  requirement_id: AC-1
  requirement_type: AC            # AC | BR | EX | NFR
covers:
  - story: US-XXX
    requirement_ids: [AC-1, BR-1]
    superseded_by: US-ZZZ          # only if this story's behavior was replaced by a newer story
  - story: US-ZZZ
    requirement_ids: [AC-1, EX-1]  # current governing story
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

Single primary behavior contract verified by this file (one TC, one contract).
State what rule is protected and what risk is mitigated.

## 2. Requirement Mapping

- Primary requirement: `US-XXX / AC-1`
- Secondary mapped requirements (optional, must be tightly coupled): `BR-1`, `EX-1`
- Change context (if behavior was updated): `Supersedes US-YYY / AC-1`

## 3. Preconditions

- System state / data prerequisites
- Feature flags (if applicable)
- Dependencies on other components

## 4. Test Data

| Case | Input | Description |
|------|-------|-------------|
| 1 | `value_a` | EP/BVA/decision rule for this contract |
| 2 | `value_b` | EP/BVA/decision rule for this contract |

## 5. Test Steps

1. Step description (action)
2. Step description (action)
3. Observe result

## 6. Expected Result

- Objective, observable assertions (not "works correctly")
- Include specific status codes, messages, or state changes
- Must match current governing story behavior (not superseded behavior)

## 7. Postconditions / Cleanup

- System state after test execution
- Required cleanup actions
- Impact on subsequent test execution order: Yes / No

## 8. Automation Notes (optional)

- Script path:
- CI execution:
- Assertion method:

## 9. Flaky Risk (optional)

- Unstable dependencies (network/async/third-party): Yes / No
- If yes, stabilization strategy:
- Owner:
- Target fix date:

## 10. Change Log

| Date | Version | Change | Related Story |
|------|---------|--------|---------------|
| YYYY-MM-DD | v1 | Initial version | US-102 |
