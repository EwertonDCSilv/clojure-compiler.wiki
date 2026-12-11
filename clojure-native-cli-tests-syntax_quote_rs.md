# `src/compiler/clojure-native-cli/tests/syntax_quote.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [syntax_quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/syntax_quote.rs) · **Language:** Rust · **Lines:** 83 · **Functions:** 1 (0 documented)

## Overview

Native CLI syntax-quote reading and scalar execution contracts.

## At a glance

- **Defines:** 1 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/syntax_quote.rs#L6) | fn | `read_source` | *undocumented* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/syntax_quote.rs#L29) | test | `source_context_resolves_core_vars_and_default_class_identities` | *test; its name states the checked behavior* |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/syntax_quote.rs#L48) | test | `compiled_scalar_templates_and_unquote_execute_with_gc_stress` | *test; its name states the checked behavior* |

## Items

### `read_source`

**fn** · `private` · [lines 6–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/syntax_quote.rs#L6-L26)

```rust
fn read_source(source: &str) -> String
```

*undocumented.*

### `source_context_resolves_core_vars_and_default_class_identities`

**test** · `private` · [lines 29–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/syntax_quote.rs#L29-L45)

```rust
fn source_context_resolves_core_vars_and_default_class_identities()
```

*test; its name states the checked behavior.*

### `compiled_scalar_templates_and_unquote_execute_with_gc_stress`

**test** · `private` · [lines 48–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/syntax_quote.rs#L48-L83)

```rust
fn compiled_scalar_templates_and_unquote_execute_with_gc_stress()
```

*test; its name states the checked behavior.*
