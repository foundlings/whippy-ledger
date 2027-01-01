id: 0478cexeo
kind: issue
title: Honor clippy::default on all-only lint declarations
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:01:37Z
discovered_from: 0478byy0k
evidence: oxvrmwux
---
A declaration survey found 68 pinned default members listed under all but missing default. On u8::from(n), allow(clippy::default) leaves a Whippy warning where Clippy is quiet. Only selector matching for clippy::default and all, keeping explicit lint precedence and profile restrictions. No detection changes.

- [ ] Verify every one of the 68 identified declarations has pinned default membership and explicit all. Match both selectors in both directions on default members and neither on nursery-only members. Verify unrelated non-Clippy groups are unaffected.
- [ ] Compare pinned driver and Whippy on useless_conversion and a nursery control under default, allow(default), deny(default), allow(all), deny(all) and explicit allow overriding deny(default). Run existing level and group tests.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
