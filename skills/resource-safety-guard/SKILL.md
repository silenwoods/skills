---
name: resource-safety-guard
description: Use before any high-resource command in this repo, especially full-repo tests, vet, Flutter compilation, Docker builds, large scans, deploy scripts, or anything that could materially impact server stability.
---

# Resource Safety Guard

Use this skill before running any command that may consume substantial CPU, memory, disk, network, or many subprocess slots.

High-resource commands include, but are not limited to:
- `go test ./...`
- `go vet ./...`
- full-repo `flutter test/analyze/build/run`
- large `docker build`
- deploy scripts
- repo-wide scans that spawn many subprocesses

## Hard Rules

- Never run a high-resource command without a resource precheck.
- Never default to full-repo scope when a narrower scope can answer the question.
- Never run more than one high-resource command at the same time.
- If a command could plausibly degrade the server, require an explicit safety justification before running it.
- If resource usage or system responsiveness worsens unexpectedly, stop the command you started immediately.

## Required Workflow

1. Classify the command.
Determine whether it is low, medium, or high resource.

2. Precheck machine state.
Check current load, CPU, memory, and whether other heavy processes are already running. Judge memory by available memory and pressure; read swap as step 6 defines.

3. Minimize scope first.
Prefer package-level, file-level, or single-target commands before any full-repo command.

4. Run one heavy command only.
Do not overlap heavy operations.

5. Escalate gradually.
Use the narrowest command that can prove or disprove the hypothesis.

6. Stop on stress.
Stop the command you started and reassess when any of these holds:
- sustained swapping: two consecutive 5-second samples each show at least 1 MiB/s swapped out, or each at least 1 MiB/s swapped in (`pswpout` / `pswpin` deltas in `/proc/vmstat`; 1 MiB = 256 pages of 4 KiB);
- the machine becomes slow;
- process counts spike unexpectedly.

Swap occupancy and isolated swap-out are history, not stress: pages evicted during an earlier peak stay in swap until their process touches them, and a heavy job's first file reads evict a few more pages even with tens of GiB available. A full swap device or a burst of a few pages, with available memory ample and memory pressure (`/proc/pressure/memory`) at zero, lets the command continue.

## Command Policy

- `go test ./...`
  Only after narrower package tests have passed and current load is safe.
- `go vet ./...`
  Only after targeted vet or package checks are insufficient.
- Flutter compilation commands
  Always follow `flutter-resource-guard` first; this skill is an additional global constraint.
- Docker builds / deploy scripts
  Only after confirming they are necessary and the machine is not already under pressure.

## Preferred Pattern

Use this sequence:
- inspect current load
- choose smallest useful command
- run one command
- inspect effect
- expand only if still justified

## Prohibited Pattern

Do not do this:
- skip precheck
- run full-repo command first
- run multiple heavy commands together
- keep a stressed command running “to see if it finishes”
