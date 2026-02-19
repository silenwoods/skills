# EXEC-sprint-XX-regression

_Regression execution order checklist generated from test cases. This file is an ordering index, not an execution log._

## 1. Document Control

- Sprint: `sprint-XX`
- Scope Type: `<Sprint|US>`
- Scope Detail:
  - Sprint scope: `<all in-scope stories and sprint-level cases>`
  - US scope: `<US-XX only>`
- Source Test Case Files:
  - `<testcases-sp-XX/TC-US-XX.md>`
  - `<testcases-sp-XX/TC-sprint-XX.md>` (optional; sprint scope only)
- Version: `v1.0`
- Author: `<name>`
- Reviewer: `<name>`
- Updated At: `<YYYY-MM-DD>`

## 2. Ordering Rules

- Include only `P0` and `P1` test cases.
- Global order is strict: all `P0` cases first, then all `P1` cases.
- Within each priority block, sort by `Owner File`, then by `TC ID`.
- Keep exactly one row per `TC ID` (deduplicate by `TC ID`).

## 3. P0 Block (Execute First)

| Seq | Priority | TC ID | Title | Owner File | Source US | Req IDs (AC/NFR) |
|---|---|---|---|---|---|---|
| 1 | P0 | `TC-USXX-FUNC-001` | `<title>` | `TC-US-XX.md` | `US-XX` | `AC-01` |

## 4. P1 Block (Execute After P0)

| Seq | Priority | TC ID | Title | Owner File | Source US | Req IDs (AC/NFR) |
|---|---|---|---|---|---|---|
| 1 | P1 | `TC-USXX-NEG-002` | `<title>` | `TC-US-XX.md` | `US-XX` | `AC-02` |

## 5. Traceability Checks

- [ ] Every checklist row maps to an existing TC in referenced source files
- [ ] No duplicate `TC ID` rows
- [ ] Priority blocks are valid (`P0` block then `P1` block)
- [ ] Scope matches trigger type (`Sprint` or `US-XX`)
- [ ] Placeholder tokens (for example `XX`) replaced with real values
