id: 0470pnifk
kind: issue
title: Check naming, layout and item conventions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: wqnwrxyw tvtnpxzn
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnifk` · Reviewed revision `0470pnkip`

## Scope

Whippy has no checks for `similar_names`, `upper_case_acronyms`, `enum_variant_names`, `inconsistent_struct_constructor`, `unnecessary_wraps`, `empty_enum_variants_with_brackets`, `empty_structs_with_brackets`, `module_name_repetitions`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `similar_names`, `upper_case_acronyms`, `enum_variant_names`, `inconsistent_struct_constructor`, `unnecessary_wraps`, `empty_enum_variants_with_brackets`, `empty_structs_with_brackets`, `module_name_repetitions` using the pinned Clippy implementations as guidance. Written local bindings, enums, struct declarations, direct constructors and simple single-expression wrappers. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

## Acceptance criteria

Inspect and record the upstream decision for each name. For every check compare at least one positive and one negative original case against the pinned driver, with exact lint, primary start, multiplicity and level. Include suppression and escalation, and compare complete served reports with clean through an edit and reversal. Select a pinned UI reference for every name. Preserve all prior selected matches without additional selected extras. Run the local and fresh public clone gates. Every check has a real positive, a quiet negative and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The naming controls passed with original, edited and reversed scans, including suppression and escalation. All 8 checks have verified upstream decisions. The selected comparison found 60 primary sites with 4 misses. The ordinary replay matched 60 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`wqnwrxyw`](https://github.com/foundlings/whippy/commit/aaded5d4ce59), [`tvtnpxzn`](https://github.com/foundlings/whippy/commit/6ce8d9ee9570).
