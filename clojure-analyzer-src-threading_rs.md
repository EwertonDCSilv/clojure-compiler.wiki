# `src/compiler/clojure-analyzer/src/threading.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [threading.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/threading.rs) · **Language:** Rust · **Lines:** 53 · **Functions:** 1 (1 documented)

## Overview

Threading macros for the user-macro stage (issue #379).

The CLI expands user macros before semantic analysis, while the analyzer
expands core macros such as `->` afterwards. A user macro written as a
threading step, `(-> ctx (bind *x* v))`, would then be called with only the
arguments written in the step. The JVM expands the outer form first, so
`expand_threading` lets the user-macro stage thread one call before it
expands the steps. The analyzer later sees only the threaded calls.

Locals generated here are named `__cljn_mx_<prefix>_<n>`, disjoint from the
analyzer's own `__cljn_<prefix>_<n>` names, so the two stages cannot capture
each other's bindings.

## At a glance

- **Defines:** 1 const, 1 fn
- **Entry points** (public or exported): `expand_threading`
- **Used by:** [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (2), [lib.rs](clojure-analyzer-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-threading-mod_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/threading.rs#L19) | const | `THREADING_MACROS` | The threading macros the user-macro stage expands first. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/threading.rs#L25) | fn | `expand_threading` | Expands threading macro call `(name args...)` once, or returns `None` when `name` is not in `THREADING_MACROS` or the call is malformed, leaving it to the anal… |

## Items

### `THREADING_MACROS`

**const** · `pub` · [lines 19–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/threading.rs#L19)

```rust
pub const THREADING_MACROS: [&str; 6]
```

The threading macros the user-macro stage expands first.

**Used by** (2): `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/lib.rs#L24)), `thread` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L240))  
**Exercised by tests** (1): `other_names_and_malformed_calls_are_left_alone` in [mod.rs](clojure-analyzer-tests-unit-threading-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L43))  

### `expand_threading`

**fn** · `pub` · [lines 25–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/threading.rs#L25-L48)

```rust
pub fn expand_threading(
    name: &str,
    args: &[SForm],
    span: Span,
    counter: &mut u64,
) -> Option<SForm>
```

Expands threading macro call `(name args...)` once, or returns `None` when
`name` is not in `THREADING_MACROS` or the call is malformed, leaving it
to the analyzer's diagnostics. `counter` numbers the generated locals and
must persist across the calls of one expansion stage.

**Used by** (1): `thread` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L243))  
**Calls** (2): [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `threaded` in [mod.rs](clojure-analyzer-tests-unit-threading-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L8))
