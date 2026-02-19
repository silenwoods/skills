---
name: writing-test-cases
description: Use when sprint or user-story test artifacts must be written/reviewed in markdown with requirement traceability, risk-based priority, and standardized storage under sprint-specific testcases-sp-XX directories
---

# Writing Test Cases

## Overview

Generate or review execution-ready test cases from a sprint file or a single user story using consistent quality gates: requirement traceability, risk-based priority, and measurable pass/fail criteria.

**Announce at start:** "I'm using the writing-test-cases skill to generate/review sprint and user-story test cases."

**Required resources (read before writing):**
- Sprint template: `assets/templates/TC-sprint-template.md`
- Story template: `assets/templates/TC-US-template.md`
- Regression checklist template: `assets/templates/EXEC-sprint-template.md`

In Generation Mode, always read the relevant template first.

## Trigger Format

```
write test cases for <sprint-xx|US-xx> from <path/to/source.md>
review test cases <path/to/testcases-sp-xx/TC-*.md> against <path/to/source.md>
review test cases <path/to/testcases-sp-xx/EXEC-sprint-xx-regression.md> against <path/to/source.md>
```

Examples:

- `write test cases for sprint-02 from docs/sprints/2026-02-06-safechat-im/sprint-02.md`
- `write test cases for US-25 from docs/sprints/2026-02-06-safechat-im/sprint-02.md`
- `review test cases docs/sprints/2026-02-06-safechat-im/testcases-sp-02/TC-US-25.md against docs/sprints/2026-02-06-safechat-im/sprint-02.md`
- `review test cases docs/sprints/2026-02-06-safechat-im/testcases-sp-02/EXEC-sprint-02-regression.md against docs/sprints/2026-02-06-safechat-im/sprint-02.md`

## When to Use

Use this skill when:
- A sprint file (for example `sprint-02.md`) must be converted into test cases.
- A specific user story (for example `US-25`) needs isolated test cases.
- Existing markdown test cases need a structured quality review before implementation or release.

Do not use this skill for:
- Exploratory-only sessions with no persistent artifact.
- Low-value throwaway prototypes.

## Test Case Type Taxonomy

| Type Code | Meaning |
|---|---|
| `FUNC` | Functional / happy path |
| `NEG` | Negative / invalid input |
| `BND` | Boundary / edge values |
| `ERR` | Error handling |
| `RCV` | Recovery / resilience |
| `SEC` | Security |
| `PERF` | Performance |
| `COMP` | Compatibility |
| `I18N` | Localization / internationalization |
| `A11Y` | Accessibility (WCAG compliance, screen reader, keyboard navigation) |

`API`, `Integration`, `E2E`, and `Contract` belong to the `Automation Candidate` level, not `Type Code`.

## Output Naming and Storage Rules

### File names
- Sprint-level file: `TC-sprint-xx.md` (example: `TC-sprint-02.md`) — serves as the sprint test plan index and container for cross-user-story/sprint-level scenarios.
- User-story-level file: `TC-US-xx.md` (example: `TC-US-25.md`) — for scenarios scoped to a single user story.
- Regression execution checklist: `EXEC-sprint-xx-regression.md` (example: `EXEC-sprint-02-regression.md`) — generated after test cases to define regression execution order, with all `P0` cases listed before `P1`.

### Mandatory storage directory
- Test case files MUST be stored in a sprint-specific subdirectory: `testcases-sp-<2-digit-sprint>`.
- The regression execution checklist file MUST be stored in the same sprint-specific subdirectory.
- Example: for `sprint-02`, output directory is `testcases-sp-02`.
- If the target directory does not exist, create it before writing files.
- Always normalize sprint numbers in directory/file names to two digits (`02`, not `2`), including derived sprint numbers.
- Sprint number resolution:
  - Source is `sprint-xx.md` -> use `xx`.
  - Target is `US-xx` from a sprint file (`sprint-yy.md`) -> use `yy`.
  - Source is standalone `US-xx.md` -> derive sprint number from source path/context if present (for example, parent sprint doc or directory naming).
  - If sprint number cannot be resolved, stop and request clarification before writing artifacts.

