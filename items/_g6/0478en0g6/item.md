id: 0478en0g6
kind: issue
title: Check large errors behind return aliases and explicit Ok constructors
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:46:35Z
evidence: pzvntqrz
---
The worker misses an aliased Result return at result_large_err.rs:37 and a closure with explicit Ok type arguments at line 150. Both also fail on an original 256-byte array. Only free function returns through local single-parameter aliases that resolve to standard Result with concrete error layout, and non-async closures returning a direct standard Ok expression with two explicit type arguments. Keep the 128-byte default threshold. No general type inference, generic error layouts or configuration work.

- [ ] Recover result_large_err.rs lines 37 and 150 and retain ten prior matches. Compare primary ranges, message, severity and no edits with the pinned driver for each shape at 128 and 256 bytes.
- [ ] Exclude 127-byte, custom Result and custom Ok controls. Compare served shrink and reversal with clean scans. Run check-closure-err.py.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
