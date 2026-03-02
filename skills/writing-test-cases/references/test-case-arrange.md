# Test Case Arrange - AI Summary

This document is a concise, machine-friendly summary of test-case governance rules.
It replaces long conversational notes with executable conventions.

## 1. Goal

Build a long-lived testing system for agile delivery where:
- tests describe current system behavior,
- stories/sprints describe requirement history,
- Git preserves historical versions.

## 2. Core Principles (MUST)

- `Done` stories are historical records. Do not rewrite `Done` stories for new behavior.
- Test assets must always reflect current behavior.
- Organize tests by capability/domain, not by sprint folders.
- One stable behavior contract per test case file (`one test_id -> one file`).
- Story/sprint docs keep traceability links only (`Added/Modified/Removed` Test IDs).
- Regression suites are independent assets; do not bind suite structure to sprint storage.

## 3. Decision Matrix

| Scenario | Story handling | Test handling |
|---|---|---|
| Additive feature | Create new story | Keep existing tests; add new tests |
| Rule/behavior change | Create new story | Update affected tests to current behavior; add boundary/negative coverage |
| Bug fix | Create bug story/defect item | Fix affected tests and add regression test |
| Story not done yet | Refine current story | Adjust tests with story refinement |

## 4. What Is Source of Truth

- Current behavior truth: `tests/` tree (by feature/domain).
- Requirement evolution truth: story files + traceability matrix.
- Historical truth: Git commits/tags/branches.

## 5. Recommended Repository Layout

```text
tests/
  authentication/
    TC-AUTH-001.md
    TC-AUTH-002.md
  payment/
    TC-PAY-001.md
  export/
    TC-EXP-001.md
  e2e/
  nonfunctional/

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

## 6. Test ID and File Rules

- Test ID format: `TC-<DOMAIN>-<NNN>`.
- File name must equal `test_id`.
- One file per test case.
- Exception: parameterized variants of the same assertion can be placed in one file matrix.

## 7. Test Case Metadata (YAML)

Each test file should keep structured metadata, for example:

```yaml
test_id: TC-AUTH-002
title: Password minimum length validation
feature: authentication
component: password_validation
related_stories:
  - US-102
requirement_links:
  - REQ-001
test_level: unit | integration | e2e | manual
test_type: functional | regression | smoke | security | performance | usability
priority: high | medium | low
risk_level: high | medium | low
automation_status: automated | manual | planned
status: draft | active | deprecated | archived
owner: <name>
created_date: YYYY-MM-DD
last_updated: YYYY-MM-DD
tags:
  - login
  - password
```

## 8. Lifecycle Model

- `draft`: created, not yet baseline.
- `active`: valid current behavior, executable.
- `deprecated`: behavior being phased out.
- `archived`: retained for audit/history, not executed.

State flow:

```text
draft -> active -> deprecated -> archived
```

## 9. Story Traceability Contract

Story files should include only change links, for example:

```text
## Test Changes
Added:
- TC-EXP-010
- TC-EXP-011

Modified:
- TC-EXP-003

Removed:
- TC-EXP-001
```

Do not copy full test body into story file.

## 10. Traceability Matrix

`governance/traceability-matrix.md` should track story-to-test changes.

```text
| Story ID | Added Tests | Modified Tests | Removed Tests |
|---|---|---|---|
| US-102 | TC-AUTH-002 | - | - |
| US-203 | TC-AUTH-010 | TC-AUTH-002 | - |
```

## 11. Suite Strategy

- `smoke`: fast confidence for key path.
- `critical-path`: end-to-end core business chain.
- `regression`: broad active coverage for release confidence.
- `risk-based`: high-risk/high-change modules first.

Suite membership should be driven by risk and usage, not by sprint boundaries.

## 12. Workflow for a New Story

1. Identify impacted feature/domain.
2. Add/update/remove test files in `tests/<feature>/`.
3. Update story `Test Changes` links.
4. Update `governance/traceability-matrix.md`.
5. Update suite indexes (`smoke`, `regression`, etc.) when relevant.
6. Rebuild module execution checklist (`EXEC-module-<feature>-regression.md`).

## 13. Anti-Patterns (DO NOT)

- Storing current truth only in sprint test files.
- Keeping obsolete behavior tests as `active` when product behavior changed.
- Massive table file with unrelated test contracts mixed together.
- Rewriting `Done` stories to represent new behavior.

## 14. Quick Rules for AI Agents

When generating/updating tests:
- prefer `tests/<feature>/TC-*.md` as output location,
- treat story docs as traceability layer only,
- update matrix + suites together with test changes,
- ensure metadata completeness and valid lifecycle state,
- avoid duplicate behavior contracts across Test IDs.

## 15. Definition of Ready (DoR) for Test Changes

Before creating/updating tests, confirm:
- A source requirement exists (`US-*`, `REQ-*`, `AC-*`, `NFR-*`).
- Impacted `feature/component` is identified.
- Change type is identified (`additive`, `behavior-change`, `bugfix`, `deprecation`).
- Priority and risk are assigned.
- Ownership is clear (`owner` field or responsible role).

If any DoR item is missing, stop and request clarification.

## 16. Definition of Done (DoD) for Test Changes

A test change set is done only when:
- Test files are updated in canonical feature folders.
- Metadata is complete and lifecycle state is valid.
- Story `Test Changes` links are updated.
- `governance/traceability-matrix.md` is updated.
- Relevant suite membership is updated.
- Deprecated/archived tests are removed from blocking suites.
- Execution checklist (`EXEC-module-<feature>-regression.md`) is rebuilt when scope changes.

## 17. Test Pyramid and Execution Cadence

Use a risk-based pyramid heuristic (guideline, not hard law):
- Unit tests: primary volume (fast feedback).
- Integration tests: moderate volume (contract/data-flow confidence).
- E2E/manual tests: focused coverage on critical paths and high-risk journeys.

Recommended cadence:
- PR/commit gates: smoke + impacted unit/integration tests.
- Nightly/regular: broader regression.
- Release gates: critical-path + risk-based suites.

## 18. Flaky Test Governance

Flaky tests reduce release confidence and must be treated as defects.

Rules:
- Do not keep flaky tests as blocking gates.
- Mark unstable tests and move them to a quarantine list/suite.
- Record owner + target fix date.
- Restore to blocking suites only after deterministic stability is verified.