### Path mapping
- Source sprint file: `<source_dir>/sprint-xx.md`
  Outputs:
  - `<source_dir>/testcases-sp-xx/TC-US-<story-number>.md` for each in-scope user story's single-story test cases.
  - `<source_dir>/testcases-sp-xx/TC-sprint-xx.md` for sprint-level index and cross-user-story test cases.
  - `<source_dir>/testcases-sp-xx/EXEC-sprint-xx-regression.md` for prioritized regression execution order (`P0` first, then `P1`) across the sprint in-scope files.
- Source user story file: `<source_dir>/US-xx.md`
  Outputs:
  - `<source_dir>/testcases-sp-<derived-sprint>/TC-US-xx.md`
  - `<source_dir>/testcases-sp-<derived-sprint>/EXEC-sprint-<derived-sprint>-regression.md` (update with current target story only; include only this `US-xx` `P0/P1` cases).
- User story defined inside sprint file: `<source_dir>/sprint-xx.md` + `US-xx`
  Outputs:
  - `<source_dir>/testcases-sp-xx/TC-US-xx.md`
  - `<source_dir>/testcases-sp-xx/EXEC-sprint-xx-regression.md` (update with current target story only; include only this `US-xx` `P0/P1` cases).

### Scenario-to-file placement rule (mandatory)
- If a test scenario verifies behavior within exactly one user story, place it in that story's `TC-US-xx.md`.
- If a test scenario depends on two or more user stories, or validates sprint-level orchestration, place it in `TC-sprint-xx.md`.
- In `TC-US-xx.md`, keep scope isolated to one story: each case should reference only that story's `AC/NFR`. If the scenario must reference another story's requirement, move it to `TC-sprint-xx.md`.
- Do not place single-story scenarios in `TC-sprint-xx.md`.
- Do not duplicate the same scenario in both files; keep one owner file and reference related IDs from the other artifact when needed.

### ID normalization rules
- Sprint TC ID: `TC-SP<2-digit-sprint>-<TYPE>-<3-digit-seq>` (example: `TC-SP02-FUNC-001`).
- Story TC ID: `TC-US<story-number>-<TYPE>-<3-digit-seq>` (example: `TC-US25-NEG-003`).
- In templates, `XX` is a placeholder. Replace it with real sprint/story numbers before handoff.
- AC IDs should be stable and explicit (`AC-01`, `AC-02`, ...).
- When non-functional requirements are explicit in source docs, use stable IDs (`NFR-01`, `NFR-02`, ...).
- Risk IDs should be stable (`R-01`, `R-02`, ...).
- Keep one TC ID format per file. Do not mix styles like `TC-US-25-*` and `TC-US25-*`.

## Risk Scoring Policy

Use a simple numeric policy unless the project already defines one:
- Impact: `1=Low`, `2=Medium`, `3=High`
- Likelihood: `1=Low`, `2=Medium`, `3=High`
- Risk score: `Impact x Likelihood` (`1..9`)
- Priority mapping:
  - `7-9 => P0` (Critical - Blocker)
  - `5-6 => P1` (High - Major)
  - `3-4 => P2` (Medium - Minor)
  - `1-2 => P3` (Low - Trivial)

If business priority intentionally overrides score mapping, record the rationale.

## Workflow

### Mode Selection

- Use **Generation Mode** when the trigger starts with `write test cases for ...`.
- Use **Review Mode** when the trigger starts with `review test cases ... against ...`.

### Generation Mode

### 0) Preflight Validation

- Verify the source file exists and is readable.
- Confirm the file contains the target sprint or user story.
- Identify all in-scope requirement IDs (`AC`/`NFR`).
- For sprint-level triggers (target is `sprint-xx`, not a single `US-xx`), enumerate all in-scope user stories and precompute target files:
  - one `TC-US-xx.md` per in-scope story,
  - one `TC-sprint-xx.md` as the sprint test plan index and container for cross-story scenarios,
  - one `EXEC-sprint-xx-regression.md` as the regression execution checklist (`P0` first, then `P1`).
