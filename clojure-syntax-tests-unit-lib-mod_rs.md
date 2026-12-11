# `src/compiler/clojure-syntax/tests/unit/lib/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-syntax/tests/unit/lib](clojure-syntax-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 167 · **Functions:** 0 (0 documented)

## Overview

Unit tests for lib.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L6) | test | `display_roundtrip_ish` | *test; its name states the checked behavior* |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L17) | test | `kind_names_cover_every_form_variant` | *test; its name states the checked behavior* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L49) | test | `strip_meta_descends_through_nested_metadata` | *test; its name states the checked behavior* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L67) | test | `displays_collections_escapes_and_named_chars` | *test; its name states the checked behavior* |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L89) | test | `non_finite_floats_print_as_symbolic_values` | *test; its name states the checked behavior* |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L99) | test | `control_characters_print_with_clojure_names` | *test; its name states the checked behavior* |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L108) | test | `floats_print_like_java_double_to_string` | *test; its name states the checked behavior* |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L132) | test | `strings_print_backspace_and_formfeed_escapes_like_clojure` | *test; its name states the checked behavior* |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L138) | test | `metadata_maps_print_like_clojure_print_meta` | *test; its name states the checked behavior* |

## Items

### `display_roundtrip_ish`

**test** · `private` · [lines 6–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L6-L14)

```rust
fn display_roundtrip_ish()
```

*test; its name states the checked behavior.*

### `kind_names_cover_every_form_variant`

**test** · `private` · [lines 17–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L17-L46)

```rust
fn kind_names_cover_every_form_variant()
```

*test; its name states the checked behavior.*

### `strip_meta_descends_through_nested_metadata`

**test** · `private` · [lines 49–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L49-L64)

```rust
fn strip_meta_descends_through_nested_metadata()
```

*test; its name states the checked behavior.*

### `displays_collections_escapes_and_named_chars`

**test** · `private` · [lines 67–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L67-L86)

```rust
fn displays_collections_escapes_and_named_chars()
```

*test; its name states the checked behavior.*

### `non_finite_floats_print_as_symbolic_values`

**test** · `private` · [lines 89–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L89-L96)

```rust
fn non_finite_floats_print_as_symbolic_values()
```

*test; its name states the checked behavior.*

### `control_characters_print_with_clojure_names`

**test** · `private` · [lines 99–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L99-L105)

```rust
fn control_characters_print_with_clojure_names()
```

*test; its name states the checked behavior.*

### `floats_print_like_java_double_to_string`

**test** · `private` · [lines 108–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L108-L129)

```rust
fn floats_print_like_java_double_to_string()
```

*test; its name states the checked behavior.*

### `strings_print_backspace_and_formfeed_escapes_like_clojure`

**test** · `private` · [lines 132–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L132-L135)

```rust
fn strings_print_backspace_and_formfeed_escapes_like_clojure()
```

*test; its name states the checked behavior.*

### `metadata_maps_print_like_clojure_print_meta`

**test** · `private` · [lines 138–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L138-L167)

```rust
fn metadata_maps_print_like_clojure_print_meta()
```

*test; its name states the checked behavior.*
