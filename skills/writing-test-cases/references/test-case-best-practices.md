# Test Case Best Practices Reference

This skill applies widely accepted practices from major testing standards and industry documentation.

## Core Principles Adopted

1. 30-second comprehension
- Every test case must pass the "30-second rule": a new team member should understand what to test, how to test, and what counts as passing within 30 seconds of reading.
- If understanding a case requires re-reading or cross-referencing other documents, simplify it.

2. Requirement traceability
- Every in-scope requirement (`AC`/`NFR`) should be linked to one or more test cases.
- Prevents untested scope and supports audit/review.

3. Risk-based testing
- Prioritize scenarios by business impact and likelihood of failure.
- Ensure high-risk paths are validated first.

4. Scenario clarity
- Use explicit preconditions, steps, test data, and expected results.
- Keep pass/fail decision objective and reproducible.
- **Separation of Concerns:** Steps are strictly actions (Click, Enter, Select). Expected Results are strictly verifications (Verify, Check, Validate).

5. Balanced coverage
- Include positive, negative, boundary, and exception/recovery scenarios.
- Add non-functional tests only when tied to story scope and risk.
- Use measurable outcomes for non-functional checks (thresholds or objective compliance criteria).

6. Reviewability and maintainability
- Stable case IDs, consistent naming, and duplicate control.
- Track automation candidates to accelerate regression building.
- Add concise, searchable `Keywords/Tags` (typically 2-5 per case) to improve filtering and triage.
- **Data Abstraction:** Use placeholders (e.g., `{{VALID_USER}}`) instead of hardcoded data to ensure tests are environment-agnostic.

7. Post-conditions and test independence
- Document expected post-conditions and cleanup actions for state-modifying tests.
- Ensures subsequent tests start from a known state regardless of execution order.
- Aligns with IEEE 29119 test case documentation standard.

8. Automation decision criteria
- **Automate:** Stable requirements, frequent execution (regression/CI), data-intensive, cross-browser/cross-platform, pure API, deterministic.
- **Keep manual:** Exploratory, UX/visual judgment, one-time verification, rapidly changing requirements, low ROI.

9. Structured review mode
- Review existing test artifacts against source requirements before release.
- Classify findings by severity (`Critical/Major/Minor`) and provide location + evidence + concrete fix action.

10. Sprint artifact split discipline
- For sprint inputs, keep single-story scenarios in `TC-US-xx.md` per story.
- Keep each `TC-US-xx.md` isolated to that story's requirements only; move any multi-story scenario to `TC-sprint-xx.md`.
- Use `TC-sprint-xx.md` to index all story files and contain cross-story/sprint-level scenarios only.
- If no cross-story/sprint-level scenarios exist, keep the index and mark sprint-level scenario sections as `N/A` instead of inventing test cases.
- Avoid duplicating the same scenario across story-level and sprint-level files.

11. Execution readiness metadata
- Keep a concise, searchable title for each test case row.
- Keep context metadata fields (`Module/Feature`, `Test Environment`) populated from source docs; when unavailable, mark `N/A` explicitly.
- Maintain optional execution metadata fields (`Actual Result`, `Execution Result`, `Defect ID`, `Executor`, `Executed At`, `Evidence`) in artifacts for test-run traceability.
- When execution metadata is filled, failed cases should link `Defect ID`; executed high-priority (`P0/P1`) cases should keep evidence path when required by policy.

12. Evidence specification for UI/interaction scenarios
- For test cases involving UI interactions, animations, or visual behavior, specify the expected evidence type in the Expected Result (e.g., "Screenshot: success toast visible", "Video: drag-and-drop completes smoothly").
- This tells executors what to capture during execution, not just after a failure.
- Especially important for interaction, animation, and cross-device compatibility scenarios.

13. Test case lifecycle maintenance
- When updating existing artifacts, prune obsolete cases (deprecated features, superseded tests).
- Merge redundant cases that test essentially the same thing with different wording.
- Downgrade or remove low-value cases that have never failed and carry disproportionate maintenance cost.
- Aim for a lean, high-signal suite rather than exhaustive case count; real-world experience shows roughly 20% of cases catch 80% of defects.

## Suggested Priority Policy

- `P0`: release-blocking core path, security, payment/identity, data consistency.
- `P1`: major business flow or high-usage path.
- `P2`: secondary path, moderate impact.
- `P3`: low-impact edge case.