- For user-story triggers (target is `US-xx`), precompute:
  - one `TC-US-xx.md` for the target story,
  - one `EXEC-sprint-xx-regression.md` scoped to the target story only (`P0` first, then `P1`).
- Resolve sprint number early and compute target directory `testcases-sp-<2-digit-sprint>`.
- **Check for existing test artifacts** in the resolved `testcases-sp-<2-digit-sprint>/` directory to avoid duplication.
- If a target artifact already exists, update it in place (do not fork duplicate files), increment version, and preserve stable TC IDs unless requirement semantics changed. During updates, prune obsolete cases: remove tests for deprecated features, merge redundant cases, and downgrade or delete low-value cases that have never failed and carry high maintenance cost. Apply the same update-in-place rule to `EXEC-sprint-xx-regression.md`, keeping its scope aligned to trigger type (sprint-wide for `sprint-xx`, target-story-only for `US-xx`).
- If no testable requirement IDs are present (`AC` and `NFR` both absent), do not invent them; stop and request clarification — there is no test basis.
- If functional ACs are missing but explicit NFRs exist, proceed with NFR-driven scope and record the AC gap in Open Questions.
- If SOME acceptance criteria are ambiguous, do not invent the unclear ones; proceed with clear ACs, record ambiguous ones in Open Questions, and flag partial coverage in the Handoff Summary.
- Check for related design/requirements docs referenced in the source.
- For non-AC context gaps (environment details, test data, tooling), state assumptions explicitly and proceed.

### 1) Parse and Understand Source

- Read the source sprint or user story file in full.
- Extract:
  - Story/sprint IDs and titles.
  - Module/feature context when explicitly provided in source docs.
  - Functional requirements (`AC-xx`, prefer Given/When/Then if present).
  - Non-functional requirements (`NFR-xx`) when explicitly documented.
  - Dependencies and constraints.
  - Environment notes (platforms, API endpoints, auth model, locales, device matrix if mobile).
- For each explicit NFR, capture measurable pass criteria from source docs (latency/error rate/accessibility conformance level/etc.). If criteria are missing, record an Open Question instead of inventing thresholds.
- Collect supplementary context from related docs: `docs/requirements`, `docs/design`, `docs/design/specs`, `docs/design/proto`, or any paths referenced in the source.

### 2) Scope and Test Planning

- For each in-scope requirement ID (`AC`/`NFR`), draft candidate test ideas (what to verify, expected coverage types).
- For sprint-level triggers, classify each candidate scenario before writing:
  - **Story-local** (single `US-xx`) -> owner file is `TC-US-xx.md`.
  - **Cross-story / sprint-level** (multiple `US-xx` or sprint orchestration) -> owner file is `TC-sprint-xx.md`.
- Apply test design techniques to identify cases systematically:
  - **Equivalence Partitioning:** Divide inputs into valid/invalid classes. Test one representative value from each.
  - **Boundary Value Analysis:** Test at boundaries (min, max, min-1, max+1).
  - **Decision Tables:** Map complex business logic combinations.
  - **State Transition Testing:** Verify lifecycle changes (e.g., Pending -> Approved -> Rejected).
  - **Pairwise/Combinatorial:** Optimize multi-parameter configurations.
- **Technique Selection Guide** — match technique to the AC characteristic:
  - Input fields with defined ranges → **EP + BVA** (e.g., age 0–150, price > 0).
  - Multi-condition business rules → **Decision Table** (e.g., discount rules based on tier + cart value + coupon).
  - Entity lifecycle / status flows → **State Transition** (e.g., Order: Draft → Paid → Shipped → Delivered).
  - Configuration matrices (browser × OS × locale) → **Pairwise** to reduce combinatorial explosion.
  - Combine techniques when an AC spans multiple characteristics (e.g., a payment form needs EP for amount + State Transition for order status).
