id: 04716h80y
kind: issue
title: Isolate import-rename edits and malformed per-rule settings
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
---
The current config edit leaves the enforced import rename enabled and only malformed import renames are tested, leaving the other three parse failures unverified.

Only enforced-import-renames, disallowed-fields, await-holding-invalid-types and excessive-nesting-threshold on the existing Range and String fixture.

- [ ] Extend scripts/check-policy_settings.py to change each setting separately, reverse it and compare with clean and pinned results. Exercise malformed values for each, disabled settings, allow and deny. Four isolated edit reversals agree in both profiles, four malformed settings fail setup with clippy_config_parse, disabled and allowed cases stay quiet and denied sites are errors.
