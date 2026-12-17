---
name: writing-runbook
description: Use when writing or revising an operator runbook, or the console or CLI it drives, for an upgrade, deployment, migration or governance operation that is rehearsed on a fork or staging and then run in production; also when a live run reaches a dead end, needs an on-site tooling fix, or a passed rehearsal did not predict production.
---

# Writing Runbooks

## Overview

An operator runs a rehearsed operation from a manual and a console that you write. **The manual is the operator's only interface. The console always prints the next paste line; every outcome is a code with a row in a code table; every failure leaves a way forward.** The operator proceeds alone and escalates only where a code table says so. Pasting output to developers serves the record and monitoring; the next step still comes from the code table.

Deliver three things that change together: the console (one entry, two modes), the manual, and the tests that bind them.

## Leading words

| Word | Meaning |
| --- | --- |
| **paste line** | One complete command plus `echo $?` in one code block, copied verbatim. Every console run ends by printing the next one. |
| **code table** | The table under a step: every code its command can print, with exit code, meaning and handling. |
| **repaste** | Running the same paste line again, unchanged; it resumes from the ledger. |
| **ledger** / **journal** | On-disk run progress (the console keeps none) / every signed or sent transaction, so a repaste takes over instead of re-signing. |
| **point of no return** | The first send that commits funds or state irreversibly. Gate hard before it; refuse nothing after it. |
| **escape route** | A command that leaves a broken path: `status`, `recover`, `abandon`/`stop`, rehearsal `reset`. |
| **dead end** | A state with no paste line forward, such as an escape route blocked by the failure it escapes, or a handling row that points back to itself. |
| **pin** | What a run fixes for correctness: deployed bytecode digest, sealed material, sent transactions, the bound signer set. Code state is recorded, not pinned. |
| **field fix** | A change to tooling, scripts or the manual made between commands during a live run. |
| **parity** | The rehearsal runs the production path: same entry, steps, texts and real signing path; only the mode word differs. |
| **not-covered list** | The paths a rehearsal did not exercise, written down so a pass is never counted as coverage it lacked. |
| **run sequence** | One section per run (main rehearsal, each variant round, production) that the operator executes top to bottom: every paste line and success text in place, in execution order. |

## Workflow

Read each step's reference before designing it.

1. **Map the operation.** List the operator commands and their sub-steps: sends transactions or not, duration, signer of every send. Mark every point of no return. List time windows (deadlines, timelock delays, lease expiries), history windows (how long a fork source or pruned node keeps state), external actors who can change what you seal or queue (keepers, who may trigger each queued operation, other users of a key), and every secret with its role. Whatever the brief leaves unknown (a signer, a role holder, an executor) becomes a named decision item for the team.
   *Done when* every send has a signer, every window has a number and a source, every external actor has a decision (stopped by a checklist or adopted by the tool), and every unknown is an open decision item rather than an assumption.

2. **Design the console contract.** Read [references/console-contract.md](references/console-contract.md).
   *Done when* one code catalogue lists every code with its tag, exit code, text and next paste line, and every command and loop provably ends in exactly one status line.

3. **Design state and recovery, then run the dead-end review.** Read [references/state-and-recovery.md](references/state-and-recovery.md).
   *Done when* the pin list is written, every point of no return has a gate before it and a "repaste immediately" rule after it, the pause point and rollback option follow from who may trigger each queued operation, and every dead-end review item passes for every failure and attention code.

4. **Design rehearsal parity and guards.** Read [references/rehearsal-and-production.md](references/rehearsal-and-production.md).
   *Done when* the two modes' paste lines differ only in the mode word, every rehearsal-only convenience is labelled and refused in production, each mode guard is a proof rather than an inference, and real keys sign on the rehearsal behind nonce isolation.

5. **Write the manual.** Read [references/manual-structure.md](references/manual-structure.md).
   *Done when* every step block has its paste line, what it does, its success text verbatim and its code table; every run the operator performs is one [run sequence](references/manual-structure.md#run-sequence); and the front matter states validation status honestly.

6. **Write the docs↔code tests.** Read [references/testing.md](references/testing.md).
   *Done when* changing any quoted text, code, heading or paste line on either side makes a test fail, and the tests run with the normal test command. [Design only](references/manual-structure.md#design-only): every test is listed by name as to be written.

7. **Rehearse in layers and record measured parameters**, as in [rehearsal layers](references/rehearsal-and-production.md#rehearsal-layers).
   *Done when* the robot shows `pass N` with `skipped 0`, each layer's acceptance checklist is ticked, every timing parameter cites the measurement that set it, and the not-covered list names what remains. Design only: every measured value is a `<measure: …>` placeholder that blocks the production gate.

8. **Keep the manual the only interface during the live run.** When the operator needs an action the manual lacks (a top-up, stopping a keeper), write it into the manual first as paste lines with a code table, tested where possible. Fix bugs by [field fixes](references/state-and-recovery.md#field-fixes).
   *Done when* every command the operator ran is a paste line in the manual version recorded in its log, and every field fix is recorded by commit or patch.

## Quick reference

| Situation | Target behaviour |
| --- | --- |
| Operator is unsure what to run | `status`: read-only, works in every state, prints the next paste line |
| A command was interrupted | Repaste; the ledger resumes, the journal takes over signed transactions |
| Any failure | One status line `<tag> <CODE>: <reason>`, the underlying FAIL line verbatim, a code-table row |
| Irreversible send ahead | Stop before it, recheck margins, send; after it, repaste at once |

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Operator waits for a developer "GO" after each step | Success text and code table decide; escalation is a table row |
| Failure handling in prose ("see section 4") | A code table per step covering every code its command can print |
| Rehearsal and production pinned to one bundle or commit | Pin the bytecode digest and sealed material; record the code state |
| Rehearsal refuses real keys and impersonates every role | Real keys with nonce isolation; impersonate throwaway actors only |
| Developer hands the operator an ad-hoc command | Write it into the manual first |
| A variant round written as "repeat A0–A5, then T1", or as sections that jump around; the console's next line skips the inserted step | One [run sequence](references/manual-structure.md#run-sequence) per run, with the order pinned by a test |
| Abandon blocked by the failure it escapes; a finished run needing chain reads; a foreign execution wedging every command | The dead-end review |
| Fixed deadline after a point of no return | Deadline from a conservative now; re-plan the remaining rows |
| Silent long steps, no log path | Heartbeat, `Full log:` on every command |
| Rehearsal recorded as passed with skipped tests | `skipped 0` required; acceptance checklist plus not-covered list |

## Red flags

Redesign when you catch yourself writing:

- "Retry until it works", or a loop with no cap.
- "Try `abandon` and see."
- A status line that summarises a tool failure instead of quoting it.
- A signer, role holder or executor the brief never named, written in as fact.