- **Negative Test Derivation** — systematically derive negative cases for each AC:
  - **Missing / empty:** Omit required fields, send null/undefined.
  - **Wrong type:** String where number expected, object where array expected.
  - **Out of range:** Below minimum, above maximum, zero, negative.
  - **Malicious input:** SQL injection strings, XSS payloads, path traversal, oversized payloads.
  - **Unauthorized:** Valid request from wrong role/user, expired token, missing auth header.
  - **Duplicate operations:** Submit same action twice rapidly, re-process already-processed item.
  - **Concurrent conflicts:** Two users editing same resource, race conditions on shared state.
  - Not all categories apply to every AC — select the relevant subset.
- **Data Strategy:** Identify data needs (e.g., "User with expired subscription"). Plan to use placeholders like `{{EXPIRED_USER}}` rather than hardcoding names.

### 3) Risk-Based Prioritization

- Score each scenario by impact x likelihood.
- Assign priority (`P0`, `P1`, `P2`, `P3`).
- Ensure `P0/P1` cover critical path, auth/security, and data integrity.
- After each AC has baseline happy-path coverage, prioritize `NEG/BND/ERR/RCV` cases before adding extra positive variants.

### 4) Design Coverage

- Include positive, negative, boundary, error-handling, and recovery flows.
- Add non-functional coverage only when relevant: performance, security, accessibility (A11Y/WCAG), compatibility, localization.
- For mobile/client features, include offline/poor-network and app lifecycle transitions when applicable.
- Explicitly separate UI tests from API tests where possible.
- For NFR-related tests (especially PERF/SEC/A11Y), expected outcomes must be measurable and auditable; avoid qualitative wording such as "fast enough" or "looks accessible".
- **Sprint scope placement discipline:** Place all story-local scenarios in their corresponding `TC-US-xx.md`. Reserve `TC-sprint-xx.md` for cross-story integration seams (e.g., US-25 adds to cart, US-26 checks out) and sprint-level orchestration checks only.

### 5) Write Cases with Templates

- Read the appropriate template first:
  - `assets/templates/TC-US-template.md` for story-local scope.
  - `assets/templates/TC-sprint-template.md` for cross-story/sprint-level scope.
  - `assets/templates/EXEC-sprint-template.md` for regression execution checklist.
- Follow the template structure exactly.
- For sprint-level triggers, generate in this order:
  1) `TC-US-xx.md` files for each in-scope story's local scenarios.
  2) `TC-sprint-xx.md` to index the story files and contain cross-story/sprint-level scenarios. If no cross-story/sprint-level scenarios exist, keep the index section and mark sprint-level scenario sections as `N/A` (do not fabricate cases).
  3) `EXEC-sprint-xx-regression.md` with sprint in-scope `P0/P1` cases only, ordered `P0` then `P1`.
- For user-story triggers, generate in this order:
  1) `TC-US-xx.md` for the target story.
  2) `EXEC-sprint-xx-regression.md` with only the current `US-xx` `P0/P1` cases, ordered `P0` then `P1`.
- Build traceability as cases are finalized:
  - In `TC-US-xx.md`: map story-local `AC/NFR` to `TC-US...` IDs.
  - In `TC-sprint-xx.md`: map cross-story/sprint-level `AC/NFR` to `TC-SP...` IDs, and reference related `TC-US...` IDs where needed.
- Fill context/search metadata when available from source docs:
  - `Module/Feature` and `Test Environment` at file level.
  - `Keywords/Tags` per test case row (prefer 2-5 concise, domain-relevant terms).
- For each TC row, include a concise `Title` that is verb-led and searchable (for example, "Reject expired token during wallet login").
- Keep execution-tracking fields in the artifact (`Actual Result`, `Execution Result`, `Defect ID`, `Executor`, `Executed At`, `Evidence`) as optional runtime metadata; fill them only when execution happens.
- **Step vs. Result Separation:**
  - **Steps:** Strictly actions (Click, Enter, Select, Call API). No verification verbs here.
  - **Expected Results:** Strictly verifications (Verify, Check, Validate, Assert).
