# Test Case Best Practices (Module-Oriented)

This reference aligns with `references/test-case-arrange.md` and captures practical agile testing standards.

## 1. Source of Truth

- Current behavior truth lives in `tests/<feature>/`.
- Stories/sprints are traceability layers, not primary test storage.
- Historical behavior is tracked by Git history/tags, not by keeping obsolete tests active.

## 2. Traceability and Change Control

- Every active test links to explicit requirement identifiers (`US/REQ/AC/NFR`).
- Story updates must include `Test Changes` (`Added/Modified/Removed`).
- `governance/traceability-matrix.md` must be kept in sync.

## 3. One Test, One Contract

- One `test_id` per file, one stable behavior contract per test.
- Parameterized variants are allowed inside one test file matrix when assertion logic is the same.
- Avoid duplicate behavior contracts across multiple Test IDs.

## 4. Lifecycle Governance

Use explicit lifecycle states:
- `draft`
- `active`
- `deprecated`
- `archived`

Rules:
- Only `active` tests participate in blocking suites.
- Deprecated/archived tests must be removed from blocking execution lists.

## 5. Risk-Based Prioritization

- Prioritize high business impact and high failure likelihood first.
- Critical-path flows must be represented in `smoke` and/or `critical-path` suites.
- Keep suite membership explicit and review it as behavior evolves.

## 6. Test Pyramid Heuristic

- Unit: primary volume (fast, deterministic feedback).
- Integration: moderate volume (contracts/data-flow confidence).
- E2E/manual: focused on critical journeys and high-risk scenarios.

Do not over-invest in slow E2E where unit/integration can validate behavior.

## 7. Definition of Ready / Done

Definition of Ready for test work:
- Requirement source exists.
- Impacted feature/component is clear.
- Priority/risk and owner are clear.

Definition of Done for test work:
- Canonical test files updated.
- Metadata complete.
- Story links + matrix + suites + module execution checklist aligned.

## 8. Flaky Test Policy

- Flaky tests are defects.
- Do not keep flaky tests as release-blocking gates.
- Quarantine unstable tests, assign owner/date, and restore only after stability is demonstrated.

## 9. Writing Quality Rules

- Expected results must be objective and observable.
- Steps should be reproducible for a new team member.
- Preconditions and cleanup must avoid inter-test coupling.
- Use concise, searchable titles and tags.

## 10. Anti-Patterns

- Sprint-folder test files as current truth.
- Rewriting `Done` stories to represent new behavior.
- Keeping obsolete behavior tests active after rule changes.
- Large mixed tables that hide ownership and change history.

## References

- `references/test-case-arrange.md`
- `assets/templates/test-case-template.md`
- `assets/templates/EXEC-module-template.md`
