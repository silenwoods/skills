# Test Case Arrange - AI Summary

Machine-friendly governance for writing and maintaining markdown test cases.
This is the single source of truth for `writing-test-cases`.

## 1. Objective

Build a long-lived agile testing system where:
- tests describe current system behavior,
- user stories describe requirement evolution,
- Git preserves historical versions.

## 2. Non-Negotiable Rules (MUST)

- Organize test cases by feature/module: `tests/<feature>/<module>/`.
- One test case per file: `one test_id -> one markdown file`.
- One primary behavior contract per test case file.
- One YAML frontmatter block per file and exactly one `primary_cover` block.
- Run **delta-first analysis** before writing new files: reconcile existing active TCs first, then create only truly uncovered TCs.
- If behavior changes but the primary contract stays the same, keep the existing `test_id` and update that file instead of creating a duplicate.
- `Done` stories are historical records; do not rewrite old story requirements.
- Story files are traceability records, not storage for test body details.
- Do not store canonical tests in sprint folders.
- Suite structure is independent from sprint storage.
- When new stories change old behavior, existing test cases must be updated or deprecated; do not keep old behavior as `active`.
- One TC file may reference multiple requirement IDs only when they are tightly coupled to the same primary contract.
- Do not mix independent module contracts in one TC file (split into separate TC files, even for one user flow).
- If one requirement spans multiple modules, place the TC in the module that owns the primary decision/assertion boundary.
- `Accepted Gap` is valid only with explicit waiver ticket, owner, and expiry date.
- Unresolved `**GAP**` blocks DoD completion.

## 3. Requirement Unit Model (Story Full-Coverage)

Coverage target is **all verifiable requirements in the story**, not AC-only.

Requirement units can include:
- `AC-*`: acceptance criteria.
- `BR-*`: business rules.
- `EX-*`: error/exception handling rules.
- `NFR-*`: non-functional constraints explicitly required by the story.

If story text is informal, normalize it to atomic requirement units before test design.

## 3a. Mandatory Working Artifacts (Per Impacted Story Set)

Before TC authoring/review is complete, maintain:

1. Requirement Unit Inventory
- Columns: `Story`, `Requirement ID`, `Type`, `Requirement Text`.
- Template: `assets/templates/requirement-unit-inventory-template.md`.
- Recommended path: `governance/coverage/requirement-unit-inventory-<story-set>.md`.

2. Story Delta Reconciliation Table
- Columns: `Requirement Unit`, `Delta (added/changed/removed/unchanged)`, `TC Decision`, `Owner TC ID`.
- Ordering rule: changed/removed reconciliation must be complete before any new TC creation.
- Template: `assets/templates/story-delta-reconciliation-template.md`.
- Recommended path: `governance/coverage/story-delta-reconciliation-<story-set>.md`.

3. Coverage Closure Summary
- Columns: `Story`, `Total Units`, `Covered`, `Superseded`, `Removed`, `Accepted Gap`, `GAP`.
- Gate rule: `GAP` must be `0` before completion unless converted to approved, unexpired `Accepted Gap`.
- Template: `assets/templates/coverage-closure-summary-template.md`.
- Recommended path: `governance/coverage/coverage-closure-summary-<story-set>.md`.

Artifact governance rules:
- Keep all three artifacts in sync with TC changes in the same commit.
- If story scope changes, update inventory first, then delta table, then closure summary.
- Accepted gaps expire automatically; expired accepted gaps must be reported as `GAP`.

## 4. Source of Truth and Layout

- Current behavior truth: `tests/` (module-oriented).
- Requirement evolution truth: `stories/` + `governance/traceability-matrix.md`.
- Historical truth: Git history.

Recommended layout:

```text
tests/
  authentication/
    login/
      TC-AUTH-001.md
    password-policy/
      TC-AUTH-002.md
  payment/
    checkout/
      TC-PAY-001.md

suites/
  smoke.md
  critical-path.md
  regression.md
  risk-based.md
  EXEC-module-<feature>-regression.md

governance/
  traceability-matrix.md
  coverage-report.md
  coverage/
    requirement-unit-inventory-<story-set>.md
    story-delta-reconciliation-<story-set>.md
    coverage-closure-summary-<story-set>.md

stories/
  sprint-XX/
    US-YYY.md
```

### 4a. Module Directory Rules

