# Test Case Arrange - AI Summary

Machine-friendly governance for writing and maintaining markdown test cases.
This is the single source of truth for `writing-test-cases`.

## 1. Objective

Build a long-lived agile testing system where:
- tests describe current system behavior,
- user stories describe requirement evolution,
- Git preserves historical versions.

## 2. Non-Negotiable Rules (MUST)

- Organize test cases by feature/module: `tests/<feature>/`.
- One test case per file: `one test_id -> one markdown file`.
- One primary behavior contract per test case file.
- `Done` stories are historical records; do not rewrite old story requirements.
- Story files are traceability records, not storage for test body details.
- Do not store canonical tests in sprint folders.
- Suite structure is independent from sprint storage.
- When new stories change old behavior, existing test cases must be updated or deprecated; do not keep old behavior as `active`.

## 3. Requirement Unit Model (Story Full-Coverage)

Coverage target is **all verifiable requirements in the story**, not AC-only.

Requirement units can include:
- `AC-*`: acceptance criteria.
- `BR-*`: business rules.
- `EX-*`: error/exception handling rules.
- `NFR-*`: non-functional constraints explicitly required by the story.

If story text is informal, normalize it to atomic requirement units before test design.

## 4. Source of Truth and Layout

- Current behavior truth: `tests/` (module-oriented).
- Requirement evolution truth: `stories/` + `governance/traceability-matrix.md`.
- Historical truth: Git history.

Recommended layout:

```text
tests/
  authentication/
    TC-AUTH-001.md
    TC-AUTH-002.md
  payment/
    TC-PAY-001.md

suites/
  smoke.md
  critical-path.md
  regression.md
  risk-based.md
  EXEC-module-<feature>-regression.md

governance/
  traceability-matrix.md
  coverage-report.md

stories/
  sprint-XX/
    US-YYY.md
```

## 5. File Naming and Identity Rules

- Test ID format: `TC-<DOMAIN>-<NNN>`.
- Filename must equal test ID: `TC-<DOMAIN>-<NNN>.md`.
- Exactly one `test_id` per file.
- Parameterized input variants are allowed in one file only when validating the same primary contract.

## 6. Metadata Contract (YAML)

Each test file must include complete metadata.

```yaml
test_id: TC-AUTH-002
title: Password minimum length validation
feature: authentication
component: password_validation
primary_cover:
  story: US-305
  requirement_id: AC-1
  requirement_type: AC
covers:
  - story: US-102
    requirement_ids: [AC-1]
    superseded_by: US-305
  - story: US-305
    requirement_ids: [AC-1, EX-1]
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
tags: [login, password]
suite_membership: [smoke, regression]
design_technique: EP | BVA | decision-table | state-transition | BDD | exploratory
```

## 7. Lifecycle and State Flow

- `draft`: authored, not yet baseline-accepted.
- `active`: valid current behavior.
- `deprecated`: behavior replaced or scheduled for removal.
- `archived`: retained for audit/history only.

Flow:

```text
draft -> active -> deprecated -> archived
```

## 8. Story Change Decision Logic (Per Requirement Unit)

For each requirement unit in the new/changed story:

| Situation | Action |
|---|---|
| No active TC covers it | Create new TC |
| Active TC covers it and behavior changed | Update existing TC to new behavior |
| Active TC covers it and behavior unchanged | Keep TC unchanged |
| Active TC covers behavior removed by new story | Deprecate/Archive TC |

## 9. Behavior Change Workflow (New Story Modifies Old Story)

When US-new modifies US-old behavior:

1. Create a requirement delta list: `added / changed / removed / unchanged`.
2. For each `changed` requirement:
   - update Objective/Test Data/Expected Result to new behavior,
   - add new story requirement to `covers`,
   - keep old story requirement with `superseded_by`.
3. For each `removed` requirement:
   - set related TC state to `deprecated` or `archived`,
   - remove from blocking suites.
4. Update `change_type` and `last_updated`.
5. Add Change Log entry with explicit rule delta.
6. Update traceability matrix coverage status.

Example:

```yaml
covers:
  - story: US-102
    requirement_ids: [AC-1]
    superseded_by: US-305
  - story: US-305
    requirement_ids: [AC-1]
```

