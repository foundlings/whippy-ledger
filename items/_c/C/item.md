id: C
kind: epic
title: Cover enough active Rust checks to retire expensive Clippy runs on large projects
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-28T10:36:38Z
---
Qew `C` tracks which Clippy jobs can be retired on large Rust projects. Whippy must never compile the inspected workspace or execute its build scripts or procedural macros.

## How to read the checks

A checked delivery has landed, passed the local and fresh public gates and been completed in Qew. Each issue contains its scope, acceptance checks and evidence. A checked delivery can still have documented gaps. Compare the [measured results](https://github.com/foundlings/whippy/blob/main/docs/measurements.md) before changing CI.

The [review workflow](https://github.com/foundlings/whippy/issues/241) uses one pull request per agent for each parallel delivery. [Issue #240](https://github.com/foundlings/whippy/issues/240) tracks this checklist.

## First delivery verified on main

The [reviewed changes](https://github.com/foundlings/whippy/commit/d9016a51c0ba) passed the local gate. A fresh public checkout passed the gate in two parts after a replay timeout. The broad UI comparison and the evidence mirror were verified separately.

- [x] [#161](https://github.com/foundlings/whippy/issues/161) · Qew `0470kwa6t` · Cover numeric literal spelling and digit grouping
- [x] [#162](https://github.com/foundlings/whippy/issues/162) · Qew `0470kwj0k` · Cover direct statement layout and suspicious operator spacing
- [x] [#163](https://github.com/foundlings/whippy/issues/163) · Qew `0470kwr2w` · Cover redundant branches, boolean results and empty loops
- [x] [#164](https://github.com/foundlings/whippy/issues/164) · Qew `0470m55sm` · Detect redundant visibility, import and module forms
- [x] [#165](https://github.com/foundlings/whippy/issues/165) · Qew `0470m55er` · Detect misleading string and character literal spellings
- [x] [#166](https://github.com/foundlings/whippy/issues/166) · Qew `0470m55hm` · Check explicit lint attributes and test annotations
- [x] [#167](https://github.com/foundlings/whippy/issues/167) · Qew `0470m55q6` · Check written configuration and attribute syntax
- [x] [#168](https://github.com/foundlings/whippy/issues/168) · Qew `0470m55ts` · Check binding names, parameters and explicit placeholders
- [x] [#169](https://github.com/foundlings/whippy/issues/169) · Qew `0470m55zr` · Detect redundant pattern components and match syntax
- [x] [#170](https://github.com/foundlings/whippy/issues/170) · Qew `0470m564k` · Detect source-level item placement and declaration issues
- [x] [#171](https://github.com/foundlings/whippy/issues/171) · Qew `0470m56ah` · Check written function signatures and generic constraints
- [x] [#172](https://github.com/foundlings/whippy/issues/172) · Qew `0470m56bk` · Check signed and unsigned arithmetic with literal operands
- [x] [#173](https://github.com/foundlings/whippy/issues/173) · Qew `0470m56cw` · Detect needless control transfers and discarded results
- [x] [#174](https://github.com/foundlings/whippy/issues/174) · Qew `0470m56f8` · Check documentation comments and literal markup
- [x] [#175](https://github.com/foundlings/whippy/issues/175) · Qew `0470m56jz` · Recognize simple loops and range patterns
- [x] [#176](https://github.com/foundlings/whippy/issues/176) · Qew `0470m56nn` · Recognize approximate standard numeric constants and float spelling
- [x] [#177](https://github.com/foundlings/whippy/issues/177) · Qew `0470m56uz` · Check built-in output macro usage and empty formats
- [x] [#178](https://github.com/foundlings/whippy/issues/178) · Qew `0470m570u` · Detect redundant primitive boolean expressions and comparisons
- [x] [#179](https://github.com/foundlings/whippy/issues/179) · Qew `0470m574v` · Check directly written nested reference and collection types
- [x] [#180](https://github.com/foundlings/whippy/issues/180) · Qew `0470m57de` · Recognize direct literal unwrap and expect calls
- [x] [#182](https://github.com/foundlings/whippy/issues/182) · Qew `0470nb99s` · Check undeclared Cargo feature values in conditional attributes
- [x] [#183](https://github.com/foundlings/whippy/issues/183) · Qew `0470nri53` · Respect scoped minimum versions for approximate floating constants
- [x] [#184](https://github.com/foundlings/whippy/issues/184) · Qew `0470nuvdp` · Distinguish single remaining variants and suppress false Option and Result wildcard errors
- [x] [#185](https://github.com/foundlings/whippy/issues/185) · Qew `0470oqw4b` · Integrate twenty parallel rule changes and verify the expanded Clippy corpus
- [x] [#186](https://github.com/foundlings/whippy/issues/186) · Qew `0470pa4ab` · Review recently integrated checks against the pinned compiler and Clippy implementations
- [x] [#207](https://github.com/foundlings/whippy/issues/207) · Qew `0470ppx2h` · Correct reproduced default diagnostics exposed by the source review
- [x] [#209](https://github.com/foundlings/whippy/issues/209) · Qew `0470qnzco` · Complete the pinned Rust decision map for pre-existing rules
- [x] [#210](https://github.com/foundlings/whippy/issues/210) · Qew `0470r1pcv` · Apply the two indexing exemptions only at their intended sites
- [x] [#211](https://github.com/foundlings/whippy/issues/211) · Qew `0470rhy52` · Compare integer pattern values before recommending an arm merge
- [x] [#217](https://github.com/foundlings/whippy/issues/217) · Qew `0470sok6i` · Verify semantic cache replays by request and retain the new extraction evidence

## Expanded checks verified on main

The [reviewed changes](https://github.com/foundlings/whippy/commit/3a204a17483f61917034821a79ccf4ef2468fa78) passed `sh scripts/gate.sh --full` locally and from a fresh public clone. The fresh broad comparison reproduced 4,076 matches, 6,360 misses, two parse failures and no extras or severity differences. The Qew evidence was read back from the public ledger.

- [x] [#187](https://github.com/foundlings/whippy/issues/187) · Qew `0470pngfr` · Check documentation text and example markup
- [x] [#188](https://github.com/foundlings/whippy/issues/188) · Qew `0470pngqd` · Check standard trait implementation consistency
- [x] [#189](https://github.com/foundlings/whippy/issues/189) · Qew `0470pngn4` · Measure nested types and long functions
- [x] [#190](https://github.com/foundlings/whippy/issues/190) · Qew `0470pngab` · Check public documentation contracts
- [x] [#191](https://github.com/foundlings/whippy/issues/191) · Qew `0470pngsk` · Check conventional public constructors and attributes
- [x] [#192](https://github.com/foundlings/whippy/issues/192) · Qew `0470pngwz` · Check control flow and unit-returning blocks
- [x] [#193](https://github.com/foundlings/whippy/issues/193) · Qew `0470pnh2g` · Check repeated and redundant assignments
- [x] [#194](https://github.com/foundlings/whippy/issues/194) · Qew `0470pnh34` · Detect arithmetic identities and impossible comparisons
- [x] [#195](https://github.com/foundlings/whippy/issues/195) · Qew `0470pnh57` · Detect iterator step and loop mistakes
- [x] [#196](https://github.com/foundlings/whippy/issues/196) · Qew `0470pnhc3` · Simplify iterator transformations
- [x] [#197](https://github.com/foundlings/whippy/issues/197) · Qew `0470pnhg8` · Check standard Option and Result transformations
- [x] [#198](https://github.com/foundlings/whippy/issues/198) · Qew `0470pnhpd` · Check implicit ownership and reference conversions
- [x] [#199](https://github.com/foundlings/whippy/issues/199) · Qew `0470pnhwm` · Check empty comparisons and collection access
- [x] [#200](https://github.com/foundlings/whippy/issues/200) · Qew `0470pnhxk` · Check redundant string operations
- [x] [#201](https://github.com/foundlings/whippy/issues/201) · Qew `0470pnhza` · Check literal formatting and assertions
- [x] [#202](https://github.com/foundlings/whippy/issues/202) · Qew `0470pni02` · Check vector allocation and mutation
- [x] [#203](https://github.com/foundlings/whippy/issues/203) · Qew `0470pni0p` · Check file handling and I/O usage
- [x] [#204](https://github.com/foundlings/whippy/issues/204) · Qew `0470pni8j` · Detect suspect pointer casts and arithmetic
- [x] [#205](https://github.com/foundlings/whippy/issues/205) · Qew `0470pni9g` · Simplify pattern matching and destructuring
- [x] [#206](https://github.com/foundlings/whippy/issues/206) · Qew `0470pnifk` · Check naming, layout and item conventions
- [x] [#208](https://github.com/foundlings/whippy/issues/208) · Qew `0470qi1b7` · Combine 159 Clippy checks and measure their coverage across fixtures and projects
- [x] [#212](https://github.com/foundlings/whippy/issues/212) · Qew `0470ri67a` · Retain sign risk for wrapping powers with even exponents
- [x] [#213](https://github.com/foundlings/whippy/issues/213) · Qew `0470s0v99` · Match checked power extraction in the Clippy cast profile
- [x] [#214](https://github.com/foundlings/whippy/issues/214) · Qew `0470sdt2r` · Remove branch, Markdown, comparison and indexing false positives
- [x] [#215](https://github.com/foundlings/whippy/issues/215) · Qew `0470se0h4` · Check `suspicious_to_owned` and avoid duplicate `implicit_clone` on Cow
- [x] [#216](https://github.com/foundlings/whippy/issues/216) · Qew `0470sjg4h` · Keep explicit dereferences required by trait method arguments
- [x] [#218](https://github.com/foundlings/whippy/issues/218) · Qew `0470t1ygj` · Check effective visibility before recommending Default
- [x] [#219](https://github.com/foundlings/whippy/issues/219) · Qew `0470t55a3` · Retain cache fan-out checks when documentation requires worker evidence

## Reviewed parallel assignments

Each assignment has a distinct PR with verified controls. [Issue #241](https://github.com/foundlings/whippy/issues/241) tracks the review. [PR #272](https://github.com/foundlings/whippy/pull/272) tracks the combined verification. An unchecked issue still awaits landing or fresh public verification.

- [ ] [#220](https://github.com/foundlings/whippy/issues/220) · Qew `0470trpen` · Check reference, slice and pointer transmutes · [PR #253](https://github.com/foundlings/whippy/pull/253)
- [ ] [#221](https://github.com/foundlings/whippy/issues/221) · Qew `0470trps9` · Check raw pointers and exposed references · [PR #255](https://github.com/foundlings/whippy/pull/255)
- [ ] [#222](https://github.com/foundlings/whippy/issues/222) · Qew `0470trpmp` · Check initialization and replacement idioms · [PR #254](https://github.com/foundlings/whippy/pull/254)
- [ ] [#223](https://github.com/foundlings/whippy/issues/223) · Qew `0470trp17` · Check transmute target and source constraints · [PR #252](https://github.com/foundlings/whippy/pull/252)
- [ ] [#224](https://github.com/foundlings/whippy/issues/224) · Qew `0470trpth` · Check unit operands, values and calls · [PR #256](https://github.com/foundlings/whippy/pull/256)
- [ ] [#225](https://github.com/foundlings/whippy/issues/225) · Qew `0470trput` · Check numeric range and saturation idioms · [PR #257](https://github.com/foundlings/whippy/pull/257)
- [ ] [#226](https://github.com/foundlings/whippy/issues/226) · Qew `0470trpya` · Check numeric conversions and bit count idioms · [PR #258](https://github.com/foundlings/whippy/pull/258)
- [ ] [#227](https://github.com/foundlings/whippy/issues/227) · Qew `0470trpz7` · Check string pattern and comparison idioms · [PR #259](https://github.com/foundlings/whippy/pull/259)
- [ ] [#228](https://github.com/foundlings/whippy/issues/228) · Qew `0470trq3e` · Check formatting calls and implementations · [PR #260](https://github.com/foundlings/whippy/pull/260)
- [ ] [#229](https://github.com/foundlings/whippy/issues/229) · Qew `0470trq6f` · Check loop progress and useless expressions · [PR #261](https://github.com/foundlings/whippy/pull/261)
- [ ] [#230](https://github.com/foundlings/whippy/issues/230) · Qew `0470trqd7` · Check iterator progress and consumers · [PR #262](https://github.com/foundlings/whippy/pull/262)
- [ ] [#231](https://github.com/foundlings/whippy/issues/231) · Qew `0470trqic` · Check manual iteration and updates · [PR #263](https://github.com/foundlings/whippy/pull/263)
- [ ] [#232](https://github.com/foundlings/whippy/issues/232) · Qew `0470trqit` · Check Option and Result control flow · [PR #264](https://github.com/foundlings/whippy/pull/264)
- [ ] [#233](https://github.com/foundlings/whippy/issues/233) · Qew `0470trqj0` · Check fallback expressions and optional values · [PR #265](https://github.com/foundlings/whippy/pull/265)
- [ ] [#234](https://github.com/foundlings/whippy/issues/234) · Qew `0470trqqi` · Check bounds, exported results and allocations · [PR #266](https://github.com/foundlings/whippy/pull/266)
- [ ] [#235](https://github.com/foundlings/whippy/issues/235) · Qew `0470trqs0` · Check collection and field initialization patterns · [PR #267](https://github.com/foundlings/whippy/pull/267)
- [ ] [#236](https://github.com/foundlings/whippy/issues/236) · Qew `0470trquj` · Check built-in naming conventions · [PR #268](https://github.com/foundlings/whippy/pull/268)
- [ ] [#237](https://github.com/foundlings/whippy/issues/237) · Qew `0470trqzb` · Check redundant syntax and labels in ordinary Rust · [PR #269](https://github.com/foundlings/whippy/pull/269)
- [ ] [#238](https://github.com/foundlings/whippy/issues/238) · Qew `0470trr2v` · Check forgotten and discarded Rust values · [PR #270](https://github.com/foundlings/whippy/pull/270)
- [ ] [#239](https://github.com/foundlings/whippy/issues/239) · Qew `0470trr37` · Check reachability and redundant bindings · [PR #271](https://github.com/foundlings/whippy/pull/271)


## Shared controls and unsupported syntax

- [ ] [#250](https://github.com/foundlings/whippy/issues/250) · Qew `04715cpfj` · Restore the shared compiler and fixture controls for the expanded registry
- [ ] [#251](https://github.com/foundlings/whippy/issues/251) · Qew `04715cpnj` · Handle ergonomic async closure captures in the ordinary UI replay

## Remaining default Clippy checks

The pinned catalog still has 121 unregistered default checks before these changes. The ordinary replay has expected sites for 82 of them. Each delivery needs original compiler controls, a separate review and a clean public replay.

- [ ] [#273](https://github.com/foundlings/whippy/issues/273) · Qew `04716h6ch` · Check iterator ends and avoid redundant cloning
- [ ] [#274](https://github.com/foundlings/whippy/issues/274) · Qew `04716h6pc` · Check character predicates, slicing and byte traversal
- [ ] [#275](https://github.com/foundlings/whippy/issues/275) · Qew `04716h6fv` · Check filtered, flattened and discarded iterator results
- [ ] [#276](https://github.com/foundlings/whippy/issues/276) · Qew `04716h6gc` · Check slice sizing and repeated collection operations
- [ ] [#277](https://github.com/foundlings/whippy/issues/277) · Qew `04716h6s6` · Check owned comparisons and optional views
- [ ] [#278](https://github.com/foundlings/whippy/issues/278) · Qew `04716h6ui` · Check redundant borrows and owned parameters
- [ ] [#279](https://github.com/foundlings/whippy/issues/279) · Qew `04716h6uo` · Check bit rotations, floating classifications and guarded arithmetic
- [ ] [#280](https://github.com/foundlings/whippy/issues/280) · Qew `04716h71f` · Check operator implementations and method identity
- [ ] [#281](https://github.com/foundlings/whippy/issues/281) · Qew `04716h72z` · Check derivable implementations, unit values and names
- [ ] [#282](https://github.com/foundlings/whippy/issues/282) · Qew `04716h768` · Check recursive calls and loop state
- [ ] [#283](https://github.com/foundlings/whippy/issues/283) · Qew `04716h7dy` · Check redundant branches, blocks and exchanges
- [ ] [#284](https://github.com/foundlings/whippy/issues/284) · Qew `04716h7jz` · Check nested futures and wake operations
- [ ] [#285](https://github.com/foundlings/whippy/issues/285) · Qew `04716h7ka` · Check lock guards, shared ownership and suspension points
- [ ] [#286](https://github.com/foundlings/whippy/issues/286) · Qew `04716h7qa` · Check drop semantics, const values and standard helpers
- [ ] [#287](https://github.com/foundlings/whippy/issues/287) · Qew `04716h7zo` · Check macro scopes, assembly operands and C strings
- [ ] [#288](https://github.com/foundlings/whippy/issues/288) · Qew `04716h7rq` · Check unhandled children, input and path operations
- [ ] [#289](https://github.com/foundlings/whippy/issues/289) · Qew `04716h80f` · Check documentation structure, attributes and module reuse
- [ ] [#290](https://github.com/foundlings/whippy/issues/290) · Qew `04716h80y` · Check configured renames, fields, guards and nesting
- [ ] [#291](https://github.com/foundlings/whippy/issues/291) · Qew `04716h84j` · Check lint priorities and minimum supported Rust versions
- [ ] [#292](https://github.com/foundlings/whippy/issues/292) · Qew `04716h875` · Check invalid patterns and repeated regular expression construction

## Gate and integration work

- [x] [#240](https://github.com/foundlings/whippy/issues/240) · Qew `0470uhies` · Connect the breadth checklist to issues, reviews and verification
- [ ] [#241](https://github.com/foundlings/whippy/issues/241) · Qew `0470umq59` · Review the next 20 rule families in separate pull requests
- [x] [#242](https://github.com/foundlings/whippy/issues/242) · Qew `0470uriar` · Preserve the repaired statement control alongside the never_loop diagnostic
- [x] [#249](https://github.com/foundlings/whippy/issues/249) · Qew `0470xrx82` · Keep the edit gate offline and run compiler checks only on demand

## Frozen workspace comparison

- [ ] [#243](https://github.com/foundlings/whippy/issues/243) · Qew `0470vi7bj` · Recognize negated predicates and compound Boolean expressions · [PR #304](https://github.com/foundlings/whippy/pull/304)
- [ ] [#244](https://github.com/foundlings/whippy/issues/244) · Qew `0470vi73v` · Report distinct diagnostic sites alongside strict occurrence counts · [PR #304](https://github.com/foundlings/whippy/pull/304)
- [ ] [#245](https://github.com/foundlings/whippy/issues/245) · Qew `0470vi7n7` · Detect stable sorting of primitive slices · [PR #304](https://github.com/foundlings/whippy/pull/304)
- [ ] [#246](https://github.com/foundlings/whippy/issues/246) · Qew `0470vi7ge` · Recognize unnecessary wrappers in success-only functions · [PR #304](https://github.com/foundlings/whippy/pull/304)
- [ ] [#247](https://github.com/foundlings/whippy/issues/247) · Qew `0470vi7uh` · Check unnecessary Debug formatting at supported value sites · [PR #304](https://github.com/foundlings/whippy/pull/304)
- [ ] [#248](https://github.com/foundlings/whippy/issues/248) · Qew `0470vi7t2` · Check non-normalized Unicode literals · [PR #304](https://github.com/foundlings/whippy/pull/304)

## Worker demand and finding regressions

- [ ] [#293](https://github.com/foundlings/whippy/issues/293) · Qew `04717v3ez` · Skip mutable key queries on unrelated type paths · [PR #299](https://github.com/foundlings/whippy/pull/299)
- [ ] [#294](https://github.com/foundlings/whippy/issues/294) · Qew `04718523v` · Avoid unit argument queries when syntax proves a non-unit value · [PR #299](https://github.com/foundlings/whippy/pull/299)
- [ ] [#295](https://github.com/foundlings/whippy/issues/295) · Qew `04718u0fw` · Match the actual filter in retain assignments · [PR #299](https://github.com/foundlings/whippy/pull/299)
- [ ] [#296](https://github.com/foundlings/whippy/issues/296) · Qew `04718u0co` · Count map bindings used by macros · [PR #299](https://github.com/foundlings/whippy/pull/299)
- [ ] [#297](https://github.com/foundlings/whippy/issues/297) · Qew `04718u08y` · Resolve Rust variable names before linting ambiguous patterns · [PR #299](https://github.com/foundlings/whippy/pull/299)
- [ ] [#298](https://github.com/foundlings/whippy/issues/298) · Qew `04719inbj` · Check borrowed and character retain patterns · [PR #299](https://github.com/foundlings/whippy/pull/299)

## Direct constructors and numeric casts

- [ ] [#300](https://github.com/foundlings/whippy/issues/300) · Qew `0471cb79d` · Avoid worker queries for known unit-struct constructors · [PR #303](https://github.com/foundlings/whippy/pull/303)
- [ ] [#301](https://github.com/foundlings/whippy/issues/301) · Qew `0471cb7ca` · Keep decidable primitive casts out of the worker · [PR #303](https://github.com/foundlings/whippy/pull/303)
- [ ] [#302](https://github.com/foundlings/whippy/issues/302) · Qew `0471ciy29` · Report proven same-type casts of direct local values · [PR #303](https://github.com/foundlings/whippy/pull/303)
