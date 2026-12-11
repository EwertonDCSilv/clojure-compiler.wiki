# `src/compiler/clojure-interp/src/gensym.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [gensym.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs) · **Language:** Rust · **Lines:** 81 · **Functions:** 3 (3 documented)

## Overview

Generated-name numbering for `gensym` and internal macro expansions (#247).

The CLI expands each namespace's macros in its own `crate::Interp`, and
expansions from different namespaces nest inside one compiled form. A
`GensymCounter` shared by every interpreter of one build therefore keeps
generated names distinct across interpreters; separate counters would restart
and let one macro's local capture another's. Numbering restarts with each
counter, so a build's expansion is deterministic.

## At a glance

- **Defines:** 1 fn, 2 method, 1 struct
- **Entry points** (public or exported): `GensymCounter::next`, `crate::Interp::with_core_and_gensym`
- **Used by:** [lib.rs](clojure-interp-src-lib_rs) (6), [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (3), [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) (3)
- **Depends on:** [lib.rs](clojure-interp-src-lib_rs) (4), [lib.rs](clojure-syntax-src-lib_rs) (2), [lib.rs](clojure-value-src-lib_rs) (2), [namespace.rs](clojure-interp-src-namespace_rs) (1), [strings.rs](clojure-interp-src-strings_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)
- **Exercised by tests in:** [macro_support.rs](clojure-interp-tests-macro_support_rs) (3), [mod.rs](clojure-interp-tests-unit-gensym-mod_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L22) | struct | `GensymCounter` | Source of generated-name numbers; clones share the same sequence. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L26) | method | `GensymCounter::next` | Returns the next number of the shared sequence, starting at 1. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L43) | method | `crate::Interp::with_core_and_gensym` | Creates an interpreter with the bootstrap core whose `gensym` and internal expansions draw numbers from `counter`. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L61) | fn | `gensym` | `(gensym)` and `(gensym prefix)`: a fresh unqualified symbol. |

## Items

### `GensymCounter`

**struct** · `pub` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L22)

```rust
pub struct GensymCounter(Rc<Cell<u64>>);
```

Source of generated-name numbers; clones share the same sequence.

INVARIANT: `GensymCounter::next` never returns the same number twice for
clones of one counter. The interpreter is single-threaded, so `Rc<Cell<_>>`
suffices.

**Used by** (13): `(top level)` in [gensym.rs](clojure-interp-src-gensym_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L24)), `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L43)), `gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L61)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L24)), `Interp` in [lib.rs](clojure-interp-src-lib_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L90)), `new` in [lib.rs](clojure-interp-src-lib_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L105)), `with_gensym` in [lib.rs](clojure-interp-src-lib_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L109)), `with_core` in [lib.rs](clojure-interp-src-lib_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L147)), `(top level)` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L39)), `expand_user_macros` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L70)), `expand_namespace` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L100)), `(top level)` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L7)) and 1 more  
**Exercised by tests** (4): `(top level)` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L3)), `interpreters_sharing_a_gensym_counter_never_repeat_a_name` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L111)), `clones_share_one_increasing_sequence` in [mod.rs](clojure-interp-tests-unit-gensym-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/gensym/mod.rs#L8)), `gensym_names_follow_the_jvm_shapes` in [mod.rs](clojure-interp-tests-unit-gensym-mod_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/gensym/mod.rs#L17))  

| Member | Description |
| --- | --- |
| `0` | — |

### `GensymCounter::next`

**method** · `pub` · in `impl GensymCounter` · [lines 26–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L26-L30)

```rust
pub fn next(&self) -> u64
```

Returns the next number of the shared sequence, starting at 1.

### `crate::Interp::with_core_and_gensym`

**method** · `pub` · in `impl crate::Interp` · [lines 43–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L43-L50)

```rust
pub fn with_core_and_gensym(counter: GensymCounter) -> Result<Interp, String>
```

Creates an interpreter with the bootstrap core whose `gensym` and internal
expansions draw numbers from `counter`.

Interpreters of one build share a counter so that generated names never
repeat across them.

#### Errors

Returns the user-facing message from a failure in the embedded core.

**Used by** (2): `with_core` in [lib.rs](clojure-interp-src-lib_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L147)), `new` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L31))  
**Calls** (7): [`GensymCounter`](clojure-interp-src-gensym_rs), [`CORE_CLJ`](clojure-interp-src-lib_rs), [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_gensym`](clojure-interp-src-lib_rs), [`set_namespace`](clojure-interp-src-namespace_rs), [`load_bootstrap`](clojure-interp-src-strings_rs)  
**Exercised by tests** (1): `interpreters_sharing_a_gensym_counter_never_repeat_a_name` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L112))  

### `gensym`

**fn** · `pub(crate)` · [lines 61–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L61-L76)

```rust
pub(crate) fn gensym(counter: &GensymCounter, args: &[Value]) -> Result<Value, String>
```

`(gensym)` and `(gensym prefix)`: a fresh unqualified symbol.

The name is `G__N` without a prefix, or the prefix's `str` form followed by
`N`, as on the JVM.

#### Errors

Returns a Portuguese message when called with more than one argument.

**Calls** (6): [`GensymCounter`](clojure-interp-src-gensym_rs), [`len`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`print_str`](clojure-value-src-lib_rs)
