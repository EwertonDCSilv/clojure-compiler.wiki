# `src/compiler/clojure-test-support/tests/cli.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/tests](clojure-test-support-tests) · **Source:** [cli.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs) · **Language:** Rust · **Lines:** 165 · **Functions:** 1 (1 documented)

## Overview

Process-level contracts for the offline conformance CLI and its reports.

## At a glance

- **Defines:** 1 fn, 6 test
- **Depends on:** [execution.rs](clojure-test-support-src-execution_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L8) | fn | `run` | Invoke the built CLI without inheriting an optional JVM oracle classpath. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L18) | test | `help_succeeds_but_missing_command_fails_with_usage` | *test; its name states the checked behavior* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L29) | test | `invalid_commands_and_filters_report_actionable_errors` | Invalid invocations must fail with the option or command that needs correction. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L67) | test | `list_applies_filters_from_outside_the_repository` | Default fixture paths work outside the checkout and both filters affect output. |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L94) | test | `reader_coverage_writes_consistent_json_and_text_reports` | The command's stdout and files must describe the same validated reader catalog. |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L123) | test | `report_destination_failure_returns_a_diagnostic` | A report error must preserve an existing file at the requested directory path. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L142) | test | `verify_reports_an_empty_selection_without_compiler_work` | An empty filtered selection writes reports without invoking the compiler. |

## Items

### `run`

**fn** · `private` · [lines 8–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L8-L15)

```rust
fn run(args: &[&str], directory: &Path) -> Output
```

Invoke the built CLI without inheriting an optional JVM oracle classpath.

### `help_succeeds_but_missing_command_fails_with_usage`

**test** · `private` · [lines 18–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L18-L25)

```rust
fn help_succeeds_but_missing_command_fails_with_usage()
```

*test; its name states the checked behavior.*

### `invalid_commands_and_filters_report_actionable_errors`

**test** · `private` · [lines 29–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L29-L63)

```rust
fn invalid_commands_and_filters_report_actionable_errors()
```

Invalid invocations must fail with the option or command that needs correction.

### `list_applies_filters_from_outside_the_repository`

**test** · `private` · [lines 67–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L67-L90)

```rust
fn list_applies_filters_from_outside_the_repository()
```

Default fixture paths work outside the checkout and both filters affect output.

### `reader_coverage_writes_consistent_json_and_text_reports`

**test** · `private` · [lines 94–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L94-L119)

```rust
fn reader_coverage_writes_consistent_json_and_text_reports()
```

The command's stdout and files must describe the same validated reader catalog.

### `report_destination_failure_returns_a_diagnostic`

**test** · `private` · [lines 123–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L123-L138)

```rust
fn report_destination_failure_returns_a_diagnostic()
```

A report error must preserve an existing file at the requested directory path.

### `verify_reports_an_empty_selection_without_compiler_work`

**test** · `private` · [lines 142–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L142-L165)

```rust
fn verify_reports_an_empty_selection_without_compiler_work()
```

An empty filtered selection writes reports without invoking the compiler.

**Calls** (1): [`verify`](clojure-test-support-src-execution_rs)