- Canonical path is `tests/<feature>/<module>/TC-<DOMAIN>-<NNN>.md`.
- `<feature>` and `<module>` use stable kebab-case names from product capability/sub-capability, not sprint names.
- Keep one TC file in exactly one module directory. If architecture changes, move the file and update metadata instead of cloning it.
- Legacy flat files under `tests/<feature>/TC-*.md` are tolerated only for untouched history; when modified, migrate them into a module directory in the same change.
- For cross-module user flows, store the TC under the module that enforces the primary contract; represent other module dependencies in Preconditions/Tags rather than duplicating the TC.

## 5. File Naming and Identity Rules

- Test ID format: `TC-<DOMAIN>-<NNN>`.
- Filename must equal test ID: `TC-<DOMAIN>-<NNN>.md`.
- Exactly one `test_id` per file.
- A `test_id` must map to exactly one canonical file path at any time.
- Parameterized input variants are allowed in one file only when validating the same primary contract.

## 6. Metadata Contract (YAML)

Each test file must include complete metadata per `assets/templates/test-case-template.md`.

Required fields:

```yaml
test_id: TC-AUTH-002                              # unique ID = filename stem
title: Password minimum length validation
feature: authentication                           # maps to tests/<feature>/
module: password-policy                           # maps to tests/<feature>/<module>/
component: password_validation
primary_cover:                                    # one TC = one primary contract
  story: US-305
  requirement_id: AC-1
  requirement_type: AC                            # AC | BR | EX | NFR
covers:                                           # full traceability (current + superseded)
  - story: US-102
    requirement_ids: [AC-1]
    superseded_by: US-305
  - story: US-305
    requirement_ids: [AC-1, EX-1]
accepted_gaps:                                    # optional; required if any requirement uses Accepted Gap
  - story: US-305
    requirement_id: NFR-2
    waiver: QA-RISK-1042
    owner: QA-Lead
    expires: 2026-03-31
test_level: unit | integration | e2e | manual
test_type: functional | regression | smoke | security | performance | usability
priority: high | medium | low                     # drives EXEC block ordering
risk_level: high | medium | low                   # drives test depth (EP+BVA for high)
automation_status: automated | manual | planned
status: draft | active | deprecated | archived    # lifecycle state
delta: new | updated | deprecated | archived      # file-level change context; requirement-level unchanged is tracked in story delta tables
owner: <name>
created_date: YYYY-MM-DD
last_updated: YYYY-MM-DD
tags: [login, password]
suite_membership: [smoke, regression]
design_technique: EP | BVA | decision-table | state-transition | BDD | exploratory
change_reason: "US-305 changed min length from 8 to 12"  # required when delta=updated|deprecated|archived
```

Field rules:
- `primary_cover` — exactly one per TC; defines the primary behavior contract.
- `covers` — lists all stories/requirement IDs this TC traces to (including superseded ones).
- `feature` + `module` — must match the physical file path `tests/<feature>/<module>/`.
- `status` — lifecycle state (`draft → active → deprecated → archived`).
- `delta` — file-level change context: `new` (first creation), `updated` (behavior modified), `deprecated` (scheduled for removal), `archived` (retained for audit only).
- `unchanged` is a requirement-level delta classification (`added/changed/removed/unchanged`) and does not appear in TC file metadata `delta`.
- `change_reason` — required when `delta` is `updated`, `deprecated`, or `archived`; describes what changed and why.
- `accepted_gaps` — required when any requirement-unit status is `Accepted Gap`; each item must include `waiver`, `owner`, and `expires`.
- Contract boundary and out-of-scope items belong in the body §2 (Contract Boundary), not in YAML metadata.

## 7. Lifecycle and State Flow

- `draft`: authored, not yet baseline-accepted.
- `active`: valid current behavior.
- `deprecated`: behavior replaced or scheduled for removal.
- `archived`: retained for audit/history only.

Flow:

```text
draft -> active -> deprecated -> archived
```

## 8. Story Change Decision Logic (Per Requirement Unit)

For each requirement unit in the new/changed story:

| Situation | Action |
|---|---|
| No active TC covers it | Create new TC |
| Active TC covers it and behavior changed | Update existing TC to new behavior |
| Active TC covers it and behavior unchanged | Keep TC unchanged |
| Active TC covers behavior removed by new story | Deprecate/Archive TC |

