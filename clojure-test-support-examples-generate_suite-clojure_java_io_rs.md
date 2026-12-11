# `src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [clojure_java_io.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs) · **Language:** Rust · **Lines:** 132 · **Functions:** 7 (7 documented)

## Overview

Native clojure.java.io contracts and explicit JVM differences (issue #232).

## At a glance

- **Defines:** 3 const, 7 fn
- **Used by:** [clojure_set.rs](clojure-test-support-examples-generate_suite-clojure_set_rs) (1)
- **Depends on:** [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (9)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L6) | const | `PORTABLE` | Portable clojure.java.io program shared with the CLI integration test. |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L9) | const | `PORTABLE_STDOUT` | Expected stdout of `PORTABLE`. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L12) | const | `FILES` | Files `PORTABLE` must leave in its work directory. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L20) | fn | `append_to` | Appends portable ownership cases and intentional native API boundaries. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L37) | fn | `io_case` | Creates an active native/JVM executable contract with a fixed issue reference. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L58) | fn | `difference` | Keeps native expectations separate from JVM File, classloader and option behavior. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L66) | fn | `representation` | Records path strings rather than JVM File objects without filesystem effects. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L72) | fn | `resource` | Rejects lookup explicitly instead of pretending that a native classpath exists. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L83) | fn | `options` | Options fail before truncation, unlike JVM append/encoding support. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L102) | fn | `native_paths` | Native tagged paths and structured errors do not have a JVM counterpart. |

## Items

### `PORTABLE`

**const** · `pub(in ::clojure_java_io)` · [lines 6–7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L6-L7)

```rust
const PORTABLE: &str
```

Portable clojure.java.io program shared with the CLI integration test.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L27))  

### `PORTABLE_STDOUT`

**const** · `pub(in ::clojure_java_io)` · [lines 9–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L9-L10)

```rust
const PORTABLE_STDOUT: &str
```

Expected stdout of `PORTABLE`.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L27))  

### `FILES`

**const** · `pub(in ::clojure_java_io)` · [lines 12–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L12-L17)

```rust
const FILES: &[(&str, &str)]
```

Files `PORTABLE` must leave in its work directory.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L29))  

### `append_to`

**fn** · `pub(crate)` · [lines 20–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L20-L34)

```rust
pub(super) fn append_to(mut cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends portable ownership cases and intentional native API boundaries.

**Calls** (8): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`FILES`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`PORTABLE`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`PORTABLE_STDOUT`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`native_paths`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`options`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`resource`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)  

### `io_case`

**fn** · `pub(in ::clojure_java_io)` · [lines 37–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L37-L55)

```rust
fn io_case(slug: &'static str, input: &'static str, expected: &'static str) -> Fixture
```

Creates an active native/JVM executable contract with a fixed issue reference.

**Used by** (5): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L27)), `representation` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L67)), `resource` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L73)), `options` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L85)), `native_paths` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L103))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `difference`

**fn** · `pub(in ::clojure_java_io)` · [lines 58–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L58-L63)

```rust
fn difference(mut case: Fixture, reason: &'static str) -> Fixture
```

Keeps native expectations separate from JVM File, classloader and option behavior.

**Used by** (4): `representation` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L67)), `resource` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L73)), `options` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L84)), `append_to` in [clojure_set.rs](clojure-test-support-examples-generate_suite-clojure_set_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_set.rs#L12))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `representation`

**fn** · `pub(in ::clojure_java_io)` · [lines 66–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L66-L69)

```rust
fn representation() -> Fixture
```

Records path strings rather than JVM File objects without filesystem effects.

**Calls** (3): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`difference`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)  

### `resource`

**fn** · `pub(in ::clojure_java_io)` · [lines 72–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L72-L80)

```rust
fn resource() -> Fixture
```

Rejects lookup explicitly instead of pretending that a native classpath exists.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L32))  
**Calls** (3): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`difference`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)  

### `options`

**fn** · `pub(in ::clojure_java_io)` · [lines 83–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L83-L99)

```rust
fn options() -> Fixture
```

Options fail before truncation, unlike JVM append/encoding support.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L32))  
**Calls** (3): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`difference`](clojure-test-support-examples-generate_suite-clojure_java_io_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)  

### `native_paths`

**fn** · `pub(in ::clojure_java_io)` · [lines 102–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L102-L131)

```rust
fn native_paths() -> Fixture
```

Native tagged paths and structured errors do not have a JVM counterpart.

**Used by** (1): `append_to` in [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_java_io.rs#L32))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`io_case`](clojure-test-support-examples-generate_suite-clojure_java_io_rs)
