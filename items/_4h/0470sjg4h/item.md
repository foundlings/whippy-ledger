id: 0470sjg4h
kind: task
title: Keep explicit dereferences required by trait method arguments
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:53:51Z
discovered_from: 0470qi1b7
evidence: kltoulwt zrnpttxn
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470sjg4h` · Reviewed revision `0470sjg8x`

## Scope

The independent arrayvec source replay finds all 17 expected diagnostics plus three extra `explicit_auto_deref` warnings when forwarding an argument to Ord or PartialOrd. The replay currently enforces only integer division and feature controls.

Use pinned Rust decision logic and typed method parameter information to reject unstable inferred targets. Preserve stable explicit targets, field access and safe worker coercion checks. Extend the existing replay and project comparison tests to protect primary diagnostics on both trusted source replays without any new dependency or compilation by Whippy. Exclude replacement edits, unrelated traits and full project parity.

## Acceptance criteria

Pin trait forwarding and stable direct coercions against driver locations, edits and served reversal. Demonstrate the old extra warnings at `array_string`.rs 542, 564 and 575. Require all 5 itoa and 17 arrayvec findings at the same locations, levels and multiplicity with no misses or extras and matching cold and warm reports. Reject added and missing diagnostics in tests and retain earlier selected matches. Pass the full gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The coercion control matched three fixed and five inferred arguments including the edited reversal. All five itoa and 17 arrayvec locations matched without extras on cold, warm and served inputs. Preserved 20 `explicit_auto_deref` sites. Ten comparison unit tests passed.

Reviewed jj changes include [`kltoulwt`](https://github.com/foundlings/whippy/commit/f300dcdc9c55), [`zrnpttxn`](https://github.com/foundlings/whippy/commit/86f85513d111).