## 8a. Test ID Continuity Rules (When Story Changes Old Behavior)

- Same primary contract, threshold/rule/details changed:
  - keep existing `test_id`,
  - update Objective/Test Data/Expected Result to new behavior,
  - keep old mapping in `covers` with `superseded_by`.
- One old contract split into multiple independent contracts:
  - keep original `test_id` for the dominant/high-risk contract,
  - create additional TC files for new independent contracts.
- Multiple old contracts merged into one contract:
  - keep one canonical active TC,
  - deprecate/archive duplicates and clean suite references.
- Contract removed from product behavior:
  - mark TC as `deprecated` or `archived`,
  - remove from blocking suites and mark matrix row `Superseded` or `Removed`.

## 9. Behavior Change Workflow (New Story Modifies Old Story)

When US-new modifies US-old behavior:

1. Build impacted-story set (`US-new` + all affected `US-old` stories).
2. Update Requirement Unit Inventory for the impacted-story set.
3. Create/update story delta reconciliation table with `added / changed / removed / unchanged`.
4. Validate delta-first ordering:
   - no new TC creation until changed/removed requirements are reconciled on existing active TCs.
5. For each `changed` requirement:
   - update Objective/Test Data/Expected Result to new behavior,
   - add new story requirement to `covers`,
   - keep old story requirement with `superseded_by`.
6. For each `removed` requirement:
   - set related TC state to `deprecated` or `archived`,
   - remove from blocking suites.
7. After changed/removed reconciliation, create new TCs only for truly `added` uncovered units.
8. Update `delta`, `last_updated`, and `change_reason` in affected TC files.
9. Add Change Log entry with explicit rule delta.
10. Update coverage closure summary and confirm unresolved `GAP=0` (or approved, unexpired accepted gap).
11. Update traceability matrix coverage status (if maintained).

Example:

```yaml
covers:
  - story: US-102
    requirement_ids: [AC-1]
    superseded_by: US-305
  - story: US-305
    requirement_ids: [AC-1]
```

## 10. Story Traceability Contract

Story files keep links only:

```text
## Test Changes
Added:
- TC-AUTH-020

Modified:
- TC-AUTH-002

Removed:
- TC-AUTH-008
```

Never copy test body content into story files.

## 11. Traceability Matrix Contract

When `governance/traceability-matrix.md` is maintained, it has two required views.

### 11a. Requirement Coverage View (Primary)

```text
| Story ID | Requirement ID | Type | Description | Covering TCs (active) | Status |
|---|---|---|---|---|---|
| US-102 | AC-1 | AC | Password min length >= 8 | TC-AUTH-002 | Superseded by US-305 |
| US-102 | BR-1 | BR | Password complexity rule | - | **GAP** |
| US-305 | AC-1 | AC | Password min length >= 12 | TC-AUTH-002 | Covered |
| US-305 | EX-1 | EX | 11-char password returns validation error | TC-AUTH-015 | Covered |
```

Status values:
- `Covered`
- `**GAP**` (blocks test DoD)
- `Superseded by <US-xxx>`
- `Removed by <US-xxx>`
- `Accepted Gap (waiver: <ticket>, owner: <name>, expires: <YYYY-MM-DD>)` (temporary and time-boxed; requires explicit approval)

### 11b. Story Change Log View (Secondary)

```text
| Story ID | Added Tests | Modified Tests | Removed Tests |
|---|---|---|---|
| US-305 | TC-AUTH-015 | TC-AUTH-002 | TC-AUTH-008 |
```

## 12. Coverage Completeness Rules

- Every requirement unit in a story must be one of: `Covered`, `Superseded`, `Removed`, or approved unexpired `Accepted Gap`.
- High-risk requirement units require depth (EP + BVA + negative paths), not single happy-path only.
- Active TCs with invalid/nonexistent requirement mapping are orphans and must be fixed before DoD.
- `**GAP**` rows block DoD unless converted to time-boxed `Accepted Gap` with owner + expiry.
- A TC marked `active` must not assert behavior that conflicts with the latest governing story for its primary contract.

## 13. Definition of Ready (DoR) for Test Changes

Before changing test assets, confirm:
- story source is available (`US-*`),
- all verifiable requirement units are extracted,
- impacted feature/module is identified,
- file-level change category is clear (`new|updated|deprecated|archived`) and requirement-level story delta is clear (`added|changed|removed|unchanged`),
- owner, priority, and risk are assigned.

