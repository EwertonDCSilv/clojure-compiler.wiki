# `src/compiler/clojure-codegen/src/diagnostics.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [diagnostics.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs) · **Language:** Rust · **Lines:** 13 · **Functions:** 2 (0 documented)

## Overview

Single-diagnostic construction helpers for backend errors, all reported
under the stable `E0120` code shared by every codegen-stage failure.

## At a glance

- **Defines:** 2 fn
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (1), [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) (1), [symbols.rs](clojure-codegen-src-symbols_rs) (1)
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (5)
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L6) | fn | `single` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L10) | fn | `single_d` | *undocumented* |

## Items

### `single`

**fn** · `pub(crate)` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L6-L8)

```rust
pub(crate) fn single(msg: impl Into<String>) -> Diagnostics
```

*undocumented.*

**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `single_d`

**fn** · `pub(crate)` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L10-L12)

```rust
pub(crate) fn single_d(msg: impl Into<String>) -> Diagnostic
```

*undocumented.*

**Used by** (3): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L299)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L83)), `gen_symbol_prim` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L109))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (1): `codegen_diagnostics_use_stable_code` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L369))
