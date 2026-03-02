---
test_id: TC-<DOMAIN>-<NNN>                       # unique ID = filename stem; one file owns one test_id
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
accepted_gaps:                                    # optional; required if any requirement status is Accepted Gap
  - story: US-ZZZ
    requirement_id: NFR-1
    waiver: QA-RISK-1042
    owner: QA-Lead
    expires: YYYY-MM-DD
test_level: unit | integration | e2e | manual
test_type: functional | regression | smoke | security | performance | usability
priority: high | medium | low                     # drives EXEC block ordering
risk_level: high | medium | low                   # drives test depth (EP+BVA for high)
automation_status: automated | manual | planned
status: draft | active | deprecated | archived    # lifecycle state
delta: new | updated | deprecated | archived      # file-level change context (requirement-level unchanged is tracked in story delta table)
owner: <name>
created_date: YYYY-MM-DD
last_updated: YYYY-MM-DD
tags: [login, password]
suite_membership: [smoke, regression]
design_technique: EP | BVA | decision-table | state-transition | BDD | exploratory
change_reason: <required when delta=updated|deprecated|archived>
---

# TC-<DOMAIN>-<NNN> <Test Title>

## 1. Objective

Single primary behavior contract verified by this file (one TC, one contract).
State what rule is protected and what risk is mitigated.
Do not include a second independent behavior contract in this file.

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

## 4. Requirement Coverage Ledger (This TC Scope Only)

| Story | Requirement ID | Type | Covered Case(s) | Status | Notes |
|------|-----------------|------|-----------------|--------|-------|
| US-XXX | AC-1 | AC | 1 | Covered | Primary contract |
| US-XXX | EX-1 | EX | 2 | Covered | Negative path |
| US-YYY | AC-1 | AC | - | Superseded | Superseded by US-XXX |
| US-XXX | NFR-1 | NFR | - | Accepted Gap | waiver=QA-RISK-1042 expires=YYYY-MM-DD |

Only include requirement units mapped to this TC.
Full impacted-story closure belongs in story-level inventory/delta/coverage artifacts.

## 5. Preconditions

- System state / data prerequisites
- Feature flags (if applicable)
- Dependencies on other components

## 6. Test Data

| Case | Requirement Unit(s) | Input | Description |
|------|----------------------|-------|-------------|
| 1 | `AC-1` | `value_a` | EP/BVA/decision rule for this contract |
| 2 | `EX-1` | `value_b` | Negative path for this contract |

## 7. Test Steps

1. Step description (action)
2. Step description (action)
3. Observe result

## 8. Expected Result (Observable Assertions)

| Case | Expected Assertion |
|------|--------------------|
| 1 | Returns `200` and persists normalized entity state |
| 2 | Returns `400` with error code `E-XXX` and no state mutation |

## 9. Postconditions / Cleanup

- System state after test execution
- Required cleanup actions
- Impact on subsequent test execution order: Yes / No

## 10. Automation Notes (optional)

- Script path:
- CI execution:
- Assertion method:

## 11. Flaky Risk (optional)

- Unstable dependencies (network/async/third-party): Yes / No
- If yes, stabilization strategy:
- Owner:
- Target fix date:

## 12. Story Delta Reconciliation

Required when this file is impacted by a change story (`delta=updated|deprecated|archived`).
Optional for `delta=new` when no prior story behavior is touched.

| Requirement Unit | Delta | Decision | Resulting TC |
|------------------|-------|----------|--------------|
| `US-YYY/AC-1` | changed | update existing TC | `TC-<DOMAIN>-<NNN>` |
| `US-YYY/BR-2` | removed | deprecate/archive | `TC-<DOMAIN>-<NNN>` |
| `US-XXX/EX-2` | added | create new TC | `TC-<DOMAIN>-<NEW>` |

If a row points to another TC file, keep it as a reference only and update that target file separately.

## 13. Change Log

| Date | Version | Change | Related Story |
|------|---------|--------|---------------|
| YYYY-MM-DD | v1 | Initial version | US-102 |

## 14. Ready-to-Activate Checklist

- [ ] Filename stem equals `test_id`.
- [ ] `feature/module` metadata matches file path.
- [ ] One primary contract only (no second independent contract).
- [ ] Every mapped requirement unit has a coverage status.
- [ ] Accepted gaps, if any, include waiver + owner + expiry.
- [ ] Expected results are objective and observable.