If any item is missing, stop and clarify.

## 14. Definition of Done (DoD) for Test Changes

Done only when all are true:
- canonical test files updated under `tests/<feature>/<module>/`,
- one primary contract per file remains valid,
- one `test_id` maps to one file and filename equals `test_id`,
- metadata complete and state valid,
- no active TC still asserts superseded behavior,
- story `Test Changes` links updated,
- requirement inventory, story delta table, and coverage closure summary updated for impacted story set,
- traceability matrix updated (`11a`, `11b`) — if maintained,
- impacted suites and EXEC checklist updated — if maintained,
- deprecated tests removed from blocking suites,
- impacted requirement units have no unresolved `**GAP**` (or have approved, unexpired `Accepted Gap` records).

## 15. Suite Strategy and Agile Cadence

Core suites:
- `smoke`: fast confidence for critical path.
- `critical-path`: end-to-end core business chain.
- `regression`: broad active behavior confidence.
- `risk-based`: high-risk/high-change-first.

Cadence:
- PR/commit: smoke + impacted unit/integration.
- Daily/nightly: regression.
- Release: critical-path + risk-based + mandatory compliance checks.

## 16. Flaky Test Governance

- Flaky tests are defects.
- Do not keep flaky tests in blocking gates.
- Move unstable tests to quarantine tracking.
- Record owner + target fix date.
- Return to blocking suites only after deterministic evidence.

## 17. Writing Quality Rules

- Expected result must be objective and observable.
- Steps must be reproducible without tribal knowledge.
- Preconditions/cleanup must prevent inter-test coupling.
- Avoid duplicate behavior contracts across different Test IDs.
- Keep titles/tags concise and searchable.

## 18. Anti-Patterns (DO NOT)

- Storing canonical tests in sprint-based files.
- Adding new TCs while leaving stale old-behavior TCs active.
- Using one TC file to verify multiple unrelated contracts.
- Vague assertions like "works correctly".
- Copy-pasting full test bodies into stories.

## 19. Governance Artifacts: Required vs Optional

Not every project needs full governance overhead. Scale governance to project size and risk.

**Always required** (any project size):
- TC files under `tests/<feature>/<module>/` — canonical behavior truth.
- One TC per file with complete metadata.
- Story `Test Changes` section — traceability links.
- Requirement Unit Inventory + Story Delta Reconciliation + Coverage Closure Summary for impacted stories.

**Recommended** (medium+ projects or regulated domains):
- `governance/traceability-matrix.md` — requirement coverage view.
- `suites/` index files — execution grouping.
- `EXEC-module-<feature>-regression.md` — execution checklists.
- `governance/coverage-report.md` — coverage summary.
- Formal risk sign-off on accepted gaps before expiry.

**Optional** (add when team/compliance needs them):
- Accepted Gap waivers with expiry tracking.
- Formal coverage reports with sign-off.

When governance artifacts are not maintained, the DoD checks that reference them (§14) are satisfied by the TC files themselves.

## 20. Bootstrapping (Greenfield Projects)

When no test artifacts exist yet, set up the minimal structure before writing TCs.

**Step 1 — Create directory skeleton:**

```text
tests/
  <feature>/
    <module>/         # one directory per capability sub-domain
```

**Step 2 — Identify feature domains** from the product backlog or architecture. Use short, stable names (e.g., `authentication`, `payment`, `notifications`).

Then identify module names within each feature (e.g., `authentication/login`, `authentication/password-policy`).

**Step 3 — Write TCs** for the first story using the generation workflow. On a greenfield project, all requirements are `delta: new` — no delta-first reconciliation needed.

**Step 4 — Add governance artifacts as needed.** Start with TC files only. Add `suites/`, `governance/`, and EXEC checklists when the team reaches a size or cadence that benefits from them (see §19).

**Bootstrapping does not require** a pre-existing traceability matrix, suite indexes, or coverage reports. These grow organically as stories are delivered.

## 21. Worked Example

A compact end-to-end example: one user story → requirement extraction → TC file.

**Source story** (US-305): _"As a user, I want the minimum password length to be 12 characters so that my account is more secure."_

**Step 1 — Extract requirement units:**

| ID | Type | Requirement |
|----|------|-------------|
| AC-1 | AC | Passwords with 12+ characters are accepted |
| EX-1 | EX | Passwords with fewer than 12 characters return validation error |

