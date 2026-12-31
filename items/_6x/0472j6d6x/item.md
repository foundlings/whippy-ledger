id: 0472j6d6x
kind: issue
title: Match six redundant_test_prefix rename edits and reject invalid names
parent: 046y82w16
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-29T09:52:03Z
discovered_from: 0472ig0d8
evidence: xkyvruyz
---
Primary starts already agree but the six MaybeIncorrect rename suggestions are absent, including repeated prefixes and collisions.

Implement and expose source rename suggestions for redundant_test_prefix in JSON reports. Include suggestion ranges, repeated prefixes, collisions, references in the original body and invalid replacement names. Exclude applying edits, suggestions for other lint names and expanded test functions. Exclude changes outside these named cases and unrelated rule expansion.

- [ ] Use the Rust 1.100 pedantic reference for Whippy 68cd2da90b0e in docs/project-comparison.md (22 members, 205 occurrences). Freeze the complete per-lint reference ranges, levels, edits and multiplicities before testing. Compare sorted multisets and ordered companion spans, recording the reference SHA-256. Never substitute equal counts at different sites. Run python3 scripts/check-test-prefix.py and inspect the cases in this check. Require one independent triggering and one non-triggering control for each behavior. Reject any missing case, unexpected finding or wrong primary span. An independently run pinned driver control compares path, start and end, replacement and applicability for a plain rename, repeated prefix, same-scope collision and body reference. Invalid names and uncertain bindings never get an automatic edit. Preserve primary diagnostic sites and report severity. Keep a failing original control and the fix as separate jj changes, pass the fresh-clone full gate and land the reviewed PR. Every listed observation holds, with zero unexplained differences. Require zero failed controls.

- [ ] Run sh scripts/gate.sh locally and in a fresh public clone of the same tree. Both gates exit 0. No previously matched sites lost, no new extras or severity differences.