## 10. Story Traceability Contract

Story files keep links only:

```text
## Test Changes
Added:
- TC-AUTH-020

Modified:
- TC-AUTH-002

Removed:
- TC-AUTH-008
```

Never copy test body content into story files.

## 11. Traceability Matrix Contract

`governance/traceability-matrix.md` has two required views.

### 11a. Requirement Coverage View (Primary)

```text
| Story ID | Requirement ID | Type | Description | Covering TCs (active) | Status |
|---|---|---|---|---|---|
| US-102 | AC-1 | AC | Password min length >= 8 | TC-AUTH-002 | Superseded by US-305 |
| US-102 | BR-1 | BR | Password complexity rule | - | **GAP** |
| US-305 | AC-1 | AC | Password min length >= 12 | TC-AUTH-002 | Covered |
| US-305 | EX-1 | EX | 11-char password returns validation error | TC-AUTH-015 | Covered |
```

Status values:
- `Covered`
- `**GAP**` (blocks test DoD)
- `Superseded by <US-xxx>`

### 11b. Story Change Log View (Secondary)

```text
| Story ID | Added Tests | Modified Tests | Removed Tests |
|---|---|---|---|
| US-305 | TC-AUTH-015 | TC-AUTH-002 | TC-AUTH-008 |
```

## 12. Coverage Completeness Rules

- Every requirement unit in a story must be covered by at least one `active` TC, or explicitly marked as `Superseded`.
- High-risk requirement units require depth (EP + BVA + negative paths), not single happy-path only.
- Active TCs with invalid/nonexistent requirement mapping are orphans and must be fixed before DoD.

## 13. Definition of Ready (DoR) for Test Changes

Before changing test assets, confirm:
- story source is available (`US-*`),
- all verifiable requirement units are extracted,
- impacted feature/module is identified,
- change category is clear (`added|changed|removed|unchanged`),
- owner, priority, and risk are assigned.

If any item is missing, stop and clarify.

## 14. Definition of Done (DoD) for Test Changes

Done only when all are true:
- canonical test files updated under `tests/<feature>/`,
- one primary contract per file remains valid,
- metadata complete and state valid,
- no active TC still asserts superseded behavior,
- story `Test Changes` links updated,
- traceability matrix updated (`11a`, `11b`),
- impacted suites and `EXEC-module-<feature>-regression.md` updated,
- deprecated tests removed from blocking suites.

## 15. Suite Strategy and Agile Cadence

Core suites:
- `smoke`: fast confidence for critical path.
- `critical-path`: end-to-end core business chain.
- `regression`: broad active behavior confidence.
- `risk-based`: high-risk/high-change-first.

Cadence:
- PR/commit: smoke + impacted unit/integration.
- Daily/nightly: regression.
- Release: critical-path + risk-based + mandatory compliance checks.

## 16. Flaky Test Governance

- Flaky tests are defects.
- Do not keep flaky tests in blocking gates.
- Move unstable tests to quarantine tracking.
- Record owner + target fix date.
- Return to blocking suites only after deterministic evidence.

## 17. Writing Quality Rules

- Expected result must be objective and observable.
- Steps must be reproducible without tribal knowledge.
- Preconditions/cleanup must prevent inter-test coupling.
- Avoid duplicate behavior contracts across different Test IDs.
- Keep titles/tags concise and searchable.

## 18. Anti-Patterns (DO NOT)

- Storing canonical tests in sprint-based files.
- Adding new TCs while leaving stale old-behavior TCs active.
- Using one TC file to verify multiple unrelated contracts.
- Vague assertions like "works correctly".
- Copy-pasting full test bodies into stories.

## 19. Quick Checklist for AI

When writing/reviewing:
- write under `tests/<feature>/TC-*.md`,
- enforce `one test_id = one file = one primary contract`,
- extract and cover all story requirement units (`AC/BR/EX/NFR`),
- run story delta (`added/changed/removed/unchanged`) before deciding add vs modify,
- update matrix + suites + EXEC checklist together,
- reject fabricated or orphan requirement mappings.
