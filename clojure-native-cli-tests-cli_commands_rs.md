# `src/compiler/clojure-native-cli/tests/cli_commands.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [cli_commands.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs) · **Language:** Rust · **Lines:** 73 · **Functions:** 1 (1 documented)

## Overview

Process contracts for reader and interpreter commands shipped in the image.

## At a glance

- **Defines:** 1 fn, 4 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L7) | fn | `run` | Invoke the installed command contract from a temporary project directory. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L16) | test | `reader_emits_forms_and_reports_missing_files` | *test; its name states the checked behavior* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L28) | test | `eval_preserves_printed_output_and_reports_unbound_symbols` | *test; its name states the checked behavior* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L40) | test | `run_calls_main_only_when_requested_and_preserves_output_on_error` | Script loading and explicit -main dispatch have distinct observable output. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L65) | test | `invalid_dispatch_and_missing_arguments_fail_with_usage` | *test; its name states the checked behavior* |

## Items

### `run`

**fn** · `private` · [lines 7–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L7-L13)

```rust
fn run(args: &[&str], root: &Path) -> Output
```

Invoke the installed command contract from a temporary project directory.

### `reader_emits_forms_and_reports_missing_files`

**test** · `private` · [lines 16–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L16-L25)

```rust
fn reader_emits_forms_and_reports_missing_files()
```

*test; its name states the checked behavior.*

### `eval_preserves_printed_output_and_reports_unbound_symbols`

**test** · `private` · [lines 28–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L28-L36)

```rust
fn eval_preserves_printed_output_and_reports_unbound_symbols()
```

*test; its name states the checked behavior.*

### `run_calls_main_only_when_requested_and_preserves_output_on_error`

**test** · `private` · [lines 40–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L40-L62)

```rust
fn run_calls_main_only_when_requested_and_preserves_output_on_error()
```

Script loading and explicit -main dispatch have distinct observable output.

### `invalid_dispatch_and_missing_arguments_fail_with_usage`

**test** · `private` · [lines 65–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cli_commands.rs#L65-L73)

```rust
fn invalid_dispatch_and_missing_arguments_fail_with_usage()
```

*test; its name states the checked behavior.*
