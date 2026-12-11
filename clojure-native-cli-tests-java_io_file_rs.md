# `src/compiler/clojure-native-cli/tests/java_io_file.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [java_io_file.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs) · **Language:** Rust · **Lines:** 82 · **Functions:** 2 (2 documented)

## Overview

`java.io.File` over native paths and `instance? java.io.Closeable` (#431).

The JVM-matched results are covered by the conformance case
`e.java_interop.java_io_file`; these tests cover the native-only contracts
over a real directory: `listFiles` order, second-precision `lastModified`,
the lexical canonical path of a missing file and `delete` results.

## At a glance

- **Defines:** 2 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs#L12) | fn | `scratch` | A fresh directory named after `name` and the process id. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs#L21) | fn | `run` | Builds `source` in `dir`, runs it with `dir` as its working directory and returns its stdout; the build and the run must both succeed. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs#L48) | test | `file_metadata_reads_the_native_file_system` | *test; its name states the checked behavior* |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs#L71) | test | `native_streams_and_host_streams_are_closeable` | *test; its name states the checked behavior* |

## Items

### `scratch`

**fn** · `private` · [lines 12–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs#L12-L17)

```rust
fn scratch(name: &str) -> PathBuf
```

A fresh directory named after `name` and the process id.

### `run`

**fn** · `private` · [lines 21–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs#L21-L45)

```rust
fn run(dir: &Path, source: &str) -> String
```

Builds `source` in `dir`, runs it with `dir` as its working directory and
returns its stdout; the build and the run must both succeed.

### `file_metadata_reads_the_native_file_system`

**test** · `private` · [lines 48–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs#L48-L68)

```rust
fn file_metadata_reads_the_native_file_system()
```

*test; its name states the checked behavior.*

### `native_streams_and_host_streams_are_closeable`

**test** · `private` · [lines 71–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/java_io_file.rs#L71-L82)

```rust
fn native_streams_and_host_streams_are_closeable()
```

*test; its name states the checked behavior.*
