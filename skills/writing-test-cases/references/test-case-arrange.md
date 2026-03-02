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
| Rule/behavior change | Create new story | **Impact analysis** → update affected tests to current behavior; add boundary/negative coverage |
| Bug fix | Create bug story/defect item | Fix affected tests and add regression test |
| Story not done yet | Refine current story | Adjust tests with story refinement |

### 3a. Behavior Change Procedure (Rule/behavior change)

When a new story **changes existing behavior** (e.g., US-305 changes password min length from 8→12):

**Step 1 — Impact analysis: find affected TCs**
- Identify the feature/component being changed.
- Scan `tests/<feature>/TC-*.md` for TCs whose `covers` metadata or Objective references the changed behavior.
- Cross-check `governance/traceability-matrix.md` §10a for TCs covering the old story's related ACs.

**Step 2 — Update affected TCs**
- Update Objective, Test Data, Expected Result, and Preconditions to reflect the **new behavior**.
- In `covers` metadata, **append** the new story entry; **keep** the old story entry with `superseded_by` annotation:

```yaml
covers:
  - story: US-102
    acceptance_criteria: [AC-1]
    superseded_by: US-305       # behavior changed; this TC now reflects US-305
  - story: US-305
    acceptance_criteria: [AC-1]  # current governing story
```

- Update `change_type: modified` and `last_updated`.
- Add a Change Log entry describing what changed and why (e.g., "Min length changed 8→12 per US-305").

**Step 3 — Update traceability matrix**
- In §10a, mark the old story's AC row as `Superseded` (see §10a rules).
- Add a new row for the new story's AC with the covering TC.
- In §10b, record the TC as `Modified` under the new story.

**Step 4 — Add new TCs if needed**
- If the new story introduces ACs not covered by existing TCs (e.g., new boundary conditions at 12), create additional TCs.

**Step 5 — Verify coverage completeness**
- All ACs of the new story must be covered by active TCs.
- No active TC should still assert the old behavior.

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
covers:
  - story: US-102
    acceptance_criteria:
      - AC-1   # password minimum length
      - AC-3   # error message for short password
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

**Key change:** `covers` replaces flat `related_stories` + `requirement_links` with a structured mapping:
each entry explicitly declares which story's which acceptance criteria this test covers.
This is the foundation for AC-level coverage analysis.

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

`governance/traceability-matrix.md` must provide AC-level coverage visibility.

### 10a. AC Coverage View (primary — answers "is this story fully covered?")

```text
| Story ID | AC ID | AC Description | Covering TCs (active) | Status |
|---|---|---|---|---|
| US-102 | AC-1 | Password min length (≥8) | TC-AUTH-002 | Superseded by US-305 |
| US-102 | AC-2 | Password complexity | - | **GAP** |
| US-102 | AC-3 | Password history | TC-AUTH-005 | Covered |
| US-203 | AC-1 | Export CSV format | TC-EXP-010, TC-EXP-011 | Covered |
| US-305 | AC-1 | Password min length (≥12) | TC-AUTH-002 | Covered |
| US-305 | AC-2 | Boundary at 11/12 chars | TC-AUTH-015 | Covered |
```

**Status values:**
- `Covered`: at least one active TC covers this AC.
- `**GAP**`: no active TC — blocks DoD.
- `Superseded by <US-xxx>`: this AC's behavior was replaced by a newer story. The covering TC now reflects the new story's behavior. Kept for audit trail, not an active coverage gap.

### 10b. Change Log View (secondary — answers "what changed in this sprint?")

```text
| Story ID | Added Tests | Modified Tests | Removed Tests |
|---|---|---|---|
| US-102 | TC-AUTH-002 | - | - |
| US-203 | TC-AUTH-010 | TC-AUTH-002 | - |
```

## 11. Suite Strategy

Core suites (always present):
- `smoke`: fast confidence for key path.
- `critical-path`: end-to-end core business chain.
- `regression`: broad active coverage for release confidence.
- `risk-based`: high-risk/high-change modules first.

Optional suites (add as needed by project):
- `api`: API contract tests.
- `security`: security-focused tests.
- `performance`: performance/load benchmarks.
- `accessibility`: accessibility compliance.
- Custom suites for project-specific needs.

Suite membership should be driven by risk and usage, not by sprint boundaries.
Teams should review suite composition at least once per sprint as behavior evolves.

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
- `covers` metadata accurately reflects current governing story (with `superseded_by` on old entries if behavior changed).
- **No active TC still asserts superseded/old behavior** — verify Expected Result matches current story.
- Story `Test Changes` links are updated.
- `governance/traceability-matrix.md` is updated (§10a AC coverage + supersede status; §10b change log).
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

## 19. Writing Quality Rules

