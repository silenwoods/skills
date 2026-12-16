# Console contract

## Entry

- One entry: `bash scripts/ops/<tool>.sh <mode> <command> [arg]`, with `<mode>` such as `fork`/`mainnet`. Paths are fixed in the tool, so commands take no path arguments to mistype.
- The entry scrubs the environment (`*_PRIVATE_KEY`, `MNEMONIC`, `RPC_URL`, `NODE_OPTIONS`, …), pins the interpreter, takes the console lock and gives children an allowlisted environment.

## Output shape

Every command prints, in order:

1. A blank line and a heading: mode, step id out of the last id, title.
2. Progress lines, each opening with a fixed tag (`[step n/N]`, `[running]`, `[countdown]`, `[tool]`, `[warning]`, `[note]`, and `[pass]`/`[problem]` for each verification or smoke check). `[tool]` and `[warning]` lines carry the underlying tool's line verbatim.
3. Exactly one status line: `<tag> <CODE>: <reason>`; success has no code.
4. Detail lines (`Tool output: <FAIL line>`; while a pause or lease is active, a `[note]` with its expiry), then `Full log: <file>` on every command, success included.
5. A blank line, a next-step header, and one complete paste line.

Operator text may be in the operator's language. Keep codes, step names and quoted tool lines untranslated so tables stay searchable.

```text

[production] Step B4 / B9: Deploy contracts
[step 3/17] core.deploy Deploy core contracts: done
[running] finalize.deploy still running, elapsed 14m; last line: INFO[tx]: row 41/120 mined
[step 4/17] finalize.deploy Finalize deployment: done
[success] Contracts deployed and read back.
Full log: /home/op/.local/state/<tool>/logs/mainnet/20261216T101500Z-deploy.log

Next, copy and run:
cd /srv/<repo> && bash scripts/ops/<tool>.sh mainnet admit
```

## Status tags and exit codes

| Exit | Tag | Meaning | Operator does |
| --- | --- | --- | --- |
| 0 | `[success]` | Done | Run the next paste line |
| 2 | `[waiting]` | A time or chain condition is not met yet; nothing sent | Repaste after the printed time |
| 3 | `[attention]` | A human decision or fix is needed; the console stopped cleanly | Follow the code table |
| 1 | `[failure]` | Failed; the scene is preserved | Follow the code table; `status` when unclear |
| 64 | usage | Malformed command, or a rehearsal-only command in production | Compare with the manual, repaste |

One code catalogue maps each code to its tag, exit code, text, detail lines and next paste line. Codes are stable uppercase identifiers; wording can change without changing a code.

## Next-step headers

A fixed set of headers says why the paste line under it comes next. The paste line is always complete and valid for the mode; when the console cannot tell what comes next, it prints `status`. For example:

- `Next, copy and run:`
- `First check progress (read-only):`
- `Repaste once (if the same failure repeats, run status and hand to a developer):`
- `This run can only be abandoned. After confirming, run:`

## Heartbeat and countdown

- After 60 s of screen silence, print `[running] <step> still running, elapsed <dur>; last line: <last screen line>`, and again after each further silent 60 s. The fixed middle (`still running, elapsed`) lets the robot recognise it. Nothing but details, the log path and the paste line follows the status line.
- In-command chain-time waits print `[countdown] <what>: <dur> left (chain <utc>, target <utc>)` every 5 minutes and through the last minute.

## Centralised texts

Every operator-facing line lives in one texts module; other modules carry codes and parameters only. The docs tests then have one source to read.

## Bounded loops

Every in-command loop has a cap, and reaching it exits 3 with its own code: step runs per command (`TOO_MANY_STEPS`), waits on one step (`WAIT_NOT_PROGRESSING`), recovery steps (`RECOVERY_NOT_SETTLING`). The handling row says "status, then repaste" or "hand to a developer".

## Truthful diagnostics

- Quote the underlying tool's FAIL line verbatim after `Tool output:`. For a crash, quote the cause line as well as the footer.
- Keep a "repaste won't help" table in the manual, keyed by fragments of those FAIL lines. Anything outside it gets "repaste once, then status".
- Retry transient reads only, bounded and logged. Send every write exactly once; resolve an uncertain write through the journal.
- Print numbers that cannot mislead: a nonzero amount never rounds to 0, units are always shown, an unknown prints `unknown`.
- A result the console does not recognise ends in `RESULT_UNEXPECTED` with "hand to a developer"; a human chooses the next step.
- <a id="failure-map"></a>Map tool failures to codes in one function. The docs↔code tests and the dead-end review then check one place.

## Confirmations

Destructive or irreversible commands (abandon, cancel) ask for a typed value the operator reads off the screen: the run id, or a prefix of the operation id. Input comes from a real terminal (`NO_TERMINAL` otherwise). Empty input or a mismatch changes nothing and ends in `NOT_CONFIRMED`.
