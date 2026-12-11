# `src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/var_objects](clojure-analyzer-tests-unit-var_objects) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs) · **Language:** Rust · **Lines:** 76 · **Functions:** 2 (2 documented)

## Overview

Unit tests for var_objects.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L8) | fn | `diagnostics` | The diagnostics of analyzing program `source` as `code message` lines. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L21) | fn | `var_rejected` | Whether analyzing `source` reports a `var` diagnostic. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L28) | test | `var_form_interns_by_qualified_name_with_a_qualified_getter` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L42) | test | `with_bindings_expands_to_with_bindings_star_with_a_thunk` | *test; its name states the checked behavior* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L54) | test | `var_resolves_own_aliased_and_referred_definitions` | *test; its name states the checked behavior* |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L64) | test | `var_rejects_locals_literals_and_wrong_arity` | *test; its name states the checked behavior* |

## Items

### `diagnostics`

**fn** · `private` · [lines 8–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L8-L18)

```rust
fn diagnostics(source: &str) -> Vec<String>
```

The diagnostics of analyzing program `source` as `code message` lines. The
compiled core is not loaded here, so a resolved `var` reports the missing
`clojure.core/__cljn-var` instead of a `var` error.

### `var_rejected`

**fn** · `private` · [lines 21–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L21-L25)

```rust
fn var_rejected(source: &str) -> bool
```

Whether analyzing `source` reports a `var` diagnostic.

### `var_form_interns_by_qualified_name_with_a_qualified_getter`

**test** · `private` · [lines 28–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L28-L39)

```rust
fn var_form_interns_by_qualified_name_with_a_qualified_getter()
```

*test; its name states the checked behavior.*

### `with_bindings_expands_to_with_bindings_star_with_a_thunk`

**test** · `private` · [lines 42–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L42-L51)

```rust
fn with_bindings_expands_to_with_bindings_star_with_a_thunk()
```

*test; its name states the checked behavior.*

### `var_resolves_own_aliased_and_referred_definitions`

**test** · `private` · [lines 54–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L54-L61)

```rust
fn var_resolves_own_aliased_and_referred_definitions()
```

*test; its name states the checked behavior.*

### `var_rejects_locals_literals_and_wrong_arity`

**test** · `private` · [lines 64–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L64-L76)

```rust
fn var_rejects_locals_literals_and_wrong_arity()
```

*test; its name states the checked behavior.*
