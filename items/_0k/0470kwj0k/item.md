id: 0470kwj0k
kind: issue
title: Cover direct statement layout and suspicious operator spacing
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:37:59Z
evidence: mqpnpxxu znmvzzsn
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470kwj0k` · Reviewed revision `0470kwj5i`

## Scope

Missing separators and misleading operator spacing are visible without semantic work but currently pass unnoticed.

Implement `suspicious_assignment_formatting`, `suspicious_unary_op_formatting`, `suspicious_else_formatting`, `possible_missing_else`, `possible_missing_comma`, `empty_line_after_outer_attr` and `empty_line_after_doc_comments`. Use the Rust syntax tree and source ranges. Restrict to direct source syntax. Exclude macro expansion, automatic edits, exact parity, special configuration, and speculative type or name resolution.

## Acceptance criteria

For every named lint compare original positive and negative controls against the pinned Clippy driver. Require primary code, location, multiplicity and warning or error level. Exercise allow and one active level override, and compare edited and reversed served reports to clean. Include same-line and split-line controls, intervening comments, a properly separated unary expression and a well-formed array. Integrate partial status with explicit gaps. Verify upstream starts from selected release cases with no extras or prior losses. Pass both profiles and local and fresh clone gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The layout family matched all 7 registered names on pinned inputs, 42 primary matches and 0 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`mqpnpxxu`](https://github.com/foundlings/whippy/commit/0dec30559d5d), [`znmvzzsn`](https://github.com/foundlings/whippy/commit/40f99132a0c0).
