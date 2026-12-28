id: 0470xrx82
kind: task
title: Keep the edit gate offline and run compiler checks only on demand
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T14:40:17Z
evidence: tmwypkws puovqmtw xnzvpvns
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C`

The normal gate unconditionally builds binaries, runs all-target Clippy and serialized per-test processes, and replays the entire comparison suite. Independent agent builds also contend for memory and starve live checks.

Change the contributor gate, its documentation and targeted mode tests. Run formatting and saved-data checks by default. Offer explicit parallel Rust tests, optional package selection, Clippy, and a combined full validation path. Root alone builds, runs tests and replays driver controls. Retain the previous control set, generated reports, levels and timeouts. No changes to inspected-project execution, dependencies, toolchain, runner services or broad rule work.

## Acceptance criteria

Exercise the shell entry point under recording commands. The default invokes neither Rust compilation, Clippy, tests, drivers nor live replays. Package-only tests run in Cargo's parallel in-process harness for the requested target. Invalid modes and failed prerequisites stop early. Full validation retains all previous live and saved checks, the denied all-target Clippy policy and all Rust and Python tests. No gate requires nextest. Run the real quick path, focused Rust tests, combined integration gate and a fresh public gate. Report measured test binaries and checks.

## Progress

- [x] Review the scope and record the previous commands.
- [x] Demonstrate the current unconditional workload with a failing control.
- [x] Check the default, focused and full commands.
- [x] Verify the integrated and fresh public runs and record the evidence.
