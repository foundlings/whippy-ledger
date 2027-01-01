id: 04784szax
kind: issue
title: Recognize written manual_midpoint cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T04:25:54Z
evidence: smolpqsq
---
Whippy misses 13 indexed manual_midpoint diagnostics. Cover written primitive arithmetic with proven types and the effective MSRV. Exclude generated operations and unknown types.

- [ ] Compare division, shifts, float products, signed MSRV boundaries, exact spans and edits against pinned Clippy. Reject chains, wrong constants, overloaded operators and low MSRV.
- [ ] Compare served edits and reversals with clean scans. Recover at least 12 of 13 sites and identify any uncovered macro operands.
- [ ] Retain all previous indexed matches with zero extras, level errors or failed inputs. Verify the default and fresh-clone gates.
