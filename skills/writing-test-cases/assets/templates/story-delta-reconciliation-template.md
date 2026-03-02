# Story Delta Reconciliation

Impacted stories: `<US-new + impacted US-old>`
Owner: `<name>`
Updated at: `<YYYY-MM-DD>`

## Delta Table

| Requirement Unit | Delta | Existing Active TC(s) | Decision | Resulting TC ID | Notes |
|---|---|---|---|---|---|
| US-YYY/AC-1 | changed | TC-AUTH-002 | update existing TC | TC-AUTH-002 | keep test_id continuity |
| US-YYY/BR-2 | removed | TC-AUTH-007 | deprecate/archive | TC-AUTH-007 | remove from smoke |
| US-ZZZ/EX-1 | added | - | create new TC | TC-AUTH-015 | independent contract |
| US-ZZZ/NFR-1 | unchanged | TC-AUTH-020 | keep unchanged | TC-AUTH-020 | |

## Delta-First Gate

- [ ] All `changed` rows reconciled on existing active TCs.
- [ ] All `removed` rows reconciled (deprecated/archived) before creating new TC files.
- [ ] New TC files created only for truly uncovered `added` contracts.
