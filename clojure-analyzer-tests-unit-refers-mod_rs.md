# `src/compiler/clojure-analyzer/tests/unit/refers/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/refers](clojure-analyzer-tests-unit-refers) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs) · **Language:** Rust · **Lines:** 51 · **Functions:** 1 (0 documented)

## Overview

Unit tests for `:refer`/`:use` collection.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L6) | fn | `refers_of` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L11) | test | `require_refer_lists_names_and_refer_all_whole_namespaces` | *test; its name states the checked behavior* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L21) | test | `use_refers_everything_unless_only_lists_names` | *test; its name states the checked behavior* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L28) | test | `other_forms_and_clauses_refer_nothing` | *test; its name states the checked behavior* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L35) | test | `import_specs_map_short_class_names_to_full_names` | *test; its name states the checked behavior* |

## Items

### `refers_of`

**fn** · `private` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L6-L8)

```rust
fn refers_of(source: &str) -> NamespaceRefers
```

*undocumented.*

### `require_refer_lists_names_and_refer_all_whole_namespaces`

**test** · `private` · [lines 11–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L11-L18)

```rust
fn require_refer_lists_names_and_refer_all_whole_namespaces()
```

*test; its name states the checked behavior.*

### `use_refers_everything_unless_only_lists_names`

**test** · `private` · [lines 21–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L21-L25)

```rust
fn use_refers_everything_unless_only_lists_names()
```

*test; its name states the checked behavior.*

### `other_forms_and_clauses_refer_nothing`

**test** · `private` · [lines 28–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L28-L32)

```rust
fn other_forms_and_clauses_refer_nothing()
```

*test; its name states the checked behavior.*

### `import_specs_map_short_class_names_to_full_names`

**test** · `private` · [lines 35–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L35-L51)

```rust
fn import_specs_map_short_class_names_to_full_names()
```

*test; its name states the checked behavior.*
