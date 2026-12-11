# `src/compiler/clojure-native-cli/tests/synchronous_future.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [synchronous_future.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs) · **Language:** Rust · **Lines:** 82 · **Functions:** 1 (1 documented)

## Overview

The single-threaded `future` and the piped byte streams over it (#432).

The JVM-matched results are covered by the conformance case
`e.java_interop.piped_streams_and_future`; these tests cover the native-only
contracts: the body runs before `future` returns, and a charset other than
UTF-8 is a catchable host error.

## At a glance

- **Defines:** 1 fn, 3 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs#L13) | fn | `run` | Builds `source` in an isolated directory, runs it and returns its stdout; the build and the run must both succeed. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs#L41) | test | `future_runs_its_body_before_returning` | *test; its name states the checked behavior* |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs#L53) | test | `a_failed_future_rethrows_on_deref_as_execution_exception` | *test; its name states the checked behavior* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs#L66) | test | `piped_streams_and_get_bytes_follow_the_native_contract` | *test; its name states the checked behavior* |

## Items

### `run`

**fn** · `private` · [lines 13–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs#L13-L38)

```rust
fn run(name: &str, source: &str) -> String
```

Builds `source` in an isolated directory, runs it and returns its stdout;
the build and the run must both succeed.

### `future_runs_its_body_before_returning`

**test** · `private` · [lines 41–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs#L41-L50)

```rust
fn future_runs_its_body_before_returning()
```

*test; its name states the checked behavior.*

### `a_failed_future_rethrows_on_deref_as_execution_exception`

**test** · `private` · [lines 53–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs#L53-L63)

```rust
fn a_failed_future_rethrows_on_deref_as_execution_exception()
```

*test; its name states the checked behavior.*

### `piped_streams_and_get_bytes_follow_the_native_contract`

**test** · `private` · [lines 66–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/synchronous_future.rs#L66-L82)

```rust
fn piped_streams_and_get_bytes_follow_the_native_contract()
```

*test; its name states the checked behavior.*