- **Test Data Abstraction:** Use abstract placeholders (e.g., `{{VALID_USER_EMAIL}}`, `{{INVALID_PASSWORD}}`) instead of hardcoded strings unless the specific string is the test case (e.g., "Testing 'admin' username").
- Keep steps atomic and reproducible (aim for 3-8 steps per case).
- **Priority-Ordered Listing:** Within each test case table, list cases in priority order (P0 first, then P1, P2, P3) so reviewers and executors focus on critical paths immediately.
- Save output into the mandatory `testcases-sp-<2-digit-sprint>/` subdirectory.
- After finishing TC files, generate/update `EXEC-sprint-xx-regression.md` from the current sprint's test cases:
  - Include only `P0` and `P1` cases for regression execution ordering (unless stakeholder explicitly requests broader scope).
  - Scope by trigger type: sprint-level trigger includes sprint in-scope files; user-story trigger includes only current target `US-xx`.
  - Order must be strict: all `P0` entries first, then all `P1` entries.
  - Within each priority block, sort deterministically by `Owner File` then `TC ID`.
  - Deduplicate by `TC ID`: keep exactly one row per TC ID.
  - Each entry must reference its source TC ID and owner file (`TC-US-xx.md` or `TC-sprint-xx.md`) so execution remains traceable.

### 6) Quality Gate Before Handoff

- **Forward Traceability:** Every in-scope requirement (`AC`/`NFR`) maps to at least one TC across the generated file set (`TC-US...` + `TC-sprint...`).
- **Backward Traceability:** Every TC maps to at least one documented requirement ID (`AC` or `NFR`).
- **Risk Traceability:** Every `P0/P1` risk has at least one mitigating TC linked in the risk table.
- **Placement Correctness:** Story-local scenarios exist only in `TC-US-xx.md`; `TC-sprint-xx.md` contains only cross-story/sprint-level scenarios.
- **US File Isolation:** In each `TC-US-xx.md`, all scenarios map only to that story's `AC/NFR`; cross-story scenarios are moved to `TC-sprint-xx.md`.
- **Sprint Split Completeness (sprint input only):** Every in-scope story has a dedicated `TC-US-xx.md` file (new or updated).
- **No Forced Cross-Story Cases:** When no cross-story/sprint-level requirement exists, `TC-sprint-xx.md` keeps the story index and marks sprint-level scenario sections as `N/A` instead of inventing scenarios.
- **Title Quality:** Every TC has a concise, searchable title that clearly states the verification intent.
- **Metadata Completeness:** `Module/Feature` and `Test Environment` are filled when available from source docs, otherwise explicitly marked `N/A`.
- **Tag Quality:** Every TC row has concise, searchable `Keywords/Tags` aligned to scenario intent.
- **Action/Verification Split:** Verify no "Check" or "Ensure" verbs exist in the Steps column.
- **Data Abstraction:** Confirm no hardcoded production data or personal data (PII).
- **Independence:** Verify test cases do not rely on the state left by a previous test case; cleanup notes present for state-modifying tests.
- **Completeness:** Every test case has clear preconditions, data, and pass/fail oracle.
- **NFR Measurability:** PERF/SEC/A11Y/I18N expectations use explicit thresholds or objective criteria from requirements.
- **Evidence Specification:** UI/interaction/animation test cases include expected evidence type in Expected Result (screenshot, video, log assertion).
- **Smoke Subset:** At least one case per critical-path AC tagged with `Smoke` in `Keywords/Tags` for rapid deployment checks.
- **Execution Metadata Consistency (if filled):** `Execution Result` values are from `Pass/Fail/Blocked/Not Executed/N/A`; failed executions include `Defect ID`; executed `P0/P1` cases include evidence path when required.
- **Regression Checklist Presence (Generation Mode):** `EXEC-sprint-xx-regression.md` exists under `testcases-sp-xx/`.
- **Regression Checklist Ordering (Generation Mode):** Checklist contains all required `P0/P1` entries in strict order (`P0` block first, `P1` block second), with no misplaced priority.
- **Regression Checklist Scope (Generation Mode):** Scope matches trigger type (`sprint-xx` => sprint in-scope; `US-xx` => target story only).
- **Regression Checklist Traceability (Generation Mode):** Every checklist item maps to an existing TC ID in `TC-US-xx.md` or `TC-sprint-xx.md`.
- **Regression Checklist Determinism (Generation Mode):** Entries are deduplicated by `TC ID` and stably ordered (`Owner File` then `TC ID` inside each priority block).
- **Cleanup:** No placeholder token such as `XX` remains in IDs or file metadata.

