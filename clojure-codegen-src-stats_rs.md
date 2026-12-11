# `src/compiler/clojure-codegen/src/stats.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [stats.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/stats.rs) · **Language:** Rust · **Lines:** 70 · **Functions:** 1 (1 documented)

## Overview

Deterministic structural lowering metrics, returned alongside the object
bytes by `crate::compile_object_with_options_and_stats`. Collecting
these counters never alters generated IR.

## At a glance

- **Defines:** 1 method, 1 struct
- **Entry points** (public or exported): `OptimizationStats::to_json`
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (4), [main.rs](clojure-native-cli-src-main_rs) (1)
- **Exercised by tests in:** [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) (2), [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/stats.rs#L7) | struct | `OptimizationStats` | Deterministic aggregate structural metrics for optional lowering. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/stats.rs#L38) | method | `OptimizationStats::to_json` | Renders stable JSON without introducing a serialization dependency. |

## Items

### `OptimizationStats`

**struct** · `pub` · [lines 7–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/stats.rs#L7-L34)

```rust
pub struct OptimizationStats
```

Deterministic aggregate structural metrics for optional lowering.

**Used by** (5): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L46)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L146)), `FnGen` in [lib.rs](clojure-codegen-src-lib_rs) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L438)), `new` in [lib.rs](clojure-codegen-src-lib_rs) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L454)), `(top level)` in [stats.rs](clojure-codegen-src-stats_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/stats.rs#L36))  
**Exercised by tests** (2): `(top level)` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L4)), `compile_stats` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L6))  

| Member | Description |
| --- | --- |
| `generic_entries` | Generic callable entries emitted. |
| `specialized_entries` | Raw-fixnum internal entries emitted. |
| `generic_direct_calls` | Direct calls through the generic callable ABI. |
| `specialized_direct_calls` | Direct calls through the raw-fixnum ABI. |
| `generic_argv_spills` | Arguments spilled solely to form generic `argv`. |
| `root_slots` | Compact fixed root slots reserved across generated functions. |
| `root_frame_entries` | Shadow-stack frame entries emitted. |
| `root_stores` | Stores emitted into fixed local root slots. |
| `raw_fixnum_bindings` | Local definitions kept as untagged fixnum payloads. |
| `runtime_abi_calls` | Calls emitted to imported C runtime symbols. |
| `gc_sp_global_stores` | Stores to the `gc_sp` global emitted by the codegen. |

### `OptimizationStats::to_json`

**method** · `pub` · in `impl OptimizationStats` · [lines 38–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/stats.rs#L38-L68)

```rust
pub fn to_json(&self) -> String
```

Renders stable JSON without introducing a serialization dependency.

**Used by** (1): `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L400))  
**Exercised by tests** (1): `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L180))
