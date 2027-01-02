id: 047ao3803
kind: issue
title: Check function-local glob leaves in nested and spaced imports
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:28:33Z
evidence: wkxxuklu wkokknvm onwwonyq qrosywtl
---
wildcard_imports misses 3 pinned sites at ui/wildcard_imports.rs lines [154, 154, 205].

Private function-body imports of direct public functions from inline modules via self::{left::*,right::*} or a whitespace-split crate::module::* path. Require uniquely attributable direct calls. Exclude reexports, external crates and macro imports.

- [ ] Run the original controls against pinned Clippy and Whippy. Require two distinct nested leaf edits and the spaced path edit on original controls. Exclude unused sibling globs, explicit shadow imports, public reexports and prelude imports. Require identical ordered primary ranges, messages, levels, replacements and applicability. Explicit allow suppresses all. Served edits and reversals equal fresh runs.
- [ ] Regenerate status and catalog and replay pinned UI on the combined tip. Run local and fresh clone gates. All 10108 prior matches retained and all 3 named occurrences recovered with zero extras, wrong levels and failed inputs. Gates pass. Document remaining gaps.
