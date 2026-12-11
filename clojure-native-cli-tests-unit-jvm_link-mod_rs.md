# `src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests/unit/jvm_link](clojure-native-cli-tests-unit-jvm_link) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs) · **Language:** Rust · **Lines:** 60 · **Functions:** 1 (0 documented)

## Overview

Unit tests for jvm_link.rs (#459).

## At a glance

- **Defines:** 1 fn, 5 test
- **Depends on:** [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) (7), [lib.rs](clojure-codegen-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-value-src-lib_rs) (1)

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

**Calls** (2): [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (3): `take_options_extracts_bridge_flags_and_keeps_the_rest_in_order` in [mod.rs](clojure-native-cli-tests-unit-jvm_link-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L11)), `take_options_defaults_to_no_bridge` in [mod.rs](clojure-native-cli-tests-unit-jvm_link-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L27)), `take_options_rejects_a_classpath_without_value_or_bridge` in [mod.rs](clojure-native-cli-tests-unit-jvm_link-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L34))  

### `take_options_extracts_bridge_flags_and_keeps_the_rest_in_order`

**test** · `private` · [lines 10–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L10-L23)

```rust
fn take_options_extracts_bridge_flags_and_keeps_the_rest_in_order()
```

*test; its name states the checked behavior.*

**Calls** (2): [`take_options`](clojure-native-cli-src-jvm_link_rs), [`strings`](clojure-native-cli-tests-unit-jvm_link-mod_rs)  

### `take_options_defaults_to_no_bridge`

**test** · `private` · [lines 26–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L26-L30)

```rust
fn take_options_defaults_to_no_bridge()
```

*test; its name states the checked behavior.*

**Calls** (3): [`JvmOptions`](clojure-native-cli-src-jvm_link_rs), [`take_options`](clojure-native-cli-src-jvm_link_rs), [`strings`](clojure-native-cli-tests-unit-jvm_link-mod_rs)  

### `take_options_rejects_a_classpath_without_value_or_bridge`

**test** · `private` · [lines 33–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L33-L38)

```rust
fn take_options_rejects_a_classpath_without_value_or_bridge()
```

*test; its name states the checked behavior.*

**Calls** (2): [`take_options`](clojure-native-cli-src-jvm_link_rs), [`strings`](clojure-native-cli-tests-unit-jvm_link-mod_rs)  

### `runtime_without_bridge_is_the_plain_runtime`

**test** · `private` · [lines 41–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L41-L45)

```rust
fn runtime_without_bridge_is_the_plain_runtime()
```

*test; its name states the checked behavior.*

**Calls** (3): [`RUNTIME_C`](clojure-codegen-src-lib_rs), [`JvmOptions`](clojure-native-cli-src-jvm_link_rs), [`runtime`](clojure-native-cli-src-jvm_link_rs)  

### `bridge_prelude_defines_bytes_length_and_escaped_classpath`

**test** · `private` · [lines 48–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L48-L60)

```rust
fn bridge_prelude_defines_bytes_length_and_escaped_classpath()
```

*test; its name states the checked behavior.*

**Calls** (1): [`bridge_prelude`](clojure-native-cli-src-jvm_link_rs)
