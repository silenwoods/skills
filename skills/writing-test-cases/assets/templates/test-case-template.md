---
test_id: TC-<DOMAIN>-<NNN>                       # unique ID = filename stem
title: <Brief description of what behavior is verified>
feature: <capability domain, e.g. authentication> # maps to tests/<feature>/
module: <sub-domain, e.g. password-policy>       # maps to tests/<feature>/<module>/
component: <sub-module>
primary_cover:                                    # one TC = one primary contract
  story: US-XXX
  requirement_id: AC-1
  requirement_type: AC                            # AC | BR | EX | NFR
covers:                                           # full traceability (current + superseded)
  - story: US-XXX
    requirement_ids: [AC-1, BR-1]
    superseded_by: US-ZZZ                         # only if this story's behavior was replaced
  - story: US-ZZZ
    requirement_ids: [AC-1, EX-1]                 # current governing story
test_level: unit | integration | e2e | manual
test_type: functional | regression | smoke | security | performance | usability
priority: high | medium | low                     # drives EXEC block ordering
risk_level: high | medium | low                   # drives test depth (EP+BVA for high)
automation_status: automated | manual | planned
status: draft | active | deprecated | archived    # lifecycle state
delta: new | updated | deprecated | archived      # change context for current cycle
owner: <name>
created_date: YYYY-MM-DD
last_updated: YYYY-MM-DD
tags: [login, password]
suite_membership: [smoke, regression]
design_technique: EP | BVA | decision-table | state-transition | BDD | exploratory
change_reason: <optional, required when delta=updated>
---

# TC-<DOMAIN>-<NNN> <Test Title>

## 1. Objective

Single primary behavior contract verified by this file (one TC, one contract).
State what rule is protected and what risk is mitigated.

## 2. Contract Boundary (Must)

- In scope contract: `<single primary behavior contract sentence>`
- Explicitly out of scope contracts:
  - `<contract A>`
  - `<contract B>`

## 3. Requirement Mapping

- Primary requirement: `US-XXX / AC-1`
- Secondary mapped requirements (optional, must be tightly coupled): `BR-1`, `EX-1`
- Change context (if behavior was updated): `Supersedes US-YYY / AC-1`
- Coverage decision per requirement unit: `Covered | Superseded | Removed | Accepted Gap`

## 4. Preconditions

- System state / data prerequisites
- Feature flags (if applicable)
- Dependencies on other components

## 5. Test Data

| Case | Requirement Unit(s) | Input | Description |
|------|----------------------|-------|-------------|
| 1 | `AC-1` | `value_a` | EP/BVA/decision rule for this contract |
| 2 | `EX-1` | `value_b` | Negative path for this contract |

## 6. Test Steps

1. Step description (action)
2. Step description (action)
3. Observe result

## 7. Expected Result (Observable Assertions)

| Case | Expected Assertion |
|------|--------------------|
| 1 | Returns `200` and persists normalized entity state |
| 2 | Returns `400` with error code `E-XXX` and no state mutation |

## 8. Postconditions / Cleanup

- System state after test execution
- Required cleanup actions
- Impact on subsequent test execution order: Yes / No

## 9. Automation Notes (optional)

- Script path:
- CI execution:
- Assertion method:

## 10. Flaky Risk (optional)

- Unstable dependencies (network/async/third-party): Yes / No
- If yes, stabilization strategy:
- Owner:
- Target fix date:

## 11. Change Log

| Date | Version | Change | Related Story |
|------|---------|--------|---------------|
| YYYY-MM-DD | v1 | Initial version | US-102 |
