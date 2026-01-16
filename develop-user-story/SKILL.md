---
name: develop-user-story
description: Develop, test, verify, and git commit a user story with or without sub-tasks from a markdown file. Use when user says "develop US-XX from path/to/file.md" or similar requests to implement a user story.
---

# Develop User Story

Develop a user story from a markdown file, including implementation, testing, marking completion, and git commits.

## Trigger Format

```
develop <STORY_ID> from <path/to/userstories.md>
```

Example: `develop US-01 from docs/strategy/polymarket-leap-hedge/userstories.md`

## User Story Format

Stories follow this markdown structure:

```markdown
### [ ] US-XX 标题

- 角色：...
- 叙述：...
- 优先级：P0/P1/P2
- 估算：X SP
- 依赖：...
- 验收标准：
  - Given ...
  - When ...
  - Then ...
- [ ] TASK-XX.1 子任务描述
  - 估算：Xh
  - DoD：...
- [ ] TASK-XX.2 ...
```

## Workflow

### 1. Parse and Load Story

1. Read the specified markdown file
2. Find the story by ID (e.g., `US-01`)
3. Extract: title, acceptance criteria, sub-tasks (if any), DoD for each task

### 2. Execute Based on Structure

**If NO sub-tasks:**

```
Read story → Implement → Run tests → Completion Report → Mark [x] → Git commit
```

**If HAS sub-tasks:**

```
For each sub-task:
    Implement based on DoD → Run tests → Mark sub-task [x] → Git commit

Test full user story against acceptance criteria
Output Completion Report
Mark user story [x]
Git commit
```

### 3. Implementation Guidelines

- Follow the 验收标准 (Given/When/Then) for the user story
- Follow the DoD for each sub-task
- Write comprehensive tests as appropriate:
  - Unit tests for isolated logic
  - Integration tests for component interactions
  - E2E tests if the story requires it
- Commit test code together with implementation

### 4. Testing

Auto-detect and run appropriate test command:
- Python: `pytest`
- Node.js: `npm test` or `yarn test`
- Rust: `cargo test`
- Go: `go test`
- Or project-specific command from `Makefile`, `package.json`, etc.

### 5. Completion Report

Before the final user story commit, output a completion report:

```markdown
**US-XX <title>** 已完成！

## 总结

### 完成的子任务

| 任务 | 状态 | 提交 |
|------|------|------|
| TASK-XX.1: <description> | ✅ | `<commit-hash>` |
| TASK-XX.2: <description> | ✅ | `<commit-hash>` |
| ... | ... | ... |

### 验收标准达成

- **Given** <condition>
- **When** <action>
- **Then** <result> ✅

### 新增/修改文件

| 文件 | 变更 |
|------|------|
| `path/to/file.rs` | <brief description> |
| ... | ... |

### 测试覆盖

- **X 个单元测试全部通过**
  - <test category 1>
  - <test category 2>
```

### 6. Mark Completion

Update the markdown file:
- Change `[ ]` to `[x]` for completed sub-tasks
- Change `[ ]` to `[x]` for completed user story

### 7. Git Commit Format

**For sub-task:**
```
完成 TASK-XX.X: <sub-task description>
```

**For user story (after all sub-tasks done):**
```
完成 US-XX: <story title>

验收标准达成:
- Given ...
- When ...
- Then ...

完成的子任务:
- TASK-XX.1: ...
- TASK-XX.2: ...

测试覆盖:
- X 个单元测试全部通过
```

## Example Session

User: `develop US-01 from docs/userstories.md`

1. Read `docs/userstories.md`, find `US-01`
2. Story has 3 sub-tasks: TASK-01.1, TASK-01.2, TASK-01.3
3. Implement TASK-01.1 → test → mark `[x]` → commit `完成 TASK-01.1: 定义策略配置结构体...`
4. Implement TASK-01.2 → test → mark `[x]` → commit `完成 TASK-01.2: 注册 StrategyFactory...`
5. Implement TASK-01.3 → test → mark `[x]` → commit `完成 TASK-01.3: 补充策略文档条目...`
6. Verify full story against acceptance criteria
7. Output Completion Report to markdown file US-01-completion-report.md (summary table with tasks, commits, files, tests)
8. Mark US-01 `[x]` → commit `完成 US-01: 策略注册与配置接入`
