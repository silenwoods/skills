# Rehearsal and production

## One tool, two modes

- Same entry, same steps (A0–An in rehearsal, B0–Bn in production), same texts; only the mode word differs.
- Label rehearsal-only conveniences in the manual (clock advance, top-up, stop, reset, traffic) and refuse them in production with `FORK_ONLY`, exit 64.
- Keep one input file for both modes and list the fields that change for production.

## Mode guards: proven, not inferred

A fork can share the production chain id, so the chain id proves nothing.

- Rehearsal requires the tool's own node: recorded PID, start time, command line and loopback bind.
- Production refuses any endpoint that answers a dev-node method (`anvil_nodeInfo`, `hardhat_metadata`), and any signer whose nonce lies in the rehearsal range.

## Secrets

- Keep them only in operator-owned files: mode exactly 0600, one hard link, in an owner-only 0700 directory outside the repository. Tools check this metadata and never show the content; the manual gives one editor line that leaves no traces (`vim -n -i NONE <file>`).
- Keep them out of argv, environments, output, error messages, logs and run directories. Keys load in-process at the moment of signing.
- Before anything is sent, print each role's derived address, check balances, on-chain roles and role distinctness. Pick the signing key by the planned sender address, not by role name. Freeze the signer set at bind.

## Real keys on the rehearsal, with nonce isolation

The rehearsal signs with the production keys, so key files, role mapping and the signing path are rehearsed too.

- With a shared chain id, a fork-signed transaction is replayable in production. Before the first rehearsal signature, raise every signer's fork nonce above a floor (for example 9,000,000). The signer refuses rehearsal nonces below the floor and production nonces at or above it.
- A rehearsal top-up from a donor account raises the donor's nonce first.
- Impersonation is for test traffic and throwaway actors only: never from a role signer, never reading an input file.

## Time and history windows

- The tool computes and prints every deadline (daily windows, lease expiries, the deadline a point of no return creates), as a `[warning]` below a threshold.
- Two history windows, kept distinct; measure both and print each deadline, with a margin, on every command:
  - **Source window**: the fork reads unloaded state at its pinned block from the source node, which keeps state for N of its own blocks. The source's blocks advance with wall time whether or not anyone uses it; fork-mined blocks do not consume this window. A pruned production node has the same kind of window.
  - **Fork window**: the fork node keeps state for N of its own blocks (for example `--max-persisted-states`); every block mined on the fork consumes it, including those a clock advance mines.
- Either window shorter than the planned run is refused at start with `HISTORY_SHORT`, naming the window; lengthen it (another source node, more persisted state) or shorten the run.
- An expired source ends in `FORK_SOURCE_EXPIRED`; its handling row and next paste line are `abandon`. `abandon` records the run as ended in the ledger, with evidence; `reset` then stops the rehearsal fork, and its next paste line starts a fresh round from the first step.
- Chain-time waits are commands. The rehearsal advances its own clock. Production waits in-command up to a bound, then exits 2 with `LONG_WAIT` and the target recorded in the ledger.
- A liveness guard runs before time-critical rows: regular recent block intervals and a fresh head, otherwise exit 2 with nothing sent. Require NTP; "now" is the later of chain head and wall clock.

<a id="rehearsal-layers"></a>
## Rehearsal layers

1. **Robot**: the [rehearsal robot](testing.md#rehearsal-robot) on a throwaway fork. Without its configuration it skips, and skipped is not passed, so the manual states the passing result: `pass 1`, `skipped 0`.
2. **Human rehearsal**: the operator runs the manual verbatim on a fork of production state, with real keys.
3. **Traffic round**: impersonated background traffic, injected drift, third-party execution of queued operations, a forced missed slot. It reaches recovery paths the plain rehearsal cannot.

Each layer ends with the two lists below; the last layer's acceptance checklist is the **production gate**:

- an **acceptance checklist**: each step exits 0 with its success text; log paths, sealed digests, field fixes and measured numbers recorded; thresholds that block production ("any signing margin under 120 s: stop and report");
- a **not-covered list**: the paths left unexercised (production block timing, recovery entries, abandoning in production, third-party interference), introduced with "do not record the rehearsal pass as covering these".

## Measured parameters

Set every timing parameter (slot lead, margins, pairing reserve, wait caps, confirmation depth, receipt timeout, history windows) from a measurement on the target chain or its rehearsal. The manual states the measurement, its date and the decision rule ("measured path ≤ 150 s: use 300; otherwise keep 600").

## External actors

Every actor found while mapping the operation is either:

- **stopped** by a manual checklist: back up, disable, verify with commands and their expected output and exit code ("no output, exit 1 is correct"), and restore afterwards; or
- **adopted** by the tool through journal takeover. Who may trigger a queued operation also sets the pause point and the rollback option ([point of no return](state-and-recovery.md#ponr)).

## Handover to production

List what is not carried over (plans, addresses, run directories), what must match (the bytecode digest), and what is reconfirmed (balances, gas, roles). A rehearsal pass is not a release approval.
