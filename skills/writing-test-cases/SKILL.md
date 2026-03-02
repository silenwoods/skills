---
name: writing-test-cases
description: Use when creating, reviewing, or updating markdown test cases for user stories, especially when new stories change existing behavior and require delta-aware test maintenance.
---

# Writing Test Cases

## Overview

This skill governs agile test-case design and maintenance for markdown-based test assets.

**Core contract:**
- one test case file validates one primary behavior contract,
- test assets are organized by product capability/module,
- every verifiable user-story requirement is reconciled to a coverage outcome.

Use this skill for both greenfield stories and change stories that modify older behavior.

## Hard Rules (MUST)

- **One case, one file:** one `test_id` maps to exactly one markdown file.
- **One primary contract:** one file validates one primary behavior contract.
- **Canonical location:** `tests/<feature>/<module>/TC-<DOMAIN>-<NNN>.md`.
- **Path/metadata consistency:** file path must match YAML `feature` and `module`.
- **Filename identity:** filename stem must equal `test_id`.
- **Story full-coverage:** reconcile all verifiable units (`AC`, `BR`, `EX`, `NFR`), not AC-only.
- **Delta-first:** for change stories, reconcile `changed/removed` requirements on existing active TCs before creating TCs for `added` requirements.
- **Continuity on changed behavior:** if primary contract stays the same, keep existing `test_id` and update file content to new behavior.
- **No stale active behavior:** no `active` TC may assert superseded behavior.
- **Accepted Gap governance:** allowed only with waiver ticket, owner, and expiry date.

## Canonical Layout

```text
tests/
  <feature>/
    <module>/
      TC-<DOMAIN>-<NNN>.md

stories/
  sprint-XX/
    US-YYY.md

governance/
  traceability-matrix.md
  coverage-report.md

suites/
  smoke.md
  critical-path.md
  regression.md
  risk-based.md
  EXEC-module-<feature>-regression.md
```

## Required Inputs

Before authoring or reviewing test cases, collect:
- impacted story set (new story + affected old stories),
- atomic requirement-unit inventory (`AC/BR/EX/NFR`),
- existing active TCs in impacted modules,
- story delta classification (`added/changed/removed/unchanged`).

## Workflow

### 1. Build Requirement Baseline

- Create/update requirement inventory for impacted stories.
- Normalize informal requirements into atomic requirement units.

### 2. Run Delta Reconciliation First

- Build story delta reconciliation table.
- Reconcile each `changed` or `removed` requirement on current active TCs.
- Do not create new TCs yet.

### 3. Update Existing TCs (If Contract Persists)

- Keep existing `test_id`.
- Update objective, test data, steps, and expected assertions to new behavior.
- Add new mapping in `covers`.
- Keep old mapping with `superseded_by` when behavior was replaced.
- Set `delta: updated` and provide `change_reason`.

### 4. Create New TCs Only for Uncovered Added Contracts

- Create new file only when requirement unit introduces a truly new primary contract.
- Keep independent contracts split into separate files even if they occur in one user flow.

### 5. Retire Obsolete Contracts

- Mark obsolete files `deprecated` or `archived`.
- Remove them from blocking suites.
- Update matrix status to `Superseded` or `Removed`.

### 6. Close Coverage

- Update coverage closure summary.
- Completion gate: unresolved `GAP` must be `0`, unless converted to approved, unexpired `Accepted Gap`.

### 7. Validate Consistency

Run the fast validation commands in `references/test-case-arrange.md` before handoff.

## Story-Change Decision Table

| Requirement Delta | Action |
|---|---|
| `added` + not covered | Create new TC file |
| `changed` + covered by active TC | Update existing TC file |
| `removed` + covered by active TC | Deprecate/Archive TC and remove from blocking suites |
| `unchanged` + covered by active TC | Keep TC unchanged |

## Done Criteria

A test-case change is complete only when:
- canonical files are updated under module directories,
- each affected TC still has one primary contract,
- traceability (`covers`, story links, matrix if maintained) is current,
- no active TC asserts superseded behavior,
- coverage gate is closed (`GAP=0` or valid accepted-gap waiver).

## Templates and References

- Main governance: `references/test-case-arrange.md`
- Test case template: `assets/templates/test-case-template.md`
- Module execution template: `assets/templates/EXEC-module-template.md`
- Requirement inventory template: `assets/templates/requirement-unit-inventory-template.md`
- Delta reconciliation template: `assets/templates/story-delta-reconciliation-template.md`
- Coverage closure template: `assets/templates/coverage-closure-summary-template.md`
