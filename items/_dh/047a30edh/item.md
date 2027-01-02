id: 047a30edh
kind: issue
title: Check identifiers against the default Unicode script policy
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T03:38:34Z
evidence: rlnkolwl
---
disallowed_script_idents misses 2 scoped indexed diagnostics. Written identifiers within a file under the default Latin whitelist using unicode-script. Exclude custom script policy, expansion, cross-file deduplication and tool-generated identifiers.

- [ ] Recover disallowed_script_idents.rs 10,14. Match Cyrillic and Katakana names, messages, spans and deny levels once each despite reuse. Reject accented Latin, ASCII and string contents.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9985 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
