# `src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [clojure_java_io.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs) · **Language:** Rust · **Lines:** 129 · **Functions:** 7 (7 documented)

## Overview

Native clojure.java.io contracts and explicit JVM differences (issue #232).

## At a glance

- **Defines:** 3 const, 7 fn
- **Used by:** [clojure_set.rs](clojure-test-support-examples-generate_suite-clojure_set_rs) (1)
- **Depends on:** [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (9)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L5) | const | `PORTABLE` | *undocumented* |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L7) | const | `PORTABLE_STDOUT` | *undocumented* |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L9) | const | `FILES` | *undocumented* |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L17) | fn | `append_to` | Appends portable ownership cases and intentional native API boundaries. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L34) | fn | `io_case` | Creates an active native/JVM executable contract with a fixed issue reference. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L55) | fn | `difference` | Keeps native expectations separate from JVM File, classloader and option behavior. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L63) | fn | `representation` | Records path strings rather than JVM File objects without filesystem effects. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L69) | fn | `resource` | Rejects lookup explicitly instead of pretending that a native classpath exists. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L80) | fn | `options` | Options fail before truncation, unlike JVM append/encoding support. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L99) | fn | `native_paths` | Native tagged paths and structured errors do not have a JVM counterpart. |

## Items

### `PORTABLE`

**const** · `pub(in ::clojure_java_io)` · [lines 5–6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L5-L6)

```rust
const PORTABLE: &str
```

*undocumented.*

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L24))  

### `PORTABLE_STDOUT`

**const** · `pub(in ::clojure_java_io)` · [lines 7–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L7-L8)

```rust
const PORTABLE_STDOUT: &str
```

*undocumented.*

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L24))  

### `FILES`

**const** · `pub(in ::clojure_java_io)` · [lines 9–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L9-L14)

```rust
const FILES: &[(&str, &str)]
```

*undocumented.*

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L26))  

### `append_to`

**fn** · `pub(crate)` · [lines 17–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L17-L31)

```rust
pub(super) fn append_to(mut cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends portable ownership cases and intentional native API boundaries.

**Calls** (8): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`FILES`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`PORTABLE`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`PORTABLE_STDOUT`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`native_paths`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`options`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`resource`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)  

### `io_case`

**fn** · `pub(in ::clojure_java_io)` · [lines 34–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L34-L52)

```rust
fn io_case(slug: &'static str, input: &'static str, expected: &'static str) -> Fixture
```

Creates an active native/JVM executable contract with a fixed issue reference.

**Used by** (5): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L24)), `representation` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L64)), `resource` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L70)), `options` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L82)), `native_paths` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L100))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `difference`

**fn** · `pub(in ::clojure_java_io)` · [lines 55–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L55-L60)

```rust
fn difference(mut case: Fixture, reason: &'static str) -> Fixture
```

Keeps native expectations separate from JVM File, classloader and option behavior.

**Used by** (4): `representation` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L64)), `resource` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L70)), `options` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L81)), `append_to` in [clojure_set.rs](clojure-test-support-examples-generate_suite-clojure_set_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_set.rs#L12))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `representation`

**fn** · `pub(in ::clojure_java_io)` · [lines 63–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L63-L66)

```rust
fn representation() -> Fixture
```

Records path strings rather than JVM File objects without filesystem effects.

**Calls** (3): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`difference`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)  

### `resource`

**fn** · `pub(in ::clojure_java_io)` · [lines 69–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L69-L77)

```rust
fn resource() -> Fixture
```

Rejects lookup explicitly instead of pretending that a native classpath exists.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L29))  
**Calls** (3): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`difference`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)  

### `options`

**fn** · `pub(in ::clojure_java_io)` · [lines 80–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L80-L96)

```rust
fn options() -> Fixture
```

Options fail before truncation, unlike JVM append/encoding support.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L29))  
**Calls** (3): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`difference`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)  

### `native_paths`

**fn** · `pub(in ::clojure_java_io)` · [lines 99–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L99-L128)

```rust
fn native_paths() -> Fixture
```

Native tagged paths and structured errors do not have a JVM counterpart.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L29))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)
