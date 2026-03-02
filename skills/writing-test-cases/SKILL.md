---
name: writing-test-cases
description: Use when test cases must be authored or reviewed as module-oriented, one-test-one-file markdown assets with YAML metadata, while stories and sprints are used for traceability links only
---

# Writing Test Cases

## Overview

This skill uses a module-oriented test governance model:
- Tests represent **current system behavior**, not sprint archives.
- Test cases are organized by **feature/module domain**, not by sprint folders.
- Each test case is maintained as **one file per Test ID**.
- User stories/sprints keep **traceability links and change logs**, not full test content copies.

**Announce at start:** "I'm using the writing-test-cases skill for module-oriented test case governance."

## Required Resources

Read these before writing:
- Arrangement guidance: `references/test-case-arrange.md`
- Canonical test case template: `assets/templates/test-case-template.md`
- Module execution checklist template: `assets/templates/EXEC-module-template.md`

## Trigger Format

```text
write test cases for <US-xx|feature-name> from <path/to/source.md>
review test cases <path/to/tests/<feature>/TC-*.md> against <path/to/source.md>
generate execution checklist for <feature-name> from <path/to/tests/<feature>>
```

Examples:
- `write test cases for US-203 from docs/sprints/2026-03-01-auth/sprint-07.md`
- `write test cases for authentication from docs/requirements/auth.md`
- `review test cases tests/authentication/TC-AUTH-010.md against docs/sprints/2026-03-01-auth/sprint-07.md`
- `generate execution checklist for authentication from tests/authentication`

## Core Model (Non-Negotiable)

1. **Storage by capability**
- Store test files under module folders, for example `tests/authentication/`, `tests/payment/`, `tests/export/`.
- Do not use sprint folders as the primary storage of test truth.

2. **One Test ID, one file**
- One test case file per `test_id` (for example `TC-AUTH-010.md`).
- Allowed exception: parameterized variants of the same assertion in one file's `Test Data` matrix.

3. **Story/Sprint are link layers**
- Story files record `Test Changes` (`Added`, `Modified`, `Removed`) by Test ID.
- Keep traceability in index/governance artifacts; do not duplicate complete test bodies in story files.

4. **Lifecycle states**
- Use test status lifecycle: `draft -> active -> deprecated -> archived`.
- Current regression truth should come from `active` tests only.

## Output Rules

### Canonical paths
- Test cases: `tests/<feature>/TC-<DOMAIN>-<NNN>.md`
- Suites (index/list):
  - `suites/smoke.md`
  - `suites/critical-path.md`
  - `suites/regression.md`
  - `suites/risk-based.md`
- Traceability matrix: `governance/traceability-matrix.md`
- Module execution checklist: `suites/EXEC-module-<feature>-regression.md`

### Naming rules
- Test case ID format: `TC-<DOMAIN>-<NNN>` (example: `TC-AUTH-002`).
- File name should match `test_id` exactly.
- `feature` and folder name must be consistent.

### Legacy compatibility
- Legacy artifacts such as `TC-US-*.md`, `TC-sprint-*.md`, `EXEC-sprint-*.md` may exist historically.
- Do not create new legacy artifacts for new work.
- If modifying legacy scope, migrate/add canonical cases under `tests/<feature>/` and keep story-level links to migrated Test IDs.

## Generation Workflow

### 0) Preflight
- Verify source file exists and is readable.
- Identify target feature/module.
- Confirm in-scope story IDs and requirement links.
- Scan existing `tests/<feature>/` for overlapping Test IDs and related behavior.
- Decide operation per impacted test: `Added`, `Modified`, `Deprecated`, `Archived`.

### 1) Parse Source
Extract from source docs:
- Story IDs (`US-xxx`) and requirement IDs (`REQ-*`, `AC-*`, `NFR-*` if present).
- Behavior delta type: additive enhancement, rule change, bug fix, or deprecation.
- Risk and business impact.

### 2) Plan Test Change Set
- **Additive change**: keep valid old tests, add new Test IDs as needed.
- **Behavior/rule change**: update existing Test IDs to current behavior; add boundary/negative coverage; deprecate obsolete behavior tests.
- **Bug fix**: update expected behavior and add regression-focused case(s).
- Avoid duplicate test semantics across files.

### 3) Author Test Files
- Use `assets/templates/test-case-template.md` exactly.
- Fill YAML metadata completely (especially `test_id`, `feature`, `component`, `related_stories`, `priority`, `risk_level`, `status`, `tags`).
- Keep steps action-oriented and expected results verifiable.
- Ensure each file protects one stable behavior contract.

### 4) Update Link Layer Artifacts
- Update story file with `Test Changes` section:
  - `Added: TC-...`
  - `Modified: TC-...`
  - `Removed: TC-...` (or Deprecated/Archived)
- Update `governance/traceability-matrix.md` row(s): Story -> Added/Modified/Removed tests.
- Update suite lists in `suites/*.md` based on risk, critical path, and regression intent.

### 5) Generate Module Execution Checklist
- Use `assets/templates/EXEC-module-template.md` (module-oriented content).
- Output to `suites/EXEC-module-<feature>-regression.md`.
- Include `active` tests from the target module.
- Default ordering: `high` priority first, then `medium`, then `low` (optional block if requested).
- Deduplicate by `TC ID` and keep deterministic ordering within each block.

## Review Workflow

When trigger starts with `review test cases ...`:
1. Validate target file path and naming.
2. Check the artifact against this skill and `test-case-template.md`.
3. Verify mapping consistency with source requirements/stories.
4. Report findings by severity:
- `Critical`: fabricated requirements, duplicated/contradictory behavior contracts, wrong module placement, stale old-behavior test still `active`, or non-verifiable expected results.
- `Major`: missing metadata, weak traceability links, ambiguous preconditions/steps, lifecycle state misuse.
- `Minor`: wording/readability issues that do not block execution.
5. If asked to fix, patch in place and re-run the same checks.

## Quality Gates (Before Handoff)

- Test files are stored under `tests/<feature>/`.
- One file maps to one `test_id`; filename equals `test_id`.
- YAML metadata is complete and valid.
- Every changed behavior has clear `Added/Modified/Deprecated/Archived` handling.
- Story file includes `Test Changes` by Test ID (link layer only).
- `governance/traceability-matrix.md` is updated.
- Suite files reflect latest test set (`smoke`, `critical-path`, `regression`, `risk-based`).
- `suites/EXEC-module-<feature>-regression.md` exists and ordering is valid.
- No new sprint-physical test storage is introduced as the source of truth.

## Definition of Done

Generation is done only when:
- Required test case files are created/updated under `tests/<feature>/`.
- Story traceability (`Test Changes`) and governance traceability matrix are updated.
- Relevant suite files are updated.
- Module execution checklist is generated/updated.
- All placeholders are replaced; no ambiguous TODO placeholders remain.

Review is done only when:
- Reviewed files and source files are explicitly listed.
- Findings include severity, location, evidence, and concrete fix recommendation.
- All `Critical`/`Major` findings are fixed or explicitly accepted as risk.

## Handoff Summary

After generation, report:
- Files created/updated by layer:
  - test files (`tests/<feature>/...`)
  - story traceability updates
  - suites updates
  - governance updates
  - module execution checklist
- Test change summary: `Added / Modified / Deprecated / Archived` counts.
- Coverage summary by priority/risk and suite inclusion.
- Open questions/assumptions.

After review, report:
- Files reviewed.
- Findings by severity.
- Blocking gaps for release confidence.
- Fixes applied and residual accepted risks.
