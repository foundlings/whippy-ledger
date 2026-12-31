id: 0476y9jjj
kind: issue
title: Recognize active must-use attributes and ControlFlow payloads
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:18:04Z
evidence: qwnzlywtmmvw klznxkxltoys qtvmryzmuzly vsyzzrontyxm oqqoxmqlwslq wrvnylykouzw oryuovolzzym nwyxossxoypw
---
Three double_must_use starts are missing without procedural macro involvement.

Active cfg_attr(all(), ...) with a reasonless must_use in either attribute position and standard ControlFlow with an uninhabited standard Infallible break type and must-use continue payload. Include direct standard imports. Exclude general cfg evaluation, generated attributes, proc macro execution and fixes.

- [x] Compare the targeted 1.100 UI starts with the recorded baseline. Recover double_must_use.rs:65 and double_must_use_unfixable.rs:5,11.
- [x] Run original driver comparisons with Whippy in both profiles at warn and deny, including a served repair and reversal. Exclude default unit payload, inactive any(), reasoned attributes, ordinary payloads and shadowed ControlFlow and Infallible. Edit the payload and the predicate separately and reverse each edit. Compare original controls with Rust 1.100 at warn and deny in both profiles including suppression and expectation. Require equal clean and served edit and reversal reports.  No missing or additional control diagnostics, duplicates, severity changes or stale results.
- [x] Regenerate coverage, run the full ordinary replay against the prior record and run sh scripts/gate.sh. Retain all prior matches with zero indexed extras, duplicates, failed inputs or wrong levels. The gate exits zero.
