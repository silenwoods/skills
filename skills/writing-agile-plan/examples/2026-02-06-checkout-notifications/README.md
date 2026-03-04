# Checkout Notifications Agile Plan (Example)

This example shows how to split a feature plan into independent sprint files.

- Sprint 01 file: `sprint-01.md`
- Sprint 02 file: `sprint-02.md`

Ordering logic:
- Sprint 01 delivers foundations (event model + user preference management).
- Sprint 02 builds channel delivery and observability on top of Sprint 01 outputs.

Continuity rule for follow-up planning:
- If this initiative gets new scope later, append files in this same directory starting from `sprint-03.md`.
- Continue story IDs from `US-05` and task prefixes from `TASK-05.*` (do not reset to `US-01` / `TASK-01.*`).

Template authority:
- All user stories in sprint files follow `resources/user-story-template.md` (relative to skill root).
