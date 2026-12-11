# `src/compiler/clojure-codegen/src/stats.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [stats.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/stats.rs) · **Language:** Rust · **Lines:** 70 · **Functions:** 1 (1 documented)

## Overview

Deterministic structural lowering metrics, returned alongside the object
bytes by `crate::compile_object_with_options_and_stats`. Collecting
these counters never alters generated IR.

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
