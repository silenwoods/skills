# State and recovery

## Ledger, journal and repaste

- The ledger on disk is the only progress record, so a repaste continues where the ledger is: completed steps print `done earlier`, and a recorded chain-time wait resumes without rerunning its step.
- Record before send: write the signed transaction (hash, nonce, sender) to the journal before broadcasting. On repaste the journal finds it by hash, then by sender nonce, and takes it over without re-signing.
- Takeover covers third parties: when someone else executes your queued operation, verify from the chain that it is the same one (ids, calldata, events, resulting state), record `executed-by-other` with the hash, continue.

## Attempts and code state

- The first log line of every command records its code (`# code commit=<sha> dirty=<0|1> … saved=<patch>`); a dirty tree also gets a `[note]` and an owner-only patch of the diff.
- Each step attempt records a digest of the executing tooling. A change mid-attempt stops the step with `tooling changed during this attempt; repaste the same line`, the only refusal code state causes.

<a id="field-fixes"></a>
## Field fixes: pin correctness, not the commit

A run is not tied to a commit: between commands the operator may pull a fix or edit tooling on site, then run `status` and repaste.

- **Pinned**, re-derived and compared before every send; a mismatch sends nothing: deployed bytecode (a `contracts=<digest>` over sources, libraries and build config; the seal refuses uncommitted source changes), sealed plans, packages and signatures, sent transactions, the signer set and inputs fixed at bind.
- **Free to change**: tooling, entry scripts, the manual, planning scripts. A planning-script change is logged, not refused.
- **Name the fixes that cannot enter a running round**: any change whose new verification contradicts something already on chain, such as a verifier that now requires a delay the deployed contract was created without. Add a per-step table, "what a fix can still change in production", up to the last irreversible row.
- The manual's procedure runs while no console command runs: pull with `--ff-only`, check the changed files against the allowed list, `status`, repaste. Over an on-site edit: stash it as a saved patch, pull, and let `git apply --check -R <patch>` tell whether the pull contains it; leave the stash unpopped.

<a id="ponr"></a>
## Point of no return

Before it:

- Plan up to it and stop: `INFO[plan]: stopped before row <i>/<n>; nothing of this row was signed`.
- Immediately before sending, recheck liveness and the margin to the deadline the row creates. If the margin is short, replace the plan; nothing irreversible goes out.
- Pair dependent sends: send A only when B can follow at once, so nothing is left half-applied.
- Who can trigger a queued operation decides when protection must be in place; read it at bind and print the choice as a decision line. Restricted trigger: pause right before execute; a rollback chained to the upgrade may be pre-scheduled, saving a second delay. Open trigger (anyone may execute): anyone can execute at the ready time, so protection must be in place before it with margin (pausing before queueing is the simple choice), and no rollback is pre-scheduled, since anyone could fire it.
- Simulate before scheduling and again before executing.

After it:

- Refuse nothing that moves forward. When a deadline passes, the tool re-plans the remaining rows.
- Deadlines use a conservative now: the later of the chain head timestamp and the wall clock.
- The manual says: on any stop, repaste immediately and run nothing else first. `abandon` is refused from here on; the run moves forward only.
- A transaction still unmined at its receipt timeout has a named code and route (for example a fee bump at the same nonce from the journal), or a documented known limit saying what the operator does meanwhile.

## Escape routes

- `status`: read-only, runs in every state, prints the next paste line.
- `recover <intent>`: intents fit the operation (for example `continue`, `stop`, `rollback`). The intent is bound on first use and printed as unchangeable; another intent later ends in `RECOVER_INTENT_CONFLICT`, whose next paste line is the bound one. A repasted recovery runs and re-verifies every time.
- `abandon` / `stop`: typed confirmation; marks the ledger STOPPED; deletes no files; states what stays on chain. One success text, backed by readback evidence, defines "stopped"; a request, sent clear transactions or an expired lease do not count.
- `reset`: rehearsal only. Archives the run and stops the rehearsal node.
- Locks: a console lock (`CONSOLE_BUSY`, status included) and a per-run lock (`RUN_BUSY`) in an owner-only 0700 directory. Read-only monitors run without the lock; background daemons do not inherit its descriptor.

## Dead-end review

Run it after designing recovery and after field fixes to guards or recovery. For each escape route against each failure or attention code, trace the code path and tick:

- [ ] Every escape route works under every failure it escapes. Guards that detect the failure (expired fork source, unreadable chain, foreign execution) are skipped on `abandon`, `stop` and `status`.
- [ ] No handling points back to itself. A failed escape route maps to a different route; every "repaste" handling of a failure allows one retry, then routes to `status` or an escape route; any other exit 1 or 3 prints a next paste line that differs from the failing command.
- [ ] Completed and stopped runs show status and stop from the ledger, offline.
- [ ] No external actor can wedge recovery: foreign execution, a front-run and a foreign pending transaction each end in adoption, or in a named code with an escape route.
- [ ] A failed recovery entry leaves an escape route reachable.
- [ ] Each escape route exists in every phase that needs it, such as stopping before any pause exists.
- [ ] A failure repaste cannot fix (a missed slot) routes straight to an escape route.
- [ ] Switching inputs to production leaves rehearsal status, stop and reset working.

Turn every item that code can check into a test (see testing.md).
