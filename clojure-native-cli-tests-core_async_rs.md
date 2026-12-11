# `src/compiler/clojure-native-cli/tests/core_async.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [core_async.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs) · **Language:** Rust · **Lines:** 117 · **Functions:** 2 (2 documented)

## Overview

The single-threaded `clojure.core.async` subset (ADR-0023, #369).

The JVM-matched behavior is covered by the conformance case
`c.clojure_core_async.channels_and_go`; these tests cover the native-only
contracts, which the JVM cannot show deterministically or at all: a yield
point that can never complete throws instead of hanging, queued work runs at
program exit, an exception escaping queued work is reported and the queue
continues, and a park in an unsupported `go` position is a build error.

## At a glance

- **Defines:** 2 fn, 6 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L16) | fn | `build` | Writes `source` to an isolated directory and builds it into `app`. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L33) | fn | `run` | Builds and runs `source`, returning its success, stdout and stderr; the build must succeed. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L49) | test | `a_take_that_no_queued_work_can_complete_throws_instead_of_hanging` | *test; its name states the checked behavior* |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L64) | test | `queued_work_runs_at_program_exit` | *test; its name states the checked behavior* |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L75) | test | `an_exception_in_queued_work_is_reported_and_the_queue_continues` | *test; its name states the checked behavior* |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L89) | test | `a_go_loop_over_many_parks_keeps_a_bounded_stack` | *test; its name states the checked behavior* |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L100) | test | `a_park_inside_fn_within_go_is_a_build_error` | *test; its name states the checked behavior* |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L112) | test | `unsupported_api_names_do_not_resolve` | *test; its name states the checked behavior* |

## Items

### `build`

**fn** · `private` · [lines 16–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L16-L29)

```rust
fn build(name: &str, source: &str) -> (PathBuf, Output)
```

Writes `source` to an isolated directory and builds it into `app`.

### `run`

**fn** · `private` · [lines 33–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L33-L46)

```rust
fn run(name: &str, source: &str) -> (bool, String, String)
```

Builds and runs `source`, returning its success, stdout and stderr; the
build must succeed.

### `a_take_that_no_queued_work_can_complete_throws_instead_of_hanging`

**test** · `private` · [lines 49–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L49-L61)

```rust
fn a_take_that_no_queued_work_can_complete_throws_instead_of_hanging()
```

*test; its name states the checked behavior.*

### `queued_work_runs_at_program_exit`

**test** · `private` · [lines 64–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L64-L72)

```rust
fn queued_work_runs_at_program_exit()
```

*test; its name states the checked behavior.*

### `an_exception_in_queued_work_is_reported_and_the_queue_continues`

**test** · `private` · [lines 75–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L75-L86)

```rust
fn an_exception_in_queued_work_is_reported_and_the_queue_continues()
```

*test; its name states the checked behavior.*

### `a_go_loop_over_many_parks_keeps_a_bounded_stack`

**test** · `private` · [lines 89–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L89-L97)

```rust
fn a_go_loop_over_many_parks_keeps_a_bounded_stack()
```

*test; its name states the checked behavior.*

### `a_park_inside_fn_within_go_is_a_build_error`

**test** · `private` · [lines 100–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L100-L109)

```rust
fn a_park_inside_fn_within_go_is_a_build_error()
```

*test; its name states the checked behavior.*

### `unsupported_api_names_do_not_resolve`

**test** · `private` · [lines 112–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/core_async.rs#L112-L117)

```rust
fn unsupported_api_names_do_not_resolve()
```

*test; its name states the checked behavior.*
