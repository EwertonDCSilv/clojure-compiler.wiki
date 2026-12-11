# `src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/var_objects](clojure-analyzer-tests-unit-var_objects) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs) · **Language:** Rust · **Lines:** 76 · **Functions:** 2 (2 documented)

## Overview

Unit tests for var_objects.rs.

## At a glance

- **Defines:** 2 fn, 4 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (7), [var_objects.rs](clojure-analyzer-src-var_objects_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-syntax-src-lib_rs) (2), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L8) | fn | `diagnostics` | The diagnostics of analyzing program `source` as `code message` lines. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L21) | fn | `var_rejected` | Whether analyzing `source` reports a `var` diagnostic. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L28) | test | `var_form_interns_by_qualified_name_with_a_qualified_getter` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L42) | test | `with_bindings_expands_to_with_bindings_star_with_a_thunk` | *test; its name states the checked behavior* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L54) | test | `var_resolves_own_aliased_and_referred_definitions` | *test; its name states the checked behavior* |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L64) | test | `var_rejects_locals_literals_and_wrong_arity` | *test; its name states the checked behavior* |

## Items

### `diagnostics`

**fn** · `private` · [lines 8–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L8-L18)

```rust
fn diagnostics(source: &str) -> Vec<String>
```

The diagnostics of analyzing program `source` as `code message` lines. The
compiled core is not loaded here, so a resolved `var` reports the missing
`clojure.core/__cljn-var` instead of a `var` error.

**Calls** (3): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `var_rejected` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L22)), `var_rejects_locals_literals_and_wrong_arity` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L65))  

### `var_rejected`

**fn** · `private` · [lines 21–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L21-L25)

```rust
fn var_rejected(source: &str) -> bool
```

Whether analyzing `source` reports a `var` diagnostic.

**Calls** (1): [`diagnostics`](clojure-analyzer-tests-unit-var_objects-mod_rs)  
**Exercised by tests** (2): `var_resolves_own_aliased_and_referred_definitions` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L55)), `var_rejects_locals_literals_and_wrong_arity` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L72))  

### `var_form_interns_by_qualified_name_with_a_qualified_getter`

**test** · `private` · [lines 28–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L28-L39)

```rust
fn var_form_interns_by_qualified_name_with_a_qualified_getter()
```

*test; its name states the checked behavior.*

**Calls** (7): [`setter_form`](clojure-analyzer-src-var_objects_rs), [`var_form`](clojure-analyzer-src-var_objects_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `with_bindings_expands_to_with_bindings_star_with_a_thunk`

**test** · `private` · [lines 42–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L42-L51)

```rust
fn with_bindings_expands_to_with_bindings_star_with_a_thunk()
```

*test; its name states the checked behavior.*

**Calls** (4): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs)  

### `var_resolves_own_aliased_and_referred_definitions`

**test** · `private` · [lines 54–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L54-L61)

```rust
fn var_resolves_own_aliased_and_referred_definitions()
```

*test; its name states the checked behavior.*

**Calls** (1): [`var_rejected`](clojure-analyzer-tests-unit-var_objects-mod_rs)  

### `var_rejects_locals_literals_and_wrong_arity`

**test** · `private` · [lines 64–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L64-L76)

```rust
fn var_rejects_locals_literals_and_wrong_arity()
```

*test; its name states the checked behavior.*

**Calls** (2): [`diagnostics`](clojure-analyzer-tests-unit-var_objects-mod_rs), [`var_rejected`](clojure-analyzer-tests-unit-var_objects-mod_rs)
