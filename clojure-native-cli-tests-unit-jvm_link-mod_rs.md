# `src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests/unit/jvm_link](clojure-native-cli-tests-unit-jvm_link) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs) · **Language:** Rust · **Lines:** 60 · **Functions:** 1 (0 documented)

## Overview

Unit tests for jvm_link.rs (#459).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L5) | fn | `strings` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L10) | test | `take_options_extracts_bridge_flags_and_keeps_the_rest_in_order` | *test; its name states the checked behavior* |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L26) | test | `take_options_defaults_to_no_bridge` | *test; its name states the checked behavior* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L33) | test | `take_options_rejects_a_classpath_without_value_or_bridge` | *test; its name states the checked behavior* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L41) | test | `runtime_without_bridge_is_the_plain_runtime` | *test; its name states the checked behavior* |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L48) | test | `bridge_prelude_defines_bytes_length_and_escaped_classpath` | *test; its name states the checked behavior* |

## Items

### `strings`

**fn** · `private` · [lines 5–7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L5-L7)

```rust
fn strings(items: &[&str]) -> Vec<String>
```

*undocumented.*

### `take_options_extracts_bridge_flags_and_keeps_the_rest_in_order`

**test** · `private` · [lines 10–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L10-L23)

```rust
fn take_options_extracts_bridge_flags_and_keeps_the_rest_in_order()
```

*test; its name states the checked behavior.*

### `take_options_defaults_to_no_bridge`

**test** · `private` · [lines 26–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L26-L30)

```rust
fn take_options_defaults_to_no_bridge()
```

*test; its name states the checked behavior.*

### `take_options_rejects_a_classpath_without_value_or_bridge`

**test** · `private` · [lines 33–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L33-L38)

```rust
fn take_options_rejects_a_classpath_without_value_or_bridge()
```

*test; its name states the checked behavior.*

### `runtime_without_bridge_is_the_plain_runtime`

**test** · `private` · [lines 41–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L41-L45)

```rust
fn runtime_without_bridge_is_the_plain_runtime()
```

*test; its name states the checked behavior.*

### `bridge_prelude_defines_bytes_length_and_escaped_classpath`

**test** · `private` · [lines 48–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L48-L60)

```rust
fn bridge_prelude_defines_bytes_length_and_escaped_classpath()
```

*test; its name states the checked behavior.*
