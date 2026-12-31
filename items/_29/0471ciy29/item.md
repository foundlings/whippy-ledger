id: 0471ciy29
kind: task
title: Report proven same-type casts of direct local values
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T19:41:53Z
discovered_from: 0471cb7ca
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found while verifying [#301](https://github.com/foundlings/whippy/issues/301)

## Scope

The independent cast-demand driver reports four legitimate unnecessary_cast diagnostics on parameters, a suffixed local and a closure binding. Whippy asks for their types but suppresses every path operand.

Extend unnecessary_cast to simple unadjusted named values with evidence for a parameter, a suffixed local binding or an explicit closure context. Exclude type-alias targets, uncertain shadowing, unknown adjustments, raw pointers and edits. Reuse the existing worker contract and preserve the current no-evidence control.

## Acceptance criteria

Run the direct local controls in both profiles against the pinned driver. Match the four positive locations and severities and the negative aliased and widening examples. Test missing adjustment evidence and local alias exclusions. Require unchanged number_types and policy controls, zero lost selected or broad replay matches and zero additional extras, plus both integration gates.

## Progress

- [x] Claim the reviewed Qew revision.
- [x] Reproduce the issue in an independent control.
- [x] Verify the corrected queries and existing comparisons.
- [ ] Pass the selected profiles and both gates.
- [ ] Verify the landed changes, ledger and issue.
