---
name: develop-user-story
description: 'Develop, test, verify, and git commit a user story (with or without sub-tasks) from a markdown file. For complex/high-risk tasks, decide whether to use TDD (explicit override + gate). If TDD is chosen, call tdd-task skill. Use when user says: "develop US-XX from path/to/file.md".'
---

# Develop User Story Skill (Best Practice + TDD Routing)

## Overview

**Announce at start:** "I'm using the develop-user-story skill to develop a user story."

## Trigger Format

develop <STORY_ID> from <path/to/userstories.md>

Example:

- develop US-12 from docs/user_stories.md

---

## Inputs / Assumptions

- The markdown file contains user stories with IDs like `US-12`.
- A user story may contain sub-tasks like `TASK-12.1`, `TASK-12.2`, etc.
- Each TASK may optionally include:
  - `TDD: auto|yes|no` (missing means `auto`)
  - `风险: high|medium|low` (missing means `medium`)
- The repository has a standard way to run tests (Makefile, package.json scripts, cargo, pytest, etc.).

---

## Outputs

1) Implemented code + tests (as appropriate)
2) Updated story markdown checkboxes (TASK DoD items, TASK, and US marked [x] when done)
3) Git commits per Section 5
4) Brief completion report markdown file(Section 6)

---

## 0) Quick Preflight (Required)

### 0.1 Working state

- Ensure working tree is clean (or note existing changes).

### 0.2 Identify test commands (fast feedback)

- Identify:
  - Fast unit test command (subset/pattern)
  - Full test command (if reasonably fast)
  - Lint/format command (if standard in repo)

### 0.3 Baseline verification (if quick)

- Run baseline fast tests once to confirm the repo starts green.
- Note constraints:
  - Architecture boundaries
  - Existing style/testing conventions
  - Performance/security constraints
  - Dependencies / external services

### Output: Preflight Note (short)

- Test commands detected
- Relevant modules/files to touch
- Constraints discovered

---

## 1) Parse Story from Markdown

### 1.1 Locate and extract story

- Find the story by `<STORY_ID>`:
  - Title
  - Description
  - Acceptance Criteria (prefer Given/When/Then)
  - DoD (if present)
  - Sub-tasks (TASK-XX.X) and their details
  - For each TASK: DoD checklist items (if present)

### 1.2 Normalize TASK fields

For each TASK:

- `TDD` default: `auto`
- `风险` default: `medium`

---

## 2) Define Story-Level Test Strategy (Required)

Keep it explicit but short:

- Primary test layer:
  - unit / component / integration / e2e
- Which acceptance criteria require:
  - tests (preferred) vs manual verification (only if justified)
- Any slow tests should be OUTER LOOP only (not inner dev loop)

---

## 3) Execute Implementation

### Case A: No sub-tasks

- Treat the story as a single synthetic task: `TASK-<STORY_ID>`
- Run TDD Decision:
  - If TDD chosen: call `tdd-task`
  - Else: use Normal Task Flow (Section 3.2)
- Proceed to Sections 4-7 to complete acceptance verification, commits, reporting, and markdown updates.

### Case B: Has sub-tasks

For each TASK in order:

#### 3.1 TDD Decision (Explicit Override + Gate)

Run the decision in this order:

**Step 0: Explicit override**

- If `TDD: yes` -> MUST use TDD (call `tdd-task`)
- If `TDD: no` -> MUST NOT use TDD (Normal Task Flow)
- Else (`TDD: auto`) -> proceed to Step 1

**Step 1: Auto Gate (TDD Gate)**
Select TDD if ANY high-value trigger is true, with risk weighting:

High-value triggers (any one tends to be enough):

- Non-trivial branching / many edge cases
- High bug cost (money/security/irreversible state/trading/billing/auth)
- Concurrency/time ordering/retry/idempotency complexity
- Complex state transitions / invariants (FSM, ledger consistency)
- Hard-to-debug behavior but isolatable behind seams/mocks
- Requirements ambiguous -> need executable spec

Risk weighting:

- `风险: high` -> bias toward TDD (treat as +1 trigger)
- `风险: low`  -> require at least 2 triggers to choose TDD
- `风险: medium` -> no adjustment

