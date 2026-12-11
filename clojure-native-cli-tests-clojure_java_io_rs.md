# `src/compiler/clojure-native-cli/tests/clojure_java_io.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [clojure_java_io.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs) · **Language:** Rust · **Lines:** 124 · **Functions:** 4 (3 documented)

## Overview

Native clojure.java.io loading, writer ownership and explicit compatibility limits.

## At a glance

- **Defines:** 4 fn, 3 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L11) | fn | `new` | Creates a process-unique source root, isolated from other parallel cases. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L24) | fn | `build` | Builds through the public CLI so bundled namespace loading is exercised. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L40) | fn | `run` | Executes with isolated filesystem state and the requested GC-stress mode. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L56) | fn | `drop` | *undocumented* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L63) | test | `path_writer_and_unwind_contract_matches_jvm_with_and_without_gc_stress` | Checks portable output, filesystem effects and close on normal/unwind paths. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L93) | test | `qualified_references_autoload_without_require` | Qualified calls must discover the embedded namespace without an explicit require. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L102) | test | `native_paths_options_and_resource_names_are_explicit` | Invalid inputs and unsupported options must fail before filesystem effects; an absent resource is nil, so `kind-of` sees it accepted (#409). |

## Items

### `new`

**fn** · `private` · [lines 11–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L11-L21)

```rust
fn new(source: &str) -> Self
```

Creates a process-unique source root, isolated from other parallel cases.

### `build`

**fn** · `private` · [lines 24–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L24-L37)

```rust
fn build(&self)
```

Builds through the public CLI so bundled namespace loading is exercised.

### `run`

**fn** · `private` · [lines 40–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L40-L52)

```rust
fn run(&self, stress: &str) -> String
```

Executes with isolated filesystem state and the requested GC-stress mode.

### `drop`

**fn** · `private` · [lines 56–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L56-L58)

```rust
fn drop(&mut self)
```

*undocumented.*

### `path_writer_and_unwind_contract_matches_jvm_with_and_without_gc_stress`

**test** · `private` · [lines 63–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L63-L89)

```rust
fn path_writer_and_unwind_contract_matches_jvm_with_and_without_gc_stress()
```

Checks portable output, filesystem effects and close on normal/unwind paths.

### `qualified_references_autoload_without_require`

**test** · `private` · [lines 93–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L93-L97)

```rust
fn qualified_references_autoload_without_require()
```

Qualified calls must discover the embedded namespace without an explicit require.

### `native_paths_options_and_resource_names_are_explicit`

**test** · `private` · [lines 102–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/clojure_java_io.rs#L102-L124)

```rust
fn native_paths_options_and_resource_names_are_explicit()
```

Invalid inputs and unsupported options must fail before filesystem effects;
an absent resource is nil, so `kind-of` sees it accepted (#409).
