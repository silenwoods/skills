# Manual structure

## Skeleton

```text
# <Operation>: rehearsal and production manual
> Copy one block at a time, including `echo $?`; no loops of your own.
> Validation status (honest)
## Overview (one page)         scope; one entry; step table; order and dates; rules that decide success
## Scope and rules             exit codes; output shape; common code tables
## Secret inputs  ·  Preconditions  ·  Environment (dependencies, clock, logs, tmux)  ·  Field fixes
## Rehearsal (A0–An)           step blocks; rehearsal-only sections; acceptance checklist; not-covered list
## Traffic round (optional)
## Production (B0–Bn)          step blocks; external-actor checklists
## Interruption and recovery
## Files and evidence  ·  Handover  ·  Risks and known limits  ·  What has run, what has never run
## Developer self-check        labelled "not operator steps"
```

## Front matter

- **Validation status**: what ran, on which commit and date, with which keys or fixtures, and what has never run anywhere. Until a human rehearsal passes, say that the manual describes expected behaviour.
- <a id="design-only"></a>**Design only**: when nothing is implemented yet, the status says "nothing has run"; each measured parameter is a placeholder (`<measure: what, where>`) that the [production gate](rehearsal-and-production.md#rehearsal-layers) blocks on; the docs↔code tests are listed by name as to be written.
- **Step table**: rehearsal id | production id | command | what it does | sends transactions | duration.
- **Order and dates**: every item across all involved projects, hard deadlines in UTC and local time, the reason for each.
- **Rules that decide success**: two to four, one sentence each, each linked to its section.
- **Preconditions**: open with "Any unmet item makes the run fail hours or days later." Columns: item | why, and what counts as in place (a file, a balance, a stopped job; each one checkable).

## Step block

In order: a heading equal to the console heading; pre-paste notes (tmux, point of no return); the paste line; what it does; the success text verbatim with the next command; the code table. A production block may say "Same as A6" plus its production rows.

### Worked example

````markdown
### B6. Execute the upgrade (sends transactions; point of no return)

**Read [Point of no return](#ponr) first.** Run in tmux and let it run to its exit.

```bash
cd /srv/<repo> && bash scripts/ops/<tool>.sh mainnet execute
echo $?
```

Runs `pause.apply`, `upgrade.execute`, `release.verify`, `pause.clear`. Before pausing
it checks block regularity, re-simulates the batch and confirms the upgrade can execute
with at least 30 minutes of pause lease left; otherwise it exits 2 and sends nothing.
It stops before the upgrade row with
`INFO[plan]: stopped before row 2/4; nothing of this row was signed`, rechecks, then sends.

Success: `[success] Upgrade executed, verified and unpaused.` Next: B7 `archive`.

| Code | Exit | Meaning | Handling |
| --- | --- | --- | --- |
| `CHAIN_IRREGULAR` | 2 | Block check failed; nothing sent | Repaste after the time in `Tool output:` |
| `WINDOW_SHORT` | 2 | Pausing now leaves under 30 min of lease; nothing sent | Repaste at the time on the status line |
| `STEP_FAILED` before `upgrade.execute` | 1 | `Tool output:` gives the cause | Check [Repaste won't help](#stuck); otherwise repaste once, then `status` |
| `STEP_FAILED`, `INTERRUPTED` after `upgrade.execute` | 1 | The upgrade is on chain | **Repaste immediately**; run nothing else first |
| `VERIFY_FAILED` | 3 | Upgrade on chain, a check differs; still paused | Hand the `Full log:` path to a developer. If they choose rollback, the next paste line is `recover rollback` ([Rollback](#rollback)) |
| `ORDER`, `RUN_BUSY`, `LONG_WAIT`, … | | Shared by phase commands | See [Phase codes](#phase-codes) |
````

## Code tables

- Two common tables: codes any command may print (locks, dependencies, `INTERNAL`, `INTERRUPTED`, usage), and codes shared by phase commands (`ORDER`, `RUN_STOPPED`, `STEP_FAILED`, `RUN_BUSY`, `LONG_WAIT`, `RESULT_UNEXPECTED`, the bounded-loop codes). A step table names its shared codes in one row that links there.
- Each row: code, exit code, meaning ("nothing sent" whenever true), and handling as an action with its paste line or link.
- Escalation is itself a row: "hand to a developer" appears exactly where the operator cannot decide, with what to keep (the scene, the log path) and what to leave untouched.

## Interruption and recovery

- **What you see → what to do**: situation (interrupted, waiting, step failed, stuck, cannot finish) → action.
- **One subsection per escape route**: when to use it, when it is allowed, what stays on chain, the typed confirmation, its code table.
- **Repaste won't help**: rows keyed by FAIL-line fragments, each with its action.

## Field fixes

The manual turns the [field-fix policy](state-and-recovery.md#field-fixes), including its per-step table, into paste lines with expected output and exit codes.

## End matter

- **Risks**: properties of the system the tool cannot remove, each with its mitigation. **Known limits**: what the tool does not do (no fee bump, no top-up command), stated plainly.
- **What has run, what has never run**: dated, with commits.