### Review Mode

When trigger is `review test cases ... against ...`, do not regenerate test cases first. Evaluate the existing artifact with the same quality gates:

1. Validate input files:
   - Target artifact exists and matches naming/storage conventions (`TC-*.md` or `EXEC-sprint-xx-regression.md`).
   - Source file exists and contains referenced AC/NFR IDs.
2. Run the quality gate checklist from Step 6 against the existing file.
   - For `EXEC-sprint-xx-regression.md`, focus on checklist-specific gates: presence, ordering, scope, traceability, and determinism.
3. Record findings by severity:
   - `Critical`: Missing traceability for P0/P1 scope, fabricated requirements, placement violations (single-story scenario in `TC-sprint-xx.md` or cross-story scenario in `TC-US-xx.md`), incorrect `EXEC` scope for trigger type, invalid `P0 -> P1` ordering in `EXEC`, or non-verifiable expected results on release-critical paths.
   - `Major`: Wrong priority/risk linkage, unclear preconditions, cleanup omissions causing state leakage.
   - `Minor`: Wording/style issues that do not block execution.
4. For each finding, provide:
   - `Location` (section/table row),
   - `Evidence` (what violates which rule),
   - `Fix Recommendation` (specific rewrite action).
5. If requested to fix, patch in place and re-run review checks until no Critical/Major remain (or explicitly accepted as risk).

## Test Case Design Rules

- **30-Second Comprehension:** Every test case must pass the "30-second rule" — a new team member picking up the case should understand *what to test*, *how to test it*, and *what counts as passing* within 30 seconds of reading. If a case requires re-reading or cross-referencing to understand, simplify it.
- **Use Deterministic Wording:** Avoid ambiguous verbs such as "works correctly", "as expected", or "properly".
- **Observability:** Expected results must be observable in UI/API/log/event/state.
- **Single Assertion Theme:** Prefer one verification goal per case; split when a case becomes too broad.
- **Stable IDs:** Keep IDs stable (`TC-US25-FUNC-001`, `TC-SP02-NEG-003`).
- **Reproducibility:** Steps must be clear enough for a new team member to execute without asking questions.
- **Preconditions:** Describe system state (e.g., "User A exists and has 0 balance"), not just "logged in".
- **No Fabrication:** Do not invent requirements, APIs, or behaviors not present in the source or referenced docs.
- **Requirement Mapping:** Every test case must map to at least one documented requirement ID (`AC-xx` or `NFR-xx`).
- **Story Isolation:** In `TC-US-xx.md`, each case should map only to that story's requirements; cross-story flows belong to `TC-sprint-xx.md`.
- **Case Titles:** Use concise, verb-led titles with domain keywords so cases are searchable and scannable.
- **Coverage Emphasis:** After baseline happy-path coverage is present, prioritize negative/boundary/error/recovery cases because they catch most release defects.
- **Keywords/Tags:** Use 2-5 comma-separated keywords per test case (e.g., `payment, checkout, negative, api`). This enables searchability and filtering across the test suite.
- **Automation Tagging:** Mark automation candidates (`Yes/No`) with level (`API`, `Integration`, `E2E`, `Contract`).
- **Negative Testing:** For error cases, verify *both* the error message *and* that the state did not change (e.g., "Error 'Invalid ID' shown AND record was not deleted from DB").
- **Post-conditions / Cleanup:** When a test case modifies shared state (creates records, changes settings, consumes limited resources), document the expected post-condition and required cleanup action so subsequent tests start from a known state. Format: add a Cleanup note in the Preconditions cell (e.g., "Preconditions: User A exists with balance 100 | Cleanup: Reset balance to 100 after test").
- **Smoke Test Tagging:** Mark a minimal subset of P0 test cases that cover the critical path with a `Smoke` tag in the `Keywords/Tags` column (e.g., `Smoke, login, critical-path`). This subset should be executable in under 15 minutes for quick deployment verification.
- **Execution Status Vocabulary:** When execution records are filled, use only `Pass`, `Fail`, `Blocked`, `Not Executed`, or `N/A`.
- **Evidence Specification:** For UI/interaction/animation scenarios, state the *expected evidence type* in the Expected Result column (e.g., "Screenshot: success toast visible", "Video: drag-and-drop animation completes smoothly"). This tells executors what to capture *before* execution, not just after a failure.
- **Defect/Evidence Linkage:** For executed failures, record `Defect ID`; for executed P0/P1 cases, keep evidence path (screenshot/video/log/report) when required by project policy.
- **Automation Decision Criteria:** Use these heuristics to decide the Automation Candidate column:
  - **Automate** (`Yes`): Stable requirements, runs frequently (regression/CI), data-intensive, cross-browser/cross-platform, pure API validation, deterministic pass/fail.
  - **Manual** (`No`): Exploratory in nature, UX/visual judgment required, one-time setup verification, rapidly changing requirements, low ROI (rarely run + high maintenance cost).

