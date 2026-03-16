---
name: flutter-resource-guard
description: Use when working on apps/mobile or any Flutter task in this repo. Enforces low-memory workflow, prevents accidental Flutter compiler startup, and defines when Flutter commands are allowed.
---

# Flutter Resource Guard

Use this skill for any task touching `apps/mobile` or requiring Flutter commands.

## Core Rule

Flutter compile-backed commands must be treated as high-cost operations and run only when they are necessary for the current task.

Treat these as compiler-backed commands:

- `flutter test`
- `flutter analyze`
- `flutter run`
- `flutter build`
- `flutter drive`
- any command that launches `frontend_server`

## Default Workflow

When working on Flutter code, prefer this order:

1. Read code and docs
2. Make code changes
3. Run `dart format` on touched Dart files
4. Use the narrowest necessary validation
5. Report clearly what was and was not verified

Allowed by default:

- file inspection
- `dart format`
- `rg`, `sed`, `git diff`, `git status`
- backend tests such as `go test`
- static reasoning about Flutter code

Not allowed by default:

- concurrent Flutter processes

## When Flutter Compilation Is Necessary

Use the lowest-cost path first.

### Command Policy

- Prefer one file or one narrow target at a time
- Run commands serially
- Never start multiple Flutter compile-backed commands in parallel
- Reuse existing dependency state when possible

Preferred patterns:

```bash
flutter pub get
flutter test --no-pub --concurrency=1 test/path/to_one_test.dart
flutter analyze path/to/file_or_dir
```

Avoid broad commands unless the task clearly requires them:

- `flutter test` on the whole app
- `flutter analyze` on the whole app
- multiple emulator/device targets at once

### Safe Trial Order

If the machine has a history of memory pressure, expand validation scope in this order:

1. `flutter analyze` on one file or one narrow directory
2. `flutter test --no-pub --concurrency=1` on one test file
3. a slightly broader test slice only after the narrow run is stable
4. full-app Flutter validation only when the task truly requires it

Do not jump directly to whole-app validation when a narrow command can answer the question.

### System-Level Guards

When there is a real risk that Flutter compilation will make the machine unstable, prefer running the command with operating-system safeguards.

Examples:

```bash
nice -n 10 flutter test --no-pub --concurrency=1 test/path/to_one_test.dart
systemd-run --user --scope -p MemoryMax=8G flutter test --no-pub --concurrency=1 test/path/to_one_test.dart
```

Guidance:

- use `nice -n 10` to lower scheduler priority when the main concern is desktop responsiveness
- use `systemd-run --user --scope -p MemoryMax=...` when protecting total machine memory matters more than keeping the command alive
- expect memory-capped commands to fail earlier; that is acceptable if the goal is protecting the machine
- do not assume `systemd-run` is available on every environment

### Test Selection

If a test does not require Flutter bindings, widgets, plugins, or rendering, prefer migrating it to pure Dart tests over time.

Good candidates for `dart test`:

- model parsing
- reducers/state transforms
- repository mappers
- pure validation logic
- protocol codecs

Keep under Flutter:

- widget tests
- navigation tests needing Flutter bindings
- plugin integration tests
- device/emulator workflows

Do not migrate tests during unrelated work unless it directly reduces current validation cost and stays within scope.

## Reporting Requirements

When Flutter compilation was not run, say so explicitly. Use language like:

- "Flutter compile-backed validation was not run because the task did not require it."
- "Code was formatted with `dart format`; runtime Flutter verification remains pending."

When Flutter compilation was run, record:

- exact command
- scope
- whether it was serial
- whether `--no-pub` was used
- whether OS-level guards such as `nice` or `systemd-run` were used

## Repo-Specific Notes

- This repo has previously hit severe memory pressure from Flutter `frontend_server`.
- Favor narrow-scope verification over broad sweeps.
- If the machine shows signs of memory pressure, stop expanding Flutter command scope.
- Do not present unverified Flutter runtime behavior as confirmed when only code inspection was performed.
