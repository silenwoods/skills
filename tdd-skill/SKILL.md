---
name: tdd-task
description: Apply TDD (Red-Green-Refactor) to implement a single sub-task (TASK-XX.X). After each GREEN iteration, create a git commit. Use when TDD Gate says TDD is needed.
---

# TDD Task Skill (Red-Green-Refactor + Green-Commit)

## Trigger Format
tdd TASK-XX.X from <path/to/userstories.md>

Or called internally by develop-user-story with:
- story id, task id, DoD, acceptance criteria context

---

## Core Principles (Best Practice)
- Keep feedback fast: prefer unit/component tests; avoid slow integration in the inner loop.
- One failing reason at a time: each RED should fail for the intended reason only.
- Smallest change to go GREEN.
- Refactor only under GREEN.
- Tests specify behavior, not implementation details.

---

## Inputs
From the user story markdown:
- TASK id + description
- TASK DoD
- Related acceptance criteria context (Given/When/Then) if relevant
- Any constraints (security/perf/concurrency/invariants)

---

## 0. Setup
1) Identify test framework and fastest test command subset (e.g., pytest -k, cargo test <module>, npm test -- <pattern>).
2) Identify unit boundary + seams:
   - What can be pure function?
   - What needs interface/trait to mock?
   - What invariants must hold?

Define a short "TDD Plan":
- Target behavior list (bullets)
- Candidate edge cases (bullets)
- What is OUT of scope for this TASK

---

## 1. TDD Iteration Loop (Repeat)
Each iteration MUST follow:

### Step 1: RED (Write a failing test)
- Write ONE new test case representing next smallest behavior.
- Ensure it fails for the intended reason.
- Run the smallest test command that proves RED.

### Step 2: GREEN (Make it pass)
- Implement the minimal production code to pass.
- Run tests (at least the focused subset; ideally full unit suite if fast).
- When green, STOP adding features.

✅ **After GREEN: Git Commit is mandatory**
Commit message format:
TDD GREEN TASK-XX.X: <behavior short phrase>

Commit content:
- the new test(s)
- the minimal production code to pass

### Step 3: REFACTOR (Optional but recommended)
- Improve code structure, naming, duplication, dependency seams.
- Keep behavior unchanged; tests stay green.
- If refactor is non-trivial, run broader tests.

Refactor commit rule:
- If refactor is meaningful, do an extra commit:
  TDD REFACTOR TASK-XX.X: <refactor summary>
- If refactor is tiny, you may fold it into the next GREEN iteration (but keep changes disciplined).

---

## 2. Definition of Done for the TASK (Exit Conditions)
Stop iterating when:
- TASK DoD satisfied
- Key edge cases covered (as listed in plan)
- Tests are maintainable (no brittle assertions, no over-mocking)
- Story-level acceptance criteria related to this TASK remain satisfiable

---

## 3. Evidence Output (for develop-user-story completion report)
Provide:
- List of GREEN commits for this TASK (hash + behavior)
- Tests added (names)
- Command(s) used
- Notes on seams/invariants (if relevant)

---

## 4. Guardrails (Anti-pattern Prevention)
Avoid:
- Writing tests after code (unless doing characterization tests during refactor of legacy code)
- Over-mocking internal implementation
- One test covering too many behaviors
- Making integration/E2E the inner loop (can be added as outer loop verification)