## Definition of Done

Generation output is done only when:
- Required markdown file(s) exist with the correct naming format.
- File path is under a `testcases-sp-<2-digit-sprint>/` subdirectory.
- No placeholder token such as `XX` remains in IDs or file metadata.
- Context metadata (`Module/Feature`, `Test Environment`) is filled when known, otherwise explicitly marked `N/A`.
- Traceability matrix is complete for all in-scope `AC/NFR`.
- For sprint-level triggers, each in-scope story has a `TC-US-xx.md` file and story-local scenarios are not stored in `TC-sprint-xx.md`.
- For sprint-level triggers, `TC-sprint-xx.md` is present and contains the index of story-level files.
- `EXEC-sprint-xx-regression.md` is present in the same `testcases-sp-xx/` directory and ordered `P0` first, then `P1`.
- `EXEC-sprint-xx-regression.md` scope matches trigger type (`sprint-xx` => sprint in-scope; `US-xx` => target story only).
- Critical path has `P0/P1` coverage.
- Risk table includes impact, likelihood, score, and priority.
- Every `P0/P1` risk is linked to at least one mitigating TC.
- Every item in `EXEC-sprint-xx-regression.md` maps to an existing `TC-US...` or `TC-SP...` ID.
- `EXEC-sprint-xx-regression.md` has no duplicate TC IDs and uses stable order (`Owner File` then `TC ID` inside each priority block).
- Risks, assumptions, and out-of-scope notes are documented.

Review output is done only when:
- Reviewed file(s) and source file(s) are explicitly listed.
- Findings are classified by `Critical/Major/Minor` with location and evidence.
- All `Critical`/`Major` findings are either fixed or explicitly marked as accepted risk by stakeholders.
- Coverage and risk-impact summary is included.

## Handoff Summary

After generating test case files, report:
- Files produced/updated (path and scope).
- For sprint-level triggers, include split summary:
  - Story-local files: list of `TC-US-xx.md`.
  - Sprint file: `TC-sprint-xx.md` (index + cross-story/sprint-level tests, or `N/A` in scenario sections when no such scope exists).
- Regression execution checklist: `EXEC-sprint-xx-regression.md` (confirm ordering `P0 -> P1`, report checklist scope by trigger type, and checklist item count by priority).
- Total test case count, broken down by type and priority.
- Requirement coverage status (`AC/NFR` all mapped, or gaps noted).
- Top risks and their mitigating test cases.
- Open questions or assumptions requiring stakeholder input.

After reviewing existing test case files, report:
- Files reviewed (path and scope).
- Finding count by severity (`Critical/Major/Minor`).
- Coverage/risk gaps that block release confidence.
- Concrete fixes applied (if any) and remaining accepted risks.

## Resources

- Best-practice notes: `references/test-case-best-practices.md`
- Sprint template: `assets/templates/TC-sprint-template.md`
- Story template: `assets/templates/TC-US-template.md`
- Regression checklist template: `assets/templates/EXEC-sprint-template.md`
