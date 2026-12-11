# `src/compiler/clojure-native-cli/tests/var_objects.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [var_objects.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs) · **Language:** Rust · **Lines:** 100 · **Functions:** 2 (2 documented)

## Overview

`var`, Var objects and `eval` (#366).

The JVM-matched Var behavior is covered by the conformance case
`b.references.var_objects`; these tests cover the native-only contracts: the
catchable `:unsupported` error of `eval`, an uncaught `eval` failing the
process, the build diagnostics of `var` operands without a Var, and the
native `with-bindings` rules (#380): any `def` can be bound, as with
`binding`, and every key is checked before any Var changes.

## At a glance

- **Defines:** 2 fn, 4 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L14) | fn | `build` | Writes `source` to an isolated directory and builds it into `app`. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L31) | fn | `run` | Builds and runs `source`, returning its success, stdout and stderr; the build must succeed. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L47) | test | `eval_throws_a_catchable_unsupported_error` | *test; its name states the checked behavior* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L60) | test | `var_names_the_top_level_definition_not_a_shadowing_local` | *test; its name states the checked behavior* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L69) | test | `var_without_a_top_level_definition_is_a_build_error` | *test; its name states the checked behavior* |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L91) | test | `with_bindings_binds_any_def_and_checks_every_key_first` | *test; its name states the checked behavior* |

## Items

### `build`

**fn** · `private` · [lines 14–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L14-L27)

```rust
fn build(name: &str, source: &str) -> (PathBuf, Output)
```

Writes `source` to an isolated directory and builds it into `app`.

### `run`

**fn** · `private` · [lines 31–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L31-L44)

```rust
fn run(name: &str, source: &str) -> (bool, String, String)
```

Builds and runs `source`, returning its success, stdout and stderr; the
build must succeed.

### `eval_throws_a_catchable_unsupported_error`

**test** · `private` · [lines 47–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L47-L57)

```rust
fn eval_throws_a_catchable_unsupported_error()
```

*test; its name states the checked behavior.*

### `var_names_the_top_level_definition_not_a_shadowing_local`

**test** · `private` · [lines 60–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L60-L66)

```rust
fn var_names_the_top_level_definition_not_a_shadowing_local()
```

*test; its name states the checked behavior.*

### `var_without_a_top_level_definition_is_a_build_error`

**test** · `private` · [lines 69–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L69-L88)

```rust
fn var_without_a_top_level_definition_is_a_build_error()
```

*test; its name states the checked behavior.*

### `with_bindings_binds_any_def_and_checks_every_key_first`

**test** · `private` · [lines 91–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/var_objects.rs#L91-L100)

```rust
fn with_bindings_binds_any_def_and_checks_every_key_first()
```

*test; its name states the checked behavior.*
