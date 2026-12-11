# `src/compiler/clojure-native-cli/tests/process_stop_signals.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [process_stop_signals.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs) · **Language:** Rust · **Lines:** 112 · **Functions:** 4 (4 documented)

## Overview

Stop signals for programs without an HTTP server (#647).

`cljn.process/stop-handler!` turns SIGTERM and SIGINT into a stop request that
`cljn.process/stop-requested?` reports, so a worker loop leaves through its
normal path and runs its `finally`. Without the handler the signals keep
their default action and terminate the process.

## At a glance

- **Defines:** 4 fn, 3 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L27) | fn | `scratch` | Creates an isolated scratch directory for one test. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L35) | fn | `build` | Builds `source` as `main.clj` inside `dir` and returns the executable path. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L56) | fn | `wait_bounded` | Waits up to ten seconds for `child`, killing it on timeout so a broken handler fails the test instead of hanging it. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L72) | fn | `run_signalled` | Runs the worker with `install` as its first form, sends `signal` once it is ready, and returns its exit status and the output printed after "ready". |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L94) | test | `sigterm_leaves_the_loop_and_runs_finally` | *test; its name states the checked behavior* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L101) | test | `sigint_leaves_the_loop_and_runs_finally` | *test; its name states the checked behavior* |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L108) | test | `without_the_handler_sigterm_keeps_its_default_action` | *test; its name states the checked behavior* |

## Items

### `scratch`

**fn** · `private` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L27-L32)

```rust
fn scratch(name: &str) -> PathBuf
```

Creates an isolated scratch directory for one test.

### `build`

**fn** · `private` · [lines 35–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L35-L52)

```rust
fn build(dir: &Path, source: &str) -> PathBuf
```

Builds `source` as `main.clj` inside `dir` and returns the executable path.

### `wait_bounded`

**fn** · `private` · [lines 56–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L56-L68)

```rust
fn wait_bounded(child: &mut Child) -> ExitStatus
```

Waits up to ten seconds for `child`, killing it on timeout so a broken
handler fails the test instead of hanging it.

**Exercised by tests** (1): `run_signalled` in [process_stop_signals.rs](clojure-native-cli-tests-process_stop_signals_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L86))  

### `run_signalled`

**fn** · `private` · [lines 72–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L72-L91)

```rust
fn run_signalled(name: &str, install: &str, signal: &str) -> (ExitStatus, String)
```

Runs the worker with `install` as its first form, sends `signal` once it is
ready, and returns its exit status and the output printed after "ready".

**Calls** (1): [`wait_bounded`](clojure-native-cli-tests-process_stop_signals_rs)  
**Exercised by tests** (3): `sigterm_leaves_the_loop_and_runs_finally` in [process_stop_signals.rs](clojure-native-cli-tests-process_stop_signals_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L95)), `sigint_leaves_the_loop_and_runs_finally` in [process_stop_signals.rs](clojure-native-cli-tests-process_stop_signals_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L102)), `without_the_handler_sigterm_keeps_its_default_action` in [process_stop_signals.rs](clojure-native-cli-tests-process_stop_signals_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L109))  

### `sigterm_leaves_the_loop_and_runs_finally`

**test** · `private` · [lines 94–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L94-L98)

```rust
fn sigterm_leaves_the_loop_and_runs_finally()
```

*test; its name states the checked behavior.*

**Calls** (1): [`run_signalled`](clojure-native-cli-tests-process_stop_signals_rs)  

### `sigint_leaves_the_loop_and_runs_finally`

**test** · `private` · [lines 101–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L101-L105)

```rust
fn sigint_leaves_the_loop_and_runs_finally()
```

*test; its name states the checked behavior.*

**Calls** (1): [`run_signalled`](clojure-native-cli-tests-process_stop_signals_rs)  

### `without_the_handler_sigterm_keeps_its_default_action`

**test** · `private` · [lines 108–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/process_stop_signals.rs#L108-L112)

```rust
fn without_the_handler_sigterm_keeps_its_default_action()
```

*test; its name states the checked behavior.*

**Calls** (1): [`run_signalled`](clojure-native-cli-tests-process_stop_signals_rs)