**Step 2 — Delta analysis:** US-305 changes behavior from US-102 (old min length was 8). Existing TC-AUTH-002 covers the old password-length contract → update it (same primary contract, threshold changed).

**Step 3 — Resulting TC file** (`tests/authentication/password-policy/TC-AUTH-002.md`):

```yaml
test_id: TC-AUTH-002
title: Password minimum length validation
feature: authentication
module: password-policy
component: password_validation
primary_cover:
  story: US-305
  requirement_id: AC-1
  requirement_type: AC
covers:
  - story: US-102
    requirement_ids: [AC-1]
    superseded_by: US-305
  - story: US-305
    requirement_ids: [AC-1, EX-1]
test_level: unit
test_type: functional
priority: high
risk_level: high
automation_status: automated
status: active
delta: updated
owner: QA-Lead
created_date: 2025-01-15
last_updated: 2025-03-10
tags: [login, password, security]
suite_membership: [smoke, regression]
design_technique: BVA
change_reason: "US-305 changed min length from 8 to 12"
```

Test data (BVA applied to boundary = 12):

| Case | Req | Input | Expected |
|------|-----|-------|----------|
| 1 | AC-1 | 12-char password | Accepted (200) |
| 2 | AC-1 | 13-char password | Accepted (200) |
| 3 | EX-1 | 11-char password | Rejected (400, error E-PWD-001) |
| 4 | EX-1 | empty string | Rejected (400, error E-PWD-001) |

**Step 4 — No new TC needed.** EX-1 is covered by cases 3–4 in the same TC (tightly coupled to the same password-length contract). If US-305 had added an independent requirement (e.g., complexity rules), that would need a separate TC file.

## 22. Quick Checklist for AI

When writing/reviewing:
- write under `tests/<feature>/<module>/TC-*.md`,
- enforce `one test_id = one file = one primary contract`,
- extract and cover all story requirement units (`AC/BR/EX/NFR`),
- maintain the three mandatory artifacts (inventory + delta table + closure summary),
- run story delta (`added/changed/removed/unchanged`) before deciding add vs modify,
- reconcile changed/removed requirements on existing active TCs before creating new TCs,
- close coverage with `GAP=0` (or approved, unexpired accepted gaps),
- update matrix + suites + EXEC checklist together (when maintained),
- reject fabricated or orphan requirement mappings.

## 23. Fast Validation Commands (Optional)

Use lightweight checks before handoff:

```bash
# 1) filename stem must equal test_id
find tests -type f -name 'TC-*.md' | while read -r f; do
  stem="$(basename "$f" .md)"
  id="$(awk '/^test_id:[[:space:]]*/ {print $2; exit}' "$f")"
  [ "$stem" = "$id" ] || echo "MISMATCH: $f stem=$stem test_id=$id"
done

# 2) one test_id maps to one canonical file (no duplicates)
rg -n "^test_id:[[:space:]]*TC-" tests \
  | awk -F: '{
      id=$0;
      sub(/^[^:]+:[0-9]+:[[:space:]]*test_id:[[:space:]]*/, "", id);
      sub(/[[:space:]]#.*/, "", id);
      gsub(/[[:space:]]/, "", id);
      print id, $1
    }' \
  | sort \
  | awk '{
      id=$1; file=$2;
      if (id==prev) {count++; files=files "," file}
      else {
        if (NR>1 && count>1) print "DUPLICATE_TEST_ID:", prev, files;
        prev=id; count=1; files=file;
      }
    } END { if (count>1) print "DUPLICATE_TEST_ID:", prev, files }'

# 3) detect files with multiple primary_cover blocks
rg -n "^primary_cover:" tests | cut -d: -f1 | sort | uniq -c | awk '$1>1 {print "MULTIPLE_PRIMARY_COVER:", $2, "count=" $1}'

# 4) detect files outside canonical module structure
rg --files tests | rg -v '^tests/[^/]+/[^/]+/TC-[A-Z0-9-]+\\.md$'

# 5) accepted_gaps completeness checks (waiver/owner/expires)
rg -l "^accepted_gaps:" tests | while read -r f; do
  for key in waiver owner expires; do
    rg -q "^[[:space:]]+$key:" "$f" || echo "MISSING_${key^^}: $f"
  done
done
```
