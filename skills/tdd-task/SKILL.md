---
name: tdd-task
description: 'Apply TDD (Red-Green-Refactor) to implement a single complex/high-risk sub-task (TASK-XX.X). After each GREEN iteration, create a git commit. Respects explicit fields `TDD:auto|yes|no` and `风险:high|medium|low`. Use when called by develop-user-story or when user says: "tdd TASK-XX.X from path/to/file.md".'
---

# TDD Task Skill (Red-Green-Refactor + GREEN-Commit)

## Overview

**Announce at start:** "I'm using the tdd-task skill to develop a tdd task."

## Trigger Format

tdd <TASK_ID> from <path/to/userstories.md>

Examples:

- tdd TASK-12.3 from docs/user_stories.md

(When called internally by develop-user-story, it passes story/task context.)

---

## Core Principles (Best Practice)

- Before any test run in the TDD loop, create a NEW sub-agent to review the changes made since the previous test run. Apply fixes if needed, then proceed to tests.

- Treat TASK DoD as a checklist gate:
  - Verify progress against DoD continuously (not only at the end).
  - Mark DoD checkbox lines `[ ]` -> `[x]` only when the item is truly satisfied (or explicitly return a list for develop-user-story to mark in the final story commit).

- Fast feedback first: unit/component tests as the INNER LOOP.
- One failing reason at a time: each RED should fail for the intended reason only.
- Smallest change to go GREEN.
- git commit after GREEN.
- Refactor only under GREEN.
- Tests should specify behavior, avoid brittle implementation coupling.

---

## Inputs

From markdown:

- Story ID and title (if present)
- TASK id + description
- TASK DoD (if present)
- Relevant acceptance criteria context (Given/When/Then) if related
- Optional fields:
  - `TDD: auto|yes|no` (missing means `auto`)
  - `风险: high|medium|low` (missing means `medium`)

---

## Output

- Production code + tests implementing the TASK
- A sequence of git commits:
  - Each GREEN iteration: mandatory commit
  - Optional REFACTOR commits (only if meaningful)
- A short evidence block for develop-user-story completion report:
  - list of GREEN commits and what each proves
  - tests added
  - commands run

---

## 0) Entry Rules (Explicit Field)

1) Read `TDD` field:
   - If `TDD: no`:
     - STOP TDD immediately.
     - Output: "TDD prohibited by task field; use Normal Task Flow."
     - Return control to develop-user-story.
   - If `TDD: yes`: proceed (no further decision)
   - If `TDD: auto`: proceed (develop-user-story already decided TDD, or if called directly run Gate once)

2) If called directly and `TDD: auto`:
   - Run a single TDD Gate pass (same criteria as develop-user-story).
   - If decision is NO:
     - STOP and output: "Gate suggests Normal Flow; not running TDD."
     - Return.

Record:

- `TDD field`, `风险`, and final `Decision`.

---

## 1) Setup (Required)

### 1.1 Identify fastest test loop

- Determine the smallest test command subset for this TASK:
  - e.g., `pytest -k <pattern>`, `cargo test <module>`, `npm test -- <pattern>`
- Determine broader test command (if needed)

### 1.2 Choose boundaries and seams (testability)

- Decide where to put the logic:
  - pure function? service class? module?
- Identify seams for isolation:
  - interfaces/traits/adapters to mock external IO
- Identify invariants and critical edge cases (write them down)

### 1.3 Write a tiny TDD Plan

- Behaviors to implement (ordered smallest-first)
- Edge cases to cover
- Map each TASK DoD checklist item to how/when it will be satisfied (and how you will verify it)
- Out-of-scope for this TASK

---

## 2) TDD Iteration Loop (Repeat)

Repeat until TASK DoD is satisfied.

### Iteration Template (Hard Order)

#### Step A: RED

1) Add ONE new test for the next smallest behavior.
2) Create a NEW sub-agent review of the new/changed test code.
3) Apply fixes if needed.
4) Run the focused test command to prove RED (it should fail for the intended reason only).

#### Step B: GREEN

1) Implement the minimal production code to pass.
2) Create a NEW sub-agent review of the production code changes.
3) Apply fixes if needed.
4) Verify TASK DoD progress
   - If a DoD checklist item is now satisfied, mark it `[ ]` -> `[x]` (or record it to be marked by develop-user-story)
5) Run tests:
   - At least the focused subset
   - If fast, run the full unit suite
6) Stop once it's green (no extra features).

After GREEN: git commit is mandatory.
Commit message format:

- `TDD GREEN TASK-XX.X: <behavior short phrase>`

Commit must include:

- the new/updated test(s)
- the minimal production code that makes it pass

#### Step C: REFACTOR (Optional but Recommended)

1) Improve structure/naming/duplication/seams.
2) Create a NEW sub-agent review of the refactor changes.
3) Apply fixes if needed.
4) Verify TASK DoD progress
   - If a DoD checklist item is now satisfied, mark it `[ ]` -> `[x]` (or record it to be marked by develop-user-story)
5) Keep tests green.
6) If refactor is meaningful, do a separate commit:
   - `TDD REFACTOR TASK-XX.X: <refactor summary>`
7) If refactor is tiny and obviously safe, you may defer it to a later iteration, but do not mix big refactors into GREEN.

---

## 3) Exit Conditions (Definition of Done for TASK)

Stop iterating when all are true:

- TASK DoD is satisfied and DoD checkbox lines are marked `[x]` (or the items-to-mark list is returned to develop-user-story)
- Key edge cases listed in TDD Plan are covered
- Tests are maintainable:
  - no brittle assertions
  - no excessive over-mocking
  - clear naming and intent
- Inner loop remains fast (no slow integration tests blocking iteration)

---

## 4) Evidence Output (for develop-user-story)

Provide a compact summary:

- Decision:
  - `TDD field`, `风险`, `Decision` + reason
- GREEN commits (hash + what behavior they prove)
- DoD checklist status (checked vs remaining; and what to mark in the story markdown)
- Tests added (names)
- Commands run (focused + broader)
- Notes on invariants/seams (if relevant)

---

## 5) Guardrails (Anti-pattern Prevention)

Avoid:

- Writing tests after production code (except characterization tests for legacy)
- Over-mocking internals / testing implementation details
- One test covering many behaviors at once
- Using integration/e2e as INNER LOOP (put them in OUTER LOOP verification)
