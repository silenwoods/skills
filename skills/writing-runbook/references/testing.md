# Testing the manual and the console

## Docs↔code tests

Parse the manual, import the console's code catalogue, [failure-to-code function](console-contract.md#failure-map) and texts module, and test both directions.

Code → manual:

- Every code the console can print appears in a manual table, and each step's table names every failure, waiting and attention code its command can end with.
- Every manual section the console points to ("see the manual, «Field fixes»") exists.
- Every next-step header appears in the manual's output-shape section.

Manual → code:

- Every code in a manual table is a console code.
- Every quoted console text exists in the texts module. Split each quote on `<placeholder>` and `…`, and require every fragment.
- Every quoted tool output line and every fragment in the repaste-won't-help table occurs in the tool code.
- Quoted defaults, fixed paths and confirmation prompts equal the tool's values.

Paste lines and structure:

- Every operator code block is exactly one command followed by `echo $?`.
- Every console command in the manual equals the console's own paste-line function for its mode, and rehearsal-only commands appear only in rehearsal sections.
- Step headings A0–An and B0–Bn equal the console headings, and each block runs its own step's command.
- Each [run sequence](manual-structure.md#run-sequence) lists its paste commands in execution order, which the test pins as a list. No step in it points elsewhere for a paste line.
- Links, anchors and repository paths resolve; tables are well formed.

Secrets:

- No manual contains a 64-hex-digit string or a mnemonic-shaped run of words.
- Rehearsal top-up commands name only the owned rehearsal node, read keys from files and raise the nonce before sending.

When documentation must trail the code briefly, keep a named pending set that the test reports, and empty it before the run.

## Console tests

- Output shape: exactly one status line per command, no heartbeat after it, each code mapped to one tag and exit code.
- Escape routes under the failures they escape: abandon with an expired fork source; status and stop on a completed run with the chain unreachable; recovery after a foreign execution.
- Every bounded loop reaches its attention code.
- Every verifier runs on the path that executes. A negative test per caller proves the check fires there, and every check reads only fields its context actually carries.
- Security-relevant changes get an independent review before the run.

<a id="rehearsal-robot"></a>
## Rehearsal robot

A test drives the console entry, not internal functions, through the whole main line on a throwaway fork with throwaway keys. It asserts each exit code and success text, recognises heartbeats by their fixed mark, and never reads operator inputs. It finishes before the human rehearsal seals anything and runs alone, so it never competes with a manual step for the build directory or memory.

## Live smoke test after the run

After production completes, a read-only smoke command re-verifies the final state from the chain (implementation slots, roles, parameters, one user-path call per changed contract) and prints its own success text. It is a paste line with a code table, and the first item of the post-run checklist.
