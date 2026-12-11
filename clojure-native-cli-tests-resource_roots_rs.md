# `src/compiler/clojure-native-cli/tests/resource_roots.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [resource_roots.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs) · **Language:** Rust · **Lines:** 143 · **Functions:** 7 (2 documented)

## Overview

Declared resource roots for `clojure.java.io/resource` (#409).

`--resource-path DIR` (repeatable) declares build-time resource roots whose
UTF-8 files are embedded in the executable; `io/resource` finds them by
relative name, the first root winning, and returns nil for an absent name, as
the JVM does for a resource outside the classpath. The JVM-equal absent case is
the conformance case `c.clojure_java_io.resource`; these tests cover the
native-only build contract.

## At a glance

- **Defines:** 7 fn, 3 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L18) | fn | `new` | *undocumented* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L32) | fn | `file` | Writes `bytes` to `relative` below the project, creating directories. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L39) | fn | `build` | Builds `main.clj` with one `--resource-path` per entry of `roots`. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L52) | fn | `run` | *undocumented* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L66) | fn | `path` | *undocumented* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L72) | fn | `drop` | *undocumented* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L77) | fn | `build_error` | *undocumented* |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L84) | test | `declared_roots_are_embedded_and_searched_in_order` | *test; its name states the checked behavior* |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L114) | test | `without_roots_every_resource_is_absent` | *test; its name states the checked behavior* |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L130) | test | `invalid_roots_and_binary_resources_are_build_errors` | *test; its name states the checked behavior* |

## Items

### `new`

**fn** · `private` · [lines 18–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L18-L29)

```rust
fn new(source: &str) -> Self
```

*undocumented.*

### `file`

**fn** · `private` · [lines 32–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L32-L36)

```rust
fn file(&self, relative: &str, bytes: &[u8])
```

Writes `bytes` to `relative` below the project, creating directories.

### `build`

**fn** · `private` · [lines 39–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L39-L50)

```rust
fn build(&self, roots: &[&str]) -> Output
```

Builds `main.clj` with one `--resource-path` per entry of `roots`.

### `run`

**fn** · `private` · [lines 52–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L52-L64)

```rust
fn run(&self, stress: &str) -> String
```

*undocumented.*

### `path`

**fn** · `private` · [lines 66–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L66-L68)

```rust
fn path(&self) -> &Path
```

*undocumented.*

### `drop`

**fn** · `private` · [lines 72–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L72-L74)

```rust
fn drop(&mut self)
```

*undocumented.*

### `build_error`

**fn** · `private` · [lines 77–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L77-L81)

```rust
fn build_error(project: &Project, roots: &[&str]) -> String
```

*undocumented.*

### `declared_roots_are_embedded_and_searched_in_order`

**test** · `private` · [lines 84–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L84-L111)

```rust
fn declared_roots_are_embedded_and_searched_in_order()
```

*test; its name states the checked behavior.*

### `without_roots_every_resource_is_absent`

**test** · `private` · [lines 114–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L114-L127)

```rust
fn without_roots_every_resource_is_absent()
```

*test; its name states the checked behavior.*

### `invalid_roots_and_binary_resources_are_build_errors`

**test** · `private` · [lines 130–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/resource_roots.rs#L130-L143)

```rust
fn invalid_roots_and_binary_resources_are_build_errors()
```

*test; its name states the checked behavior.*
