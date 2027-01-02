id: 047aia1g5
kind: issue
title: Preserve patch versions in written MSRV diagnostics
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T08:50:26Z
discovered_from: 047ahxic8
evidence: umttowny
---
A pinned differential with written 1.70.1 on integer isqrt and const Cell::get reports 1.70.0 in both Whippy messages because the shared written MSRV parser discards patch values. Preserve major, minor and patch in incompatible_msrv written overrides, default an omitted patch to zero, preserve all existing two-component callers. Exclude manifest and config precedence, expansion and indirect-call support.

- [ ] Compare original written 1.70.1, 1.70 and supported overrides with pinned Clippy for both runtime and const calls including exact messages, primary ranges, levels, no edits and served reversals. Test below, equal and above a synthetic 1.80.2 stabilization boundary and reject malformed patches. Preserve all indexed matches with no extras, wrong levels or failures, run version_policy and fresh and local gates.
