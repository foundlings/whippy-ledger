id: 0470nuvdp
kind: task
title: Distinguish single remaining variants and suppress false Option and Result wildcard errors
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:17:50Z
discovered_from: 0470mhb7m
evidence: pnqvrkop wonktrkt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470nuvdp` · Reviewed revision `0470nuvje`

## Scope

The fixed Whippy workspace comparison reports eight extra `wildcard_enum_match_arm` errors on Option and Result. The driver also distinguishes a single uncovered variant from a wildcard covering several. Whippy only records the presence of an uncovered variant.

Use resolved enum definitions in the existing worker and one independent `match_wildcard_for_single_variants` rule. Check direct final catch-alls, references, aliases, bindings, partial tuple payloads, preceding guards and non-exhaustive enums. Exclude full nested exhaustiveness proofs, generated patterns, automatic edits and speculative path spelling. Do not build inspected packages.

## Acceptance criteria

Prove the eight extras disappear on the same frozen 22-package source with the original Cargo report. Compare new original controls against the pinned Clippy driver with both rules together and individually, including local types named Option or Result and real standard aliases. Check warning or denial, allow, partial payloads, referenced patterns, changed and reversed served results. Match the ten pinned single-variant sites and preserve all eight pinned wildcard sites with zero extra selected Clippy findings. Refresh status, inventory and retained UI evidence, then pass local and fresh-clone gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

check-wildcards.py matched 11 sites with two independent policies, payload edit and reversal. Eighteen selected sites matched. Eight spurious multi-variant findings disappeared.

Reviewed jj changes include [`pnqvrkop`](https://github.com/foundlings/whippy/commit/856986408c3a), [`wonktrkt`](https://github.com/foundlings/whippy/commit/e5d4f405a78a).