Record the decision:

- `TDD = yes/no` and a one-line reason.

#### 3.2 Normal Task Flow (when TDD is not used)

For this TASK:

1) Implement minimal code for the TASK
2) Add/adjust tests "as appropriate" (unit/component preferred)
3) Run dual sub-agent reviews (Required, before any tests)
4) Run fastest relevant tests (subset)
5) If relevant, run full unit suite / repo standard checks
6) Update docs/config if needed
7) Verify TASK DoD progress (Required)
   - For each DoD checklist item under this TASK: confirm it is actually satisfied
   - Mark each satisfied DoD checkbox: `[ ]` -> `[x]`
8) Mark TASK checkbox [x] in markdown
9) Git commit (mandatory):
   - `完成 TASK-XX.X: <desc>`

#### 3.3 TDD Task Flow (when TDD is used)

- Call `tdd-task` skill with:
  - story path
  - story id
  - task id
- Ensure that during TDD:
  - each GREEN iteration produces a git commit (mandatory)
  - optional refactor commits are allowed but must remain green
- After tdd-task completes:
  - Run dual sub-agent reviews (Required, before any additional tests)
  - Verify TASK DoD progress (Required)
    - For each DoD checklist item under this TASK: confirm it is actually satisfied
    - Mark each satisfied DoD checkbox: `[ ]` -> `[x]`
  - Mark TASK checkbox [x] in markdown
  - (Optional) If you need a non-TDD "task wrap-up" commit (e.g., docs only), do it only if it adds value and tests remain green.
  - Otherwise, do not add a redundant extra commit.

---

## 3.4 Dual Sub-Agent Reviews (Required, before tests)

After code changes are complete for a TASK and before running any tests:

If TDD was used, run these reviews after `tdd-task` completes and before any additional verification tests.

1) Create a new sub-agent for Review #1
2) Provide the code diff + task context
3) Collect findings (bugs, edge cases, missed requirements, test gaps)
4) Apply fixes as needed
5) Create a new sub-agent for Review #2 (fresh, independent)
6) Provide the updated diff + task context
7) Collect findings and apply fixes as needed

Do not run tests until both reviews are complete.

## 4) Story-Level Acceptance Verification (Required)

After all TASKs are complete:

1) Verify acceptance criteria (Given/When/Then)
2) Run appropriate test commands:
   - At minimum: fast unit/component
   - If required by AC: integration/e2e
3) Prepare evidence mapping:
   - Each AC -> which test(s)/command(s) proves it

---

## 5) Git Commit Rules (Hard Rules)

### Normal Flow

- Exactly 1 commit per TASK:
  - `完成 TASK-XX.X: <desc>`

### TDD Flow

- Each GREEN iteration: 1 commit (mandatory):
  - `TDD GREEN TASK-XX.X: <behavior short phrase>`
- Optional refactor commit(s):
  - `TDD REFACTOR TASK-XX.X: <refactor summary>`

### Story completion

- One final story commit (mandatory):
  - `完成 US-XX: <title>`
  - Includes checkbox updates and final acceptance evidence updates

---

## 6) Completion Report Markdown File US-XX-completion-report.md (Required, brief)

Include:

1) TASK Summary Table
   - TASK id
   - TDD field (auto/yes/no)
   - 风险 (high/medium/low)
   - Decision (TDD yes/no + reason)
   - DoD status (all DoD items checked [x], or list remaining)
   - Commit(s) (hash + message)
2) Acceptance criteria mapping (only what is needed to prove AC)
   - AC item -> Evidence (test name + command + outcome)
3) Files changed (high-level list)
4) Tests run (commands)

---

## 7) Update Story Markdown

- Mark each TASK DoD checklist item: `[ ]` -> `[x]` (only when verified satisfied)
- Mark each TASK: `[ ]` -> `[x]`
- Mark the US: `[ ]` -> `[x]`
- Ensure formatting and indentation remain consistent with the file.

---

## 8) Done

- Working tree clean
- All tests green
- Story, tasks, and TASK DoD items are checked [x]
- Completion report produced
