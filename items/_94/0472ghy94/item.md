id: 0472ghy94
kind: issue
title: Measure three cold, warm and reversed edit cycles on the large workspace
parent: A
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-29T08:57:33Z
---
The recovered 1940-diagnostic pair lacks three independent edited and reversed comparisons with isolated CPU and memory measurements.

Use a pinned read-only snapshot of the available large workspace and the newest verified release build of Whippy. Keep identifying data, source and raw reports local. Measure cold and warm batch scans plus one private-body edit and reversal in an isolated copy, using four Cargo jobs and no project compilation. Exclude changes outside these named cases and unrelated rule expansion.

- [ ] One repetition is a cold scan, warm repeat, one fixed private edit and its reversal on the same snapshot. Require three independent repetitions, twelve records and the same patch digest each time. Inspect a frozen large-workspace manifest with source and lock digests, package and file counts and binary hashes. Require three repetitions each of cold, warm, edited and reverted scans. Compare every result against clean output including gaps. Publish a redacted measurement table and reproducible invocation for each phase. Reject missing phases and any mismatched diagnostics. Record the workspace revision and measured package and file counts locally. Capture three isolated observations per phase with the command, elapsed time, CPU, peak RSS, cache size, scan outcome and configuration gaps. For the edited state compare the full served diagnostics and gaps with a fresh scan of the same input, and check reversal against baseline. Verify no inspected build products were generated. Publish only reviewed aggregate measurements and clearly label any failed or incomplete scan; do not infer lint parity or a replacement date. Every listed observation holds, with zero unexplained differences. Require zero failed controls.