## Suggested Risk Scoring Model

- Impact: `1=Low`, `2=Medium`, `3=High`
- Likelihood: `1=Low`, `2=Medium`, `3=High`
- Score: `Impact x Likelihood` (`1..9`)
- Mapping:
  - `7-9 => P0`
  - `5-6 => P1`
  - `3-4 => P2`
  - `1-2 => P3`
- If business criticality overrides model output, record the override reason.

## Suggested Case Type Taxonomy

- `FUNC` functional / happy path
- `NEG` negative / invalid input
- `BND` boundary / edge values
- `ERR` error-handling
- `RCV` recovery/resilience
- `SEC` security
- `PERF` performance
- `COMP` compatibility
- `I18N` localization/internationalization
- `A11Y` accessibility (WCAG compliance, screen reader, keyboard navigation)

`API`, `Integration`, `E2E`, and `Contract` are **Automation Levels** (used in the `Automation Candidate` column), not Type Codes.

## Suggested Test Design Techniques

- Equivalence Partitioning (EP): representative values for valid/invalid classes.
- Boundary Value Analysis (BVA): values at and around limits.
- Decision Table Testing: rule combination coverage for multi-condition logic.
- State Transition Testing: valid/invalid status transitions and guard conditions.
- Pairwise/Combinatorial Testing: practical interaction coverage when parameter combinations are large.

### Technique Selection Heuristics

| AC Characteristic | Primary Technique | Example |
|---|---|---|
| Input field with defined range | EP + BVA | Age 0–150, price > 0 |
| Multi-condition business rule | Decision Table | Discount = f(tier, cart value, coupon) |
| Entity lifecycle / status flow | State Transition | Order: Draft → Paid → Shipped → Delivered |
| Configuration matrix | Pairwise | Browser × OS × locale combinations |
| Mixed | Combine techniques | Payment form: EP for amount + State Transition for order status |

### Negative Test Derivation Patterns

Systematically derive negative cases from these categories (select relevant subset per AC):

- **Missing / empty:** Omit required fields, send null or undefined.
- **Wrong type:** String where number expected, object where array expected.
- **Out of range:** Below minimum, above maximum, zero, negative values.
- **Malicious input:** SQL injection, XSS payloads, path traversal, oversized payloads.
- **Unauthorized:** Valid request from wrong role/user, expired or missing auth token.
- **Duplicate operations:** Submit same action twice, re-process already-processed item.
- **Concurrent conflicts:** Two users editing same resource simultaneously, race conditions on shared state.

## Suggested ID Convention

- Sprint-scoped output directory: `testcases-sp-<2-digit-sprint>/` (example: `testcases-sp-02/`)
- Sprint file name: `TC-sprint-<2-digit>.md`
- User story file name: `TC-US-<story-number>.md`
- Placement rule: single-story cases -> `TC-US-...`; cross-story/sprint-level cases -> `TC-sprint-...`
- Sprint test case ID: `TC-SP<2-digit-sprint>-<TYPE>-<3-digit-seq>`
- User story test case ID: `TC-US<story-number>-<TYPE>-<3-digit-seq>`
- AC ID: `AC-01`, `AC-02`, ...
- NFR ID: `NFR-01`, `NFR-02`, ...
- Risk ID: `R-01`, `R-02`, ...

## Suggested Execution Status Vocabulary

- `Pass`: Execution matched expected result.
- `Fail`: Execution did not meet expected result.
- `Blocked`: Execution could not continue due to external dependency/blocker.
- `Not Executed`: Planned but not run yet.
- `N/A`: Not applicable for current scope/release.

## Public References

- ISTQB CTFL v4.0 Syllabus (risk-based testing and test design)
  https://istqb-main-web-prod.s3.amazonaws.com/media/documents/ISTQB_CTFL_Syllabus_v4.0.pdf
- Cucumber docs (Given/When/Then scenario structure)
  https://cucumber.io/docs/gherkin/reference/
- ISO/IEC/IEEE 29119 overview (software testing documentation/process family)
  https://iso25000.com/index.php/en/iso-29119
- WCAG 2.1 Quick Reference (accessibility testing criteria)
  https://www.w3.org/WAI/WCAG21/quickref/
