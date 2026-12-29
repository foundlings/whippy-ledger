id: 04715cpnj
kind: task
title: Handle ergonomic async closure captures in the ordinary UI replay
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:15:19Z
discovered_from: 0470trqj0
evidence: tuqlyrrn
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Follow-up to `0470trqj0`

## Scope

One ordinary UI input using async use closures fails to parse, leaving two indexed Clippy expectations unobserved. The broad replay keeps both visible.

Support valid direct async use closures in the source parser without executing inspected code or treating malformed inputs as valid. Limit the work to this syntax and the corresponding reported redundant closure checks. Preserve byte positions and retain diagnostics for incorrect syntax. Exclude unrelated language features, edits to upstream cases and broad parser replacements.

## Acceptance criteria

Add independent valid, malformed and shifted source cases plus a served edit and reversal. Require the two indexed sites in ui/redundant_closure_call_early.rs to match code, primary start and level. Require no failed expectations, extras or previous match losses across the ordinary replay and both selected profiles. Check local and public integration gates.

## Progress

- [ ] Claim the reviewed revision in Qew.
- [ ] Show the failure with a separate control.
- [ ] Verify the focused changes and previous results.
- [ ] Verify integration locally and in a fresh public clone.
- [ ] Confirm landed change IDs and Qew evidence.
