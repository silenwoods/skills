---
name: develop-user-story
description: Develop, test, verify, and git commit a user story with or without sub-tasks from a markdown file. For complex sub-tasks, run TDD Gate and optionally call tdd-task skill. Use when user says "develop US-XX from path/to/file.md".
---

# Develop User Story (Improved)

## Trigger Format
develop <STORY_ID> from <path/to/userstories.md>

## Workflow Overview
1) Preflight → 2) Parse Story → 3) Plan test strategy → 4) Implement (per TASK: TDD Gate → TDD or Normal) → 5) Story-level acceptance verification → 6) Completion report → 7) Mark [x] → 8) Git commits

---

## 0. Preflight (Best Practice)
- Ensure working tree clean (or commit/stash).
- Ensure on a feature branch (e.g., us/US-XX-short-title).
- Identify project test command (auto-detect or read docs/Makefile/package.json).
- Run baseline tests once to confirm green:
  - (project default) + lint/format if standard in repo.
- Capture constraints:
  - Architecture boundaries, existing patterns, dependencies, performance/security constraints.

Output a brief "Preflight Note":
- detected test command
- relevant modules/files
- any constraints found

---

## 1. Parse and Load Story
- Read markdown file
- Find story by ID (US-XX)
- Extract: title, acceptance criteria (Given/When/Then), sub-tasks, DoD

---

## 2. Define Test Strategy (Story-level)
For this user story, declare:
- Primary test layer (unit/component/integration/e2e)
- What must be covered by tests vs can be verified manually
- If any acceptance criteria require end-to-end validation

Keep it short, but explicit.

---

## 3. Execute Implementation

### Case A: NO sub-tasks
- Run TDD Gate on the story itself
  - If TDD needed: call `tdd-task` with a synthetic TASK (TASK-US-XX)
  - Else: implement normally → tests → mark [x] → commit

### Case B: HAS sub-tasks
For each TASK:
1) Run TDD Gate
2) If TDD required → call `tdd-task` skill for that TASK
3) Else → Normal Task Flow:
   - Implement → run tests (fastest relevant) → update docs/config if needed → mark TASK [x] → git commit

After all TASK done:
- Run story-level acceptance verification against Given/When/Then
- Add evidence mapping (which test(s)/command proves each AC)
- Mark US [x]
- Final story commit

---

## 4. TDD Gate (Decision: Does this TASK need TDD?)
Use the following checklist. If ANY of these are true, choose TDD:

### High value for TDD
- Algorithm/logic branching is non-trivial (many edge cases)
- Bug cost is high (money, security, irreversible state, trading execution, billing, auth)
- Concurrency/time ordering issues (async, retries, idempotency)
- Complex state transitions / invariants (FSM, ledger-like consistency)
- Hard-to-debug integration behavior but can be isolated behind seams/mocks
- Requirements ambiguous → need executable spec to converge

### Low value for TDD (prefer Normal Flow)
- Pure wiring/glue code with minimal logic
- Mostly UI/layout copy changes
- One-off scripts where correctness is easily observable + low risk
- Existing stable abstraction already covered by tests, only small call-site change

Record the Gate result in the completion report:
- TASK-XX.X: TDD (yes/no) + reason (1 line)

---

## 5. Git Commit Rules
### Normal Flow
- One commit per TASK:
  完成 TASK-XX.X: <desc>

### TDD Flow
- Follow `tdd-task` rules: each GREEN iteration => one commit
- After TASK done, optionally add a "TASK completion" commit ONLY if it adds value (docs/refactor) and tests remain green.

### Story completion commit
完成 US-XX: <title>
- 验收标准达成: ...
- 完成的子任务: ...
- 测试覆盖: ...

---

## 6. Completion Report (Improved)
Include:
- Task table: status, commit(s), TDD yes/no
- Acceptance criteria mapping:
  - Given/When/Then → Evidence (test name / command / output snippet)
- Files changed
- Tests run (commands)

---

## 7. Mark Completion
Update the markdown checkboxes:
- TASK [ ] → [x]
- US [ ] → [x]
Commit checkbox changes with the final story commit (or with each TASK, consistent with repo convention).
