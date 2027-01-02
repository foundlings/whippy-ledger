id: 0479tdj32
kind: issue
title: Move repeated integer casts to typed initializers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T00:22:04Z
evidence: tyyvouxl
---
needless_type_cast misses 8 scoped indexed diagnostics. Explicit primitive integer bindings with uniform resolved integer casts and suffixed signed or unsigned literals, literal additions, constants, function and method calls or size_of initializers. Exclude pointer casts, expansion-only uses and general expressions.

- [ ] Recover ui/needless_type_cast.rs lines 191,199,215,223,230,237,245,266. Verify exact MachineApplicable multipart edits, preserving initializer width, and type-only edits for coercible sums. Reject mixed targets and single-use noncoercible cases.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9895 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
