---
name: writing-test-cases
description: Use when creating, reviewing, or updating markdown test cases for user stories, ensuring complete requirement coverage and handling changes to existing features
---

# Writing Test Cases

## Overview

**One test case = One markdown file.**

This skill governs the creation and maintenance of test cases for Agile delivery. Test cases are living documentation of system behavior, organized by functional module, not by sprint or user story execution.

**Core Principle:** Test cases verify current system behavior. User stories describe changes to that behavior.

## When to Use

- **New Feature:** Writing test cases for a new User Story.
- **Changed Feature:** Updating test cases when a new User Story modifies existing behavior.
- **Regression:** verifying system stability.
- **Audit:** Reviewing test coverage against requirements.

## File Organization (Mandatory)

Test cases MUST be stored in a module-oriented directory structure:

```
tests/
  <feature-name>/
    <module-name>/
      TC-001-login-success.md
      TC-002-login-invalid-password.md
```

**Anti-Patterns (Forbidden):**
- `tests/sprint-1/TC-01.md` (Do not organize by time/sprint)
- `tests/US-101/tests.md` (Do not group multiple cases in one file)
- `tests/login.md` (Do not mix multiple scenarios in one file)

## Test Case Anatomy

Every test case file MUST follow this structure:

1.  **Frontmatter:** Metadata for traceability.
2.  **Title:** Clear, action-oriented summary.
3.  **Description:** Goal of the test.
4.  **Preconditions:** System state before test starts.
5.  **Test Steps:** Actionable steps (Gherkin style recommended).
6.  **Expected Result:** Observable outcome.

### Template

```markdown
---
id: TC-XXX
feature: <feature-name>
module: <module-name>
primary_story: <US-ID>
covered_requirements: [AC-1, AC-2]
tags: [smoke, regression, positive]
---

# TC-XXX: <Action> <Result>

## Description
Verify that <actor> can <action> resulting in <outcome>.

## Preconditions
- User is logged in
- <Data setup>

## Test Steps (Gherkin)
1. **Given** user is on the <page>
2. **When** user enters <data>
3. **And** clicks <button>
4. **Then** system displays <message>

## Expected Result
- <Specific verification point>
```

## Workflow: New Feature

1.  **Analyze Story:** Extract all verifiable requirements (ACs, BRs, NFRs).
2.  **Identify Module:** Determine where this feature lives in `tests/<feature>/<module>`.
3.  **Check Existing:** Look for existing TCs in that module.
4.  **Draft TCs:** Create one file per scenario.
    - Cover happy paths (Positive).
    - Cover edge cases/errors (Negative).
    - Cover boundaries.
5.  **Review:** Ensure 100% requirement coverage.

## Workflow: Changing Feature (The Delta)

When a new User Story (US-New) modifies an existing feature (US-Old):

1.  **Identify Impacted TCs:** Find existing TCs linked to the modified feature/module.
2.  **Reconcile Changes:**
    - **Behavior Unchanged:** Keep TC as is.
    - **Behavior Modified:** Update existing TC file. Update `primary_story` to US-New.
    - **Behavior Removed:** Delete or Archive the TC file.
    - **New Behavior:** Create new TC files.
3.  **Verify Coverage:** Ensure US-New requirements are covered and old, obsolete behaviors are NOT tested.

## Review Checklist

Use this checklist when reviewing test cases:

- [ ] **One File Per Case:** Is every file a single test case?
- [ ] **Module Organization:** Are files in `tests/<feature>/<module>/`?
- [ ] **Traceability:** Does frontmatter link to User Story and ACs?
- [ ] **Clarity:** Are steps actionable and reproducible?
- [ ] **Completeness:** Do TCs cover all ACs, including error states?
- [ ] **Cleanliness:** Are obsolete TCs removed/updated?

## Common Mistakes

- **Duplication:** Creating new TCs for existing features instead of updating old ones.
- **Vague Steps:** "User uses the system" (Be specific: "User clicks 'Save'").
- **Missing Preconditions:** Assuming data exists without stating it.
- **Ignoring Negatives:** Only testing the happy path.
