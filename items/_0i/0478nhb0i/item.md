id: 0478nhb0i
kind: issue
title: Check mismatched type parameter positions in impls
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T10:27:11Z
evidence: zkxwtnpw
---
Ten indexed mismatching_type_param_order diagnostics are missing. Written single-segment impl targets resolving to structs, enums and unions with simple type arguments. Ignore lifetimes. Exclude macro expansions, qualified targets and const generics.

- [ ] Recover ten indexed sites in mismatching_type_param_order.rs. Compare at least eight original argument spans with pinned Clippy including swaps, rotations, partial renames, lifetimes, union bounds and same-named types in different scopes. Match levels, dynamic messages and absence of replacement. Reject aligned, fresh and tuple argument cases.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