- Expected results must be objective and observable (no "works correctly").
- Steps should be reproducible for a new team member without tribal knowledge.
- Preconditions and cleanup must avoid inter-test coupling.
- Use concise, searchable titles and tags.
- Avoid duplicate behavior contracts across multiple Test IDs.
- Parameterized variants of the same assertion can be placed in one file matrix.

## 20. Anti-Patterns (Extended)

In addition to §13:
- Large mixed tables that hide ownership and change history.
- Vague expected results ("system behaves normally").
- Tests that depend on execution order of other tests.
- Copy-pasting test bodies into story files instead of linking Test IDs.

## 21. Test Design Techniques

Derive test cases systematically, not by gut feeling.

### From Acceptance Criteria (BDD)

If stories use Given/When/Then format, each scenario maps to one or more test cases:

```text
AC: Given user has valid credentials, When they submit login, Then they see dashboard
  → TC-AUTH-001: Successful login with valid credentials

AC: Given user has expired password, When they submit login, Then they see password-reset prompt
  → TC-AUTH-002: Expired password triggers reset flow
```

If acceptance criteria are informal, rewrite them as Given/When/Then before deriving tests.

### Equivalence Partitioning (EP)

Divide input space into classes where behavior is expected to be the same. One test per class minimum.

```text
Input: age field (valid range 18-65)
  Class 1 (invalid): age < 18  → pick age=10
  Class 2 (valid):   18 ≤ age ≤ 65 → pick age=30
  Class 3 (invalid): age > 65  → pick age=70
```

### Boundary Value Analysis (BVA)

Test at and around boundaries of equivalence classes.

```text
Input: age field (valid range 18-65)
  Boundaries: 17, 18, 65, 66
  → 4 test cases minimum
```

### Decision Table Testing

For rules with multiple conditions:

```text
| Condition         | R1  | R2  | R3  | R4  |
|-------------------|-----|-----|-----|-----|
| Premium member    | Y   | Y   | N   | N   |
| Order > $100      | Y   | N   | Y   | N   |
| → Free shipping   | Y   | Y   | Y   | N   |
```

Each rule column = one test case.

### State Transition Testing

For features with distinct states:

```text
States: draft → submitted → approved → published
Test transitions AND invalid transitions:
  → TC: draft → submitted (valid)
  → TC: draft → approved (invalid, should reject)
```

### Technique Selection Guide

| Situation | Primary technique |
|-----------|-------------------|
| Stories with acceptance criteria | BDD mapping |
| Input fields with ranges/types | EP + BVA |
| Complex business rules with conditions | Decision table |
| Features with workflow/status | State transition |
| Error handling / security | Negative testing (invalid inputs, injections) |

Always apply EP + BVA as baseline. Add other techniques based on the situation.

## 22. Coverage Guidance

Track coverage at the **acceptance criteria level**, not just story or code level.

### AC Coverage Verification Workflow

For each user story being tested:

1. **List all ACs** from the story file.
2. **For each AC**, find active TCs whose `covers[].acceptance_criteria` includes it.
3. **Mark gaps** (ACs with zero covering TCs) in `governance/traceability-matrix.md` §10a.
4. **Gaps block DoD** — a story cannot be declared test-complete with uncovered ACs.

### Coverage Report (`governance/coverage-report.md`)

Track three metrics:

- **AC Gap**: ACs with zero active TC coverage — highest priority to fix.
- **Orphan TCs**: Active TCs whose `covers` links point to no valid story/AC — may indicate fabricated coverage or stale tests.
- **Depth**: High-risk ACs should have multiple TCs (EP + BVA + negative). A single TC for a high-risk AC is shallow coverage.

### Why Feature-Module Organization Still Works

Tests live in `tests/<feature>/` for maintainability and reuse (a password validation TC serves multiple stories). The `covers` metadata in each TC creates the reverse mapping back to stories and ACs. The traceability matrix §10a aggregates this into a story-centric coverage view.

```text
                    ┌─────────────────────────────────────┐
 Story view:        │ US-102                              │
 (traceability      │   AC-1 → TC-AUTH-002 ✅             │
  matrix §10a)      │   AC-2 → ???          ← GAP        │
                    │   AC-3 → TC-AUTH-005 ✅             │
                    └─────────────────────────────────────┘
                                    ↕ linked by `covers` metadata
                    ┌─────────────────────────────────────┐
 Feature view:      │ tests/authentication/               │
 (file system)      │   TC-AUTH-002.md  (covers US-102/AC-1) │
                    │   TC-AUTH-005.md  (covers US-102/AC-3) │
                    │   TC-AUTH-010.md  (covers US-203/AC-1) │
                    └─────────────────────────────────────┘
```

The file system organizes by feature (for maintenance).
The `covers` metadata organizes by story/AC (for coverage verification).
Neither alone is sufficient; both together provide full traceability.
