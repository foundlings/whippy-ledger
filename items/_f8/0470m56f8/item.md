id: 0470m56f8
kind: issue
title: Check documentation comments and literal markup
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: zskpsyvm uwxvlvwq
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m56f8` · Reviewed revision `0470m58jq`

## Scope

Whippy misses 6 related Clippy checks on ordinary projects. `four_forward_slashes`, `empty_docs`, `doc_comment_double_space_linebreaks`, `doc_link_with_quotes`, `doc_suspicious_footnotes`, `needless_doctest_main` are untracked by the current scanner.

Implement partial checks for `four_forward_slashes`, `empty_docs`, `doc_comment_double_space_linebreaks`, `doc_link_with_quotes`, `doc_suspicious_footnotes`, `needless_doctest_main`. Include outer and inner doc comments, ordinary comments, code fences, Markdown links and empty content. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include outer and inner doc comments, ordinary comments, code fences, Markdown links and empty content. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The docs family matched all 6 registered names on pinned inputs, 36 primary matches and 4 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`zskpsyvm`](https://github.com/foundlings/whippy/commit/62fcbbf4bc93), [`uwxvlvwq`](https://github.com/foundlings/whippy/commit/1c9db4171395).
