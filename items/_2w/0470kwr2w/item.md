id: 0470kwr2w
kind: issue
title: Cover redundant branches, boolean results and empty loops
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:38:06Z
evidence: nxxqpmwv zkurkznq vrkqsqrr xvnlvusq
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470kwr2w` · Reviewed revision `0470kwrg8`

## Scope

Whippy skips common control flow checks even where branch shape is fully known from the written source.

Implement `collapsible_else_if`, `needless_else`, `else_if_without_else`, `if_not_else`, `needless_bool`, `bool_to_int_with_if`, `empty_loop` and `double_parens`. Use written branches and expressions with conservative exclusions. Restrict to direct source syntax. Exclude macro expansion, automatic edits, exact parity, special configuration, and speculative type or name resolution.

## Acceptance criteria

For every named lint compare original positive and negative controls against the pinned Clippy driver. Require primary code, location, multiplicity and warning or error level. Exercise allow and one active level override, and compare edited and reversed served reports to clean. Include nested chains, else blocks with other statements, boolean and integer branches, an active loop body, tuple syntax and parentheses that are required. Integrate partial status with explicit gaps. Verify upstream starts from selected release cases with no extras or prior losses. Pass both profiles and local and fresh clone gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The branches family matched all 8 registered names on pinned inputs, 80 primary matches and 10 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`nxxqpmwv`](https://github.com/foundlings/whippy/commit/ab3820ccdb5e), [`zkurkznq`](https://github.com/foundlings/whippy/commit/344c422b9499), [`vrkqsqrr`](https://github.com/foundlings/whippy/commit/eef5abe5cbd4), [`xvnlvusq`](https://github.com/foundlings/whippy/commit/767faa0c527b).
