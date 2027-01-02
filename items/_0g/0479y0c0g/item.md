id: 0479y0c0g
kind: issue
title: Detect bounds repeated across generic and trait declarations
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T01:56:27Z
evidence: opmwsrpw
---
trait_duplication_in_bounds misses 8 scoped indexed diagnostics. Written matching inline and where bounds for type parameters, plus trait supertraits repeated on method Self predicates. Include identical simple associated type equalities. Exclude alias equivalence, complex projections and expansion.

- [ ] Recover trait_duplication_in_bounds_unfixable.rs lines 7 twice,38,53,60 twice,66,103. Match six original warnings including two pairs on the same line and no edits. Reject distinct traits, mismatched associated types and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9941 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
