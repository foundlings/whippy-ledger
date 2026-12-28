id: 0470kwa6t
kind: issue
title: Cover numeric literal spelling and digit grouping
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:37:50Z
evidence: tusvywzv sqwzkkou
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470kwa6t` · Reviewed revision `0470kwabw`

## Scope

Common numeric literals miss five default-on checks as well as related opt-in checks from the same tokens.

Implement `mistyped_literal_suffixes`, `mixed_case_hex_literals`, `zero_prefixed_literal`, `inconsistent_digit_grouping`, `unusual_byte_groupings`, `large_digit_groups`, `unreadable_literal`, `separated_literal_suffix` and `unseparated_literal_suffix`. Reuse the existing syntax pass and numeric tokens. Restrict to direct source syntax. Exclude macro expansion, automatic edits, exact parity, special configuration, and speculative type or name resolution.

## Acceptance criteria

For every named lint compare original positive and negative controls against the pinned Clippy driver. Require primary code, location, multiplicity and warning or error level. Exercise allow and one active level override, and compare edited and reversed served reports to clean. Include decimal, hex, binary, octal, exponent, float and suffixed forms. Check mixed case without misreading suffixes and reject at least one out-of-range mistyped suffix. Integrate partial status with explicit gaps. Verify upstream starts from selected release cases with no extras or prior losses. Pass both profiles and local and fresh clone gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The numbers family matched all 9 registered names on pinned inputs, 70 primary matches and 2 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`tusvywzv`](https://github.com/foundlings/whippy/commit/4a191411dbd8), [`sqwzkkou`](https://github.com/foundlings/whippy/commit/3ada14e02ebe).
